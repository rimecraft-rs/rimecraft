# Type erasure and downcasting

Rimecraft uses type erasure to store values whose concrete Rust types are not
known at a single central definition site. This is central to the architecture:
components, entity data, block-entity data, registries, and runtime codecs are
all extensible without adding variants to one global enum.

Because many of those values borrow from registries or a local context, most of
rimecraft's erased types are **not** `'static`. Rust's standard `Any` and
downcasting facilities therefore cannot be used directly. Rimecraft combines
lifetime-erased type identifiers, unsafe pointer casts, variance markers,
function-pointer tables, and custom dynamically sized types to make this work.

This document explains those techniques and the safety contracts they impose.

Many of the small, context-free building blocks used here are exported by the
`rcutil` crate (`crates/util/rcutil`, package name `rimecraft-util`; dependent
crates import it under the shorter `rcutil` name). It does not own Rimecraft's
domain-level erasure, but provides the primitive functions and marker types
that those boundaries use: lifetime-erased `rcutil::typeid`, the custom
`rcutil::Any` trait, unsafe value/reference casts (`rcutil::cast`,
`rcutil::try_cast`, `rcutil::try_cast_ref`, and `rcutil::try_cast_mut`), checked
transmutation helpers, and the `Invariant`/`InvariantLifetime` machinery used to
reason about single-lifetime casts.

## Why Rimecraft needs type erasure

A Rust implementation can avoid most type-erasure machinery when its data model
is closed. A fixed set of entity variants, a closed component enum, exclusively
owned `'static` values, and exhaustive `match` statements do not require
arbitrary type identity or per-type vtables.

Rimecraft intentionally does not make those assumptions. It is structured as a
framework in which independent crates or extensions can register new:

- data components with arbitrary value types;
- entity data and entity types;
- block-entity data and types;
- tracked-data codecs;
- registry contents;
- serialization and packet codecs;
- descriptor-backed callbacks and behaviors.

This has two major consequences.

First, a component map or tracked-data map contains different Rust types in the
same collection. The container must preserve each value, its type identity, and
the operations needed for that concrete type.

Second, rimecraft needs value semantics for erased data. A `Box<dyn Trait>` can
call trait methods, but it cannot automatically provide `Clone`, `PartialEq`,
`Eq`, `Hash`, or `Debug` for arbitrary component values. Rimecraft therefore
stores per-type function tables alongside the erased value's type identity.
`ComponentType`, for example, stores `clone`, `eq`, `hash`, and `dbg` functions
for its concrete value type. Two erased component maps can then compare values
using the component's concrete equality function instead of comparing pointers
or requiring every component type to share one dynamic equality trait.

The same runtime dispatch supports serialization: a component or position
source that is known only behind a trait object can still select the concrete
serde or `edcode2` codec registered for its type.

## Erasure patterns in the codebase

Rimecraft does not use one universal erasure mechanism. Different boundaries
use the least powerful mechanism that fits their needs.

### Object-safe wrapper traits and erased registries

Some domain traits are not object-safe because they have associated types or
generic methods. `RawEntityType` is one example: its `create` method returns
`RawEntity<'a, Self::Data, Cx>`, which mentions the associated `Data` type and
cannot be called through a trait object.

Rimecraft introduces an object-safe wrapper trait:

```rust
pub trait ErasedRawEntityType<'a, Cx> {
    fn erased_create(&self, this: EntityType<'a, Cx>) -> Box<Entity<'a, Cx>>;
    fn erased_is_saveable(&self) -> bool;
    fn erased_typeid(&self) -> TypeId;
}
```

A blanket implementation converts the typed operations of any
`RawEntityType` into the erased operations:

```rust
impl<'a, Cx, T> ErasedRawEntityType<'a, Cx> for T
where
    T: RawEntityType<'a, Cx> + Debug + 'a,
    T::Data: ErasedData<'a, Cx>,
{
    fn erased_create(&self, this: EntityType<'a, Cx>) -> Box<Entity<'a, Cx>> {
        Box::new(self.create(this))
    }

    // ...
}
```

The registry then stores
`Box<dyn ErasedRawEntityType<'r, Cx> + Send + Sync + 'r>`. The same pattern is
used by `ErasedRawBlockEntityType`.

Other object-safe wrapper traits include:

- `ErasedData<'a, Cx>` in entity and block-entity crates, which combines the
  typed `Data` trait with erased serialization, update, debugging, and
  thread-safety requirements;
- `erased_serde::Serialize` and `ErasedUpdate<'de>` for serialization and
  in-place updates;
- `DynRegistry<Cx>`, which erases the element type of `Registry<T, Cx>` so a
  dynamic registry collection can store many registry types;
- `Value<'a, Cx>`, which erases tracked entity data values while preserving
  clone, type identity, and entry swapping.

These traits usually either are sealed or have a blanket implementation, so the
concrete type behind the object and its reported type identity stay connected.

### Function-pointer tables and runtime codecs

A component type does not need a heap-allocated vtable for every operation. Its
erased metadata stores function pointers directly:

```rust
type Object<'a> = dyn rcutil::Any + Send + Sync + 'a;

struct DynUtil<'a> {
    clone: fn(&Object<'a>) -> Box<Object<'a>>,
    eq: fn(&Object<'a>, &Object<'a>) -> bool,
    hash: fn(&Object<'a>, &mut dyn std::hash::Hasher),
    dbg: for<'s> fn(&'s Object<'a>) -> &'s (dyn Debug + 'a),
}

struct RawErasedComponentType<'a, Cx> {
    ty: TypeId,
    f: Funcs<'a, Cx::LocalContext<'a>>,
    _marker: PhantomData<Cx>,
}
```

The typed `ComponentType<'a, T, Cx>` is created while `T` is known. Its
builder captures functions that cast the erased object back to `T`, perform the
operation, and return an erased result again. `RawErasedComponentType` stores
the erased object's `TypeId` and the resulting `Funcs`.

This manual table is a runtime-optional-feature design rather than a
replacement for ordinary trait objects. Components share some mandatory
operations, but other capabilities vary by type: a component's serde codec is
optional, and its absence marks the component as transient, while its packet
codec is required. Keeping operations in separate function-pointer fields lets
optional capabilities be added, omitted, or selected independently at runtime
while the stored value itself remains only `dyn Any + Send + Sync`.

If every component type were statically guaranteed to provide one uniform,
mandatory set of operations, `ComponentType` could instead use a normal trait
object whose vtable contains all of them. The custom table is needed because
component capabilities are optional or selectable at runtime; it avoids
requiring one monolithic `ComponentValue` trait and keeps optional codecs out of
the erased value's own vtable.

The same compact descriptor design is used by:

- `SerdeCodec<T, L, DynS, Dyn>`, which stores a serialize function returning
  `&dyn erased_serde::Serialize` and a deserialize function returning
  `Box<DynS>`;
- `EdcodeCodec<T, L, DynS, Dyn>`, which stores packet encode and decode function
  pointers;
- `Funcs` in component metadata, which is `Copy` and can live inside a
  registry-backed component type without an extra allocation.

The `serde_codec!` and `edcode_codec!` macros generate these function tables.
They recover the concrete `T` by an unsafe pointer cast. This is sound only as
long as the descriptor is stored with the `TypeId` and metadata for that same
`T`; a codec generated for one type must never be registered under another.

### Heap-erased heterogeneous values

The component storage model uses boxed trait objects:

```rust
type Object<'a> = dyn rcutil::Any + Send + Sync + 'a;
```

`ComponentMap` and `ComponentChanges` store `Box<Object<'a>>` values keyed by an
erased component type. The component type supplies the operation table for the
value, while `Box<Object<'a>>` provides ownership, `Send + Sync`, and runtime
type identification.

Entity tracked data uses the same general approach with a domain trait:

```rust
pub trait Value<'a, Cx: 'a>: 'a {
    fn erased_clone(&self) -> Box<DynValue<'a, Cx>>;
    fn erased_typeid(&self) -> TypeId;

    unsafe fn swap_entry(
        &mut self,
        entry: &mut DataTrackerEntry<'a, DynValue<'a, Cx>, Cx>,
    );
}

type DynValue<'a, Cx> = dyn Value<'a, Cx> + Send + Sync + 'a;
```

`DataTracker` stores boxed entries whose value is `DynValue<'a, Cx>`.
`TrackedData<'a, T, Cx>` is the typed key used to reach an entry. It contains
`PhantomData<fn(T) -> T>`, making `T` invariant so the erased key cannot be
variance-coerced into a different value type.

State properties use a similar boundary: `ErasedProperty<'a>` contains a
`TypeId` and `&dyn ErasedWrap`, allowing property implementations over
different value types to share one representation while preserving their
concrete identity.

### Exotically sized types

Rimecraft also uses **custom dynamically sized types (DSTs)**. A struct with a
`T: ?Sized` final field is itself unsized, with the metadata of `T` stored after
the common fields.

`RawEntity`, `RawBlockEntity`, and `DataTrackerEntry` are examples:

```rust
pub struct RawEntity<'a, T: ?Sized, Cx>
where
    Cx: EntityCx<'a>,
{
    // Common, sized entity state.
    // ...
    _ghost: PhantomInvariant<'a>,
    data: T,
}

pub type Entity<'w, Cx> =
    RawEntity<'w, dyn ErasedData<'w, Cx> + 'w, Cx>;
```

```rust
pub struct RawBlockEntity<'a, T: ?Sized, Cx>
where
    Cx: BlockEntityCx<'a>,
{
    // Common, sized block-entity state.
    // ...
    data: T,
}

pub type BlockEntity<'w, Cx> =
    RawBlockEntity<'w, dyn ErasedData<'w, Cx> + 'w, Cx>;
```

Creating a concrete entity with `Box<RawEntity<'a, ConcreteData, Cx>>` can
coerce it to `Box<Entity<'a, Cx>>` because the only unsized field is the final
`data` field. The resulting allocation contains all common entity fields inline
and stores the concrete data followed by the trait-object metadata. The same
pattern is used for `DataTrackerEntry<'a, DynValue<'a, Cx>, Cx>`.

This avoids a second allocation and lets code on `Entity` access common fields
directly. It also creates the central downcasting difficulty described below:
the concrete type is hidden in the metadata of the unsized tail, not in the
outer type name.

### Descriptor-set erasure

`dsyn` implements a different, context-level form of erasure. `Type<T>` is an
invariant descriptor token:

```rust
pub struct Type<T> {
    registry_marker: *const (),
    index: usize,
    // Make T invariant for safety.
    _marker: PhantomData<*mut T>,
}
```

`DescriptorSet` stores values of arbitrary `Copy + Send + Sync` pointer-sized
types behind `*const ()` entries, keyed by descriptor index. The marker pointer
in `Type<T>` prevents a descriptor from one registry from being used with a
descriptor set from another registry. `Type<T>::__TYPE_CHECK` enforces at
compile time that `T` has the same size and alignment as `*const ()`.

This mechanism is used for callback and constructor registrations such as
`BlockEntityConstructor<Cx>`. It does not use `TypeId` for dispatch: the
descriptor token and registry marker provide type identity.

### Erased local-context resources

`UnsafeDynamicContext` erases a concrete local-context handle behind
`&dyn ErasedDynCx`. It resolves a requested resource by `TypeId` through a
pre-populated `ContextTable` and copies the result out as `T: Copy`.

This is another type-erasure escape hatch: it loosens the concrete local
context type at the cost of runtime lookups, `Copy`-only recovery, and an
unsafe construction boundary.

## Non-`'static` erased types

Most erased data in rimecraft is parameterized by an operation lifetime `'a`
or a global-context lifetime. Examples include:

- `ErasedData<'a, Cx>`;
- `dyn ErasedData<'w, Cx> + 'w`;
- `Object<'a> = dyn rcutil::Any + Send + Sync + 'a`;
- `DynValue<'a, Cx>`;
- `RawBlockEntity<'a, T, Cx>` and `RawEntity<'a, T, Cx>`;
- erased serde and packet codecs parameterized by `Cx::LocalContext<'a>`.

These values may borrow registry entries, descriptor data, local context
resources, or other data that cannot be made `'static`. Because of that:

- `std::any::Any` cannot be used, since it requires `Self: 'static`;
- standard `Box<dyn Any>` downcasting cannot be used;
- the lifetime must be propagated through traits, structs, trait objects,
  function pointers, and generic bounds;
- a type identifier can no longer be a proof that two complete types are equal,
  because it omits lifetime information;
- generic code frequently needs higher-ranked bounds such as
  `for<'de> Update<'de>` or `for<'env> Fn(...)`.

`Entity` makes this problem especially visible. Its `data` field is a trait
object whose trait itself is parameterized by the entity's lifetime. The
common wrapper also contains borrowed state and context-dependent extension
data. Downcasting the entity means changing a pointer to
`RawEntity<'w, dyn ErasedData<'w, Cx> + 'w, Cx>` into a pointer to
`RawEntity<'w, ConcreteData, Cx>`. `'w` is the same, but `ConcreteData` may have
its own lifetime parameters, and Rust cannot generally prove from `TypeId`
equality what lifetime those parameters should have.

### Invariance

Variance makes lifetime transmutation harder to reason about:

- a type covariant in `'a` may be coerced from a longer lifetime to a shorter
  one;
- a contravariant type does the reverse;
- an invariant type cannot be coerced between different lifetimes without an
  explicit unsafe operation.

For types that will be involved in lifetime-erasing casts, rimecraft has:

```rust
pub type PhantomInvariant<'a> = PhantomData<fn(&'a ()) -> &'a ()>;
```

The function type has one contravariant and one covariant occurrence of `'a`,
making the resulting marker invariant. `RawEntity` contains
`_ghost: PhantomInvariant<'a>` and declares:

```rust
unsafe impl<'a, T: ?Sized, Cx> Invariant for RawEntity<'a, T, Cx>
where
    Cx: EntityCx<'a>,
{
    type Lifetime = InvariantLifetime<'a>;
}
```

`InvariantLifetime<'a>` is a type-level witness for that lifetime.
`EntityHitResult` similarly marks itself invariant because it wraps an
`EntityCell`.

This does not turn downcasting into a safe generic operation. `RawEntity` is
invariant in the wrapper lifetime, but the erased `T` may carry additional
lifetimes. `RawBlockEntity` currently does not declare an equivalent invariant
marker, so its unsafe downcasting contract must be maintained manually.

## `TypeId` for non-`'static` types

### Standard `TypeId`

`core::any::TypeId` is an opaque identifier for a Rust type within the current
program. It supports equality and hashing and is commonly used as an in-memory
map key.

The standard constructor requirement is:

```rust
TypeId::of::<T>() // requires T: 'static; T may still be ?Sized
```

That requirement makes it unusable for types such as
`ErasedData<'a, Cx>`, `Object<'a>`, or registry references that borrow for an
operation.

`TypeId` is an in-process implementation detail. It is not stable across builds,
compiler versions, processes, or platforms, and must never be written into NBT
or packet data. Persisted identity uses registry identifiers or protocol IDs.

### Lifetime-erased `typeid`

Rimecraft uses the external `typeid` crate, whose `typeid::of::<T>()` accepts
`T: ?Sized` without `'static` and returns a standard `core::any::TypeId`.

It computes that value by replacing all lifetimes in `T` with `'static`, except
for higher-ranked lifetimes inside trait objects. For example,
`typeid::of::<&'a str>()` produces the same `TypeId` as
`TypeId::of::<&'static str>()`.

`rcutil::typeid<T: ?Sized>()` is a small helper over that function.

The important limitation is:

> `typeid::of::<A>() == typeid::of::<B>()` does not imply that `A` and `B` are
> the same type when both contain lifetime parameters.

Equality proves complete type identity only in the special case where one side
is known to be a `'static` type and all types with that identifier are static.
For two lifetime-bearing types, the identifier proves only that their
types-without-lifetimes are the same.

### The custom `rcutil::Any` trait

`rcutil::Any` is intentionally different from `std::any::Any`:

```rust
pub trait Any {
    fn type_id_dyn(&self) -> TypeId {
        typeid::<Self>()
    }

    fn type_id() -> TypeId
    where
        Self: Sized,
    {
        typeid::<Self>()
    }
}

impl<T: ?Sized> Any for T {}
```

It has no `'static` bound and is blanket-implemented for every type. Its
methods return the lifetime-erased identifier. It deliberately provides no
downcast method because type-id equality alone is not enough to make a
non-`'static` downcast safe.

### Acquiring a `TypeId`

Runtime reflection is not available in Rust, so erased values obtain their
identifiers in one of these ways:

1. At construction from a concrete type parameter:

   ```rust
   let id = typeid::of::<T>();
   ```

   `RawErasedComponentType` stores this value when converted from a typed
   `ComponentType`, and `ErasedProperty` stores it when wrapping a concrete
   property type.

2. From a trait object through an object-safe trait method. For example,
   `ErasedData` has a default method:

   ```rust
   fn type_id(&self) -> TypeId {
       typeid::of::<Self>()
   }
   ```

   When called through `&dyn ErasedData`, method dispatch executes the default
   method for the concrete implementor, so `Self` is the concrete data type.

3. Through `rcutil::Any::type_id_dyn`:

   ```rust
   let id = value.type_id_dyn();
   ```

   For an ordinary sized value behind `&dyn rcutil::Any`, the blanket
   implementation calls `typeid::<T>()` for the concrete type.

4. From the erased wrapper's explicitly stored field, such as
   `RawErasedComponentType::ty`, `ErasedProperty::ty`, or `DataId`'s entity type
   identifier.

Process-local identifier tables sometimes combine a `TypeId` with another
marker when the same concrete type can occur in different registration
environments. For example, `register_data` keys its table by
`(entity TypeId, LeakedPtrMarker)`.

### Why a custom DST cannot simply use the outer `TypeId`

Suppose there is a custom DST:

```rust
struct Exotic<T: ?Sized>(T);
```

The concrete value has type `Exotic<Foo>`, while an erased reference has type
`&Exotic<dyn Abstract>`. These are different outer Rust types, so their
`TypeId`s are different even though the hidden `T` is the same. The hidden
concrete type can only be recovered through a method on the tail or through
stored metadata.

`rcutil` has an ignored test,
`exotic_dst_consistency`, documenting precisely this unresolved case. Rimecraft's
entity and block-entity wrappers avoid querying the outer DST's `TypeId` for
this reason. They inspect the erased tail value's type instead:

```rust
pub fn matches_type<T>(&self) -> bool {
    self.data.type_id() == typeid::of::<T>()
}
```

`RawEntity<'w, dyn ErasedData, Cx>` and
`RawEntity<'w, ConcreteData, Cx>` are different outer types, but the first
wrapper's `data` value reports the concrete `ConcreteData` identifier.

## Downcasting erased values

### Prefer structured identity over `Any`

The safest downcast is one that is not a raw `Any` downcast at all. Whenever
possible:

- use a typed handle such as `Reg<'a, T, Cx>`, `TrackedData<'a, T, Cx>`, or a
  component's typed descriptor;
- use a descriptor token such as `dsyn::Type<T>`;
- use a registry key or codec ID to select the correct typed value;
- keep a concrete type parameter on the operation that needs the value instead
  of recovering it later.

`DynRegistries::get<T>` is an example that still checks both a registry key and
the erased registry's `TypeId` before casting. `RawErasedComponentType::downcast<T>`
checks the stored `TypeId` before reconstructing a typed component descriptor.

### Downcast a boxed erased value

`local_cx::dyn_codecs::downcast_boxed` is the main helper for
`Box<dyn rcutil::Any + 'a>`:

```rust
pub unsafe fn downcast_boxed<'a, T>(
    any: Box<dyn Any + 'a>,
) -> Result<Box<T>, Box<dyn Any + 'a>> {
    if (*any).type_id_dyn() == typeid::of::<T>() {
        unsafe { Ok(Box::from_raw(Box::into_raw(any).cast::<T>())) }
    } else {
        Err(any)
    }
}
```

The runtime check prevents casting an unrelated concrete type. The function is
still unsafe because:

- the stored identifier ignores lifetimes, so `T` may differ from the stored
  type only in lifetime parameters;
- `Box::from_raw` requires the original allocation's layout and allocator to
  match `T` exactly;
- the caller must ensure that the returned value is not used beyond the
  validity of the data it borrows.

Component code calls this helper after checking the component type, for
example when replacing or removing components in a `ComponentMap`.

### Downcast a reference or mutable reference

`rcutil::try_cast_ref` and `rcutil::try_cast_mut` accept a possibly unsized
source reference:

```rust
pub unsafe fn try_cast_ref<L: ?Sized, R>(value: &L) -> Option<&R> {
    (L::type_id_dyn(value) == R::type_id())
        .then_some(unsafe { &*core::ptr::from_ref(value).cast() })
}
```

`try_cast_mut` has the same shape for `&mut`. The concrete target `R` is sized,
so casting to `*const R` discards any fat-pointer metadata from `L`.

Component lookup uses these helpers:

```rust
let value: &T = unsafe { rcutil::try_cast_ref::<_, T>(erased_value) }?;
```

These functions are unsafe for the same lifetime reasons as `downcast_boxed`.
For mutable references, the caller must also preserve Rust's uniqueness and
aliasing rules. `rcutil::try_cast` and `rcutil::cast` perform the analogous
owned-value transmute for same-size types; their type check is likewise
lifetime-erased.

### Downcast an entity or block-entity wrapper

An entity downcast operates on the whole custom DST wrapper. `Entity` first
checks the erased tail's concrete data type:

```rust
pub unsafe fn downcast_ref<T>(&self) -> Option<&RawEntity<'w, T, Cx>> {
    if self.matches_type::<T>() {
        unsafe {
            Some(
                &*(std::ptr::from_ref::<Entity<'w, Cx>>(self)
                    as *const RawEntity<'w, T, Cx>),
            )
        }
    } else {
        None
    }
}
```

`BlockEntity::downcast_ref` and the corresponding `downcast_mut` methods follow
the same pattern. The cast removes the tail trait-object metadata and changes
the outer `T` parameter from `dyn ErasedData` to the concrete `T`. The cast
assumes that the common prefix has the same layout and field offsets in both
instantiations.

This operation is unsafe because:

- `matches_type::<T>()` checks only the lifetime-erased `TypeId` of the tail;
- `T` may have lifetime parameters unrelated to, or shorter/longer than, the
  wrapper lifetime `'w`;
- the cast assumes that the wrapper's generic layout and unsized-tail
  representation are compatible between `RawEntity<dyn ...>` and
  `RawEntity<T>`;
- the caller must uphold the wrapper's invariant and ensure that mutable and
  shared views do not violate aliasing.

`RawEntity`, `RawBlockEntity`, and similar wrappers are not `#[repr(C)]`.
Changing their field order, alignment-changing fields, tail type, or trait
bounds requires auditing every raw pointer cast. The public safety comments on
the entity and block-entity downcasts explicitly state that the target type's
lifetime parameters must be compatible with the wrapper lifetime.

### Downcast tracked data

`DataTrackerEntry::swap_entry` demonstrates a type-checked mutable cast without
an intermediate concrete value:

```rust
unsafe fn swap_entry(
    &mut self,
    entry: &mut DataTrackerEntry<'a, DynValue<'a, Cx>, Cx>,
) {
    assert_eq!(typeid::of::<T>(), entry.value.erased_typeid());

    let entry = unsafe {
        &mut *std::ptr::from_mut(entry).cast::<DataTrackerEntry<'a, T, Cx>>()
    };

    std::mem::swap(self, &mut entry.value);
}
```

The type assertion makes mismatched concrete values fail before the cast.
Nevertheless, the function is unsafe: the check does not encode the lifetimes
inside `T` or the entry's erased `DynValue`.

`TypeFilter` in `crates/core/entity/src/filter.rs` packages a related pattern.
Its `cast_const` and `cast_mut` methods are unsafe, while a separate
`SafeTypeFilter` trait marks filters whose conversion has been audited as
sound. `TypeFilter::make_safe` gives an explicit place to assert that
guarantee.

### Invariant-lifetime casts

`rcutil` provides a stronger lifetime discipline for types that opt into it:

```rust
pub unsafe trait Invariant {
    type Lifetime: sealed::SealedInvariantLifetime;
}

pub trait InvariantOn<'a>:
    Invariant<Lifetime = InvariantLifetime<'a>>
{
}
```

`Static` types automatically implement `Invariant` for `'static`.
A borrowed type must unsafely assert that:

- it is invariant in the selected lifetime;
- that lifetime is the only lifetime affecting the type's representation;
- the lifetime marker accurately names it.

When both the erased type and target type implement `InvariantOn<'a>`,
`rcutil::try_cast_invariant::<L, R>` and `cast_invariant::<L, R>` compare the
lifetime-erased `TypeId`s and perform the cast. Their safety argument is that
both types are invariant on the same `'a`, so changing only an erased lifetime
cannot alter the type's meaning or variance.

This is the closest current design to a safe lifetime-aware downcast, but it
is not a general solution:

- the trait implementation is unsafe and manually validated;
- it only handles types with one distinguished lifetime;
- it does not help when a type has several independently relevant lifetimes;
- `RawEntity` marks itself invariant, but its public downcasts remain unsafe
  because the erased `T` can contain additional lifetime parameters;
- `RawBlockEntity` does not currently provide the same invariant declaration.

For a future type, a safer pattern is to make the lifetime invariant with
`PhantomInvariant<'a>`, seal the erased trait, require both source and target to
be `InvariantOn<'a>`, and keep the final pointer cast inside one audited helper.
That helper must still document layout and ownership requirements.

### The deprecated `Downcast` utility

`crates/util/downcast` contains an older `Downcast<T>` wrapper and `ToStatic`
trait for mapping non-static types to a static representation. The crate is
marked deprecated in favor of `rcutil`. New code should use `rcutil`'s
type-identity, invariant-lifetime, and cast helpers instead of introducing
another downcast wrapper.

## Why unchecked downcasting is dangerous

The type check catches the common mismatch case, but it does not validate the
entire safety contract. The main hazards are:

### Lifetimes are missing from every identifier

Both `typeid::of` and `rcutil::Any` erase ordinary lifetime parameters. A
check such as:

```rust
typeid::of::<TWithLifetime<'short>>()
    == typeid::of::<TWithLifetime<'static>>()
```

is true. If the target cast assumes the longer lifetime, the resulting
reference or mutable borrow may outlive the original object. Safe Rust cannot
detect that error after an unsafe cast; it can become use-after-free, invalid
aliasing, or a dangling internal reference.

### Variance can silently reinterpret a type

If a generic type is covariant in a lifetime, lifetime shortening may happen
through ordinary coercion before an erasure boundary. Downcasting back to a
longer lifetime, or casting between variants whose variance differs, can then
produce invalid references. This is why lifetime-aware casts use invariant
markers and explicitly why arbitrary `PhantomData<T>` is insufficient.

### Multiple lifetimes cannot be collapsed into one

`InvariantOn<'a>` only helps if `'a` is the type's meaningful lifetime and all
other lifetimes are fixed or higher-ranked. If a type has several independent
borrows, claiming invariance on one does not prove the others are interchangeable.
The `Invariant` API requires an unsafe implementor to promise that there is
exactly one relevant lifetime.

### DST metadata and layout assumptions

For `RawEntity` and `RawBlockEntity`, casting the whole struct changes a fat
pointer to a thin pointer or replaces the unsized tail metadata. This depends
on the wrapper's representation and the unsized-tail layout. It is not a
general-purpose operation for arbitrary `?Sized` types, and using the outer
`TypeId` of a custom DST gives the wrong identity. The `rcutil` test for exotic
DST consistency is intentionally ignored because there is no general solution
yet.

### Ownership and allocator requirements

`Box::from_raw` is only valid with the original pointer, allocation layout, and
allocator. A type check can confirm the apparent concrete type but cannot
repair a mismatched allocation if the pointer was forged or erased through a
different wrapper. Reconstructing a `Box<T>` from a trait-object pointer also
requires the trait object's concrete value to have exactly been allocated as
that type.

### Mutability and aliasing

`try_cast_mut`, `downcast_boxed`, and the entity/block-entity mutable downcasts
can create new mutable views. If a caller retains another reference to the
same storage, even with type identity correct, the cast may violate Rust's
unique-ownership rules. An immutable downcast does not automatically make the
underlying value safe for interior mutation either.

### Auto traits and object invariants

Erased values frequently carry `Send`, `Sync`, or codec function pointers. An
unsafe cast must preserve those guarantees for the actual concrete type. If an
erased value is moved across threads or stored behind `Arc`/`Mutex` on the
strength of a mistaken `Send + Sync` implementation, the runtime can perform
unsynchronized mutation or access invalidated data.

### Codec and type-descriptor desynchronization

`serde_codec!` and `edcode_codec!` recover a concrete type through unsafe
pointer casts. The `TypeId` stored in a component descriptor, the codec
function table, and the actual erased value must all refer to the same Rust
type and lifetime discipline. Registering a codec under the wrong component
type or manually implementing an erased trait with an inaccurate `typeid`
breaks the core invariant and can turn a normal registry operation into memory
unsafety.

## Guidelines for new erased APIs

1. **Use structured identity first.** Prefer typed handles, registry keys,
   codec IDs, or descriptor tokens over raw `Any` downcasts.
2. **Keep identity and payload together.** Do not store a `TypeId` in one
   registry and the erased value in another unless a private constructor
   guarantees they cannot diverge.
3. **Use lifetime-erased `typeid` only as a discriminator.** Treat equality as
   proof of type equality only when one side is known to be `'static` and the
   identifier is not being compared across independent non-static lifetimes.
4. **Make lifetime-bearing types invariant when downcasting requires it.**
   Add a `PhantomInvariant<'a>` marker, use `Invariant`/`InvariantOn` when the
   type has exactly one relevant lifetime, and document why the marker is
   accurate.
5. **Do not downcast the outer type of a custom DST by its `TypeId`.** Query a
   concrete tail through a method or store the concrete type identity at
   construction, as `RawEntity::matches_type` does.
6. **Keep unsafe casts in small, private or audited helpers.** Return typed
   safe APIs whenever the surrounding invariants can guarantee safety.
7. **Seal erased traits and keep blanket implementations honest.** An external
   implementation must not be able to report a false `TypeId` or a false
   `Send`/`Sync` guarantee.
8. **Do not promise layout stability without a representation contract.** Audit
   field order, alignment, tail type, and trait object metadata when changing
   wrappers involved in raw pointer casts.
9. **Use Miri and targeted round-trip tests.** The ignored exotic-DST test and
   the entity/component cast paths are high-value candidates for continued
   verification.

## Why this tradeoff matters for Rimecraft

A closed Rust Minecraft implementation can model entities, components, and
packets with enums and a fixed set of types. It can often use `'static` data,
ordinary trait objects, and `std::any::Any` for the handful of downcasts it
needs. That is simpler and avoids most of the machinery described here.

Rimecraft makes a different architectural choice. It aims to be a library
framework rather than a single fixed game implementation, so the set of
components, entity data, block-entity data, registries, codecs, and callbacks
is open to extension. It also needs to preserve meaningful value behavior for
heterogeneous data: equality, hashing, cloning, debugging, and serialization
must continue to work after the concrete type has been hidden behind a registry
or component descriptor.

Those requirements make type erasure unavoidable. The codebase's response is to
push erasure into small, well-defined core boundaries, keep function-pointer
tables for per-type operations, use custom DSTs where allocation layout is
important, and make every lifetime-sensitive cast explicit and unsafe. The cost
is complexity and a high duty of care around lifetimes, variance, layout, and
type identity; the benefit is extensibility without sacrificing the value-level
operations that the rest of Rimecraft relies on.
