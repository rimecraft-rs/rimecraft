# Global and local contexts

Rimecraft uses two complementary context abstractions:

- a **global context** (`Cx`) is a zero-sized type marker that selects types and
  behavior at compile time;
- a **local context** (`L` or `LCx`) is a small, copyable runtime handle that
  gives an operation access to concrete resources.

The distinction can be summarized as:

| Question | Answered by |
| --- | --- |
| Which identifier, NBT representation, extension types, and configuration family are we using? | Global context |
| Which registries and operation resources are available right now? | Local context |

Neither abstraction is a mutable global singleton.

The base global traits live in `rimecraft-global-cx`. The base local traits and
context-carrying wrappers live in `rimecraft-local-cx`. Context-aware domain
traits and composite traits are defined by the core crates that own the
corresponding concepts.

## What is a global context?

`GlobalContext` is an unsafe marker trait:

```rust
pub unsafe trait GlobalContext: Sized + 'static {}
```

The convention is to name the type parameter `Cx`. A global context has no
runtime instance and carries no per-operation data. Implementations are
normally empty enums or another zero-sized marker type. The safety contract
requires a zero-sized type without runtime payload so that it can be used as a
pure type-level marker and remain FFI-safe.

The `unit` feature provides `()` as the trivial global context when no game
configuration is needed.

### What can a global context do?

A global context selects compile-time types, constants, and behaviors through
narrow provider traits. The base providers in `rimecraft-global-cx` include:

| Provider trait | What it supplies |
| --- | --- |
| `ProvideIdTy` | The identifier type `Id` used for registrations and names |
| `ProvideVersionTy` | The game version type |
| `ProvideNbtTy` | NBT compound, integer-array, and long-array types, plus conversion from a compound to a serde deserializer |
| `ProvideRng` | Fast and cryptographic RNG types, plus locked accessors |
| `ProvideSmallBoxSpaceTy` | The backing storage type for `SmallBox` trait objects |
| `ProvideHasherTy<Marker>` | The `BuildHasher` type selected for a hashing marker, such as a security class or key-specific hashing policy |
| `WriteNbt<T>`, `ReadNbt<T>`, `UpdateNbt<T>` | Context-wide NBT serialization behavior |

Provider traits can also supply:

- associated extension types, including generic associated types (GATs), such
  as `ProvideBlockStateExtTy::BlockStateExt<'a>`,
  `ProvideEntityExtTy::EntityExt<'a>`, and `ProvideSettingsTy::Settings<'a>`;
- associated constants, such as `TooltipCx::ROW_LENGTH` and the entity position
  and velocity bounds;
- associated functions and static behaviors, such as
  `ProvideNbtTy::compound_to_deserializer`;
- the local-context type through `ProvideLocalCxTy`:

```rust
pub trait ProvideLocalCxTy {
    type LocalContext<'cx>: BaseLocalContext;
}
```

`ProvideLocalCxTy` lives in `rimecraft-local-cx`, rather than in
`rimecraft-global-cx`, to keep the dependency direction clear. A type that must
be both a global context and provide a local-context type uses
`GlobalProvideLocalCxTy`, which combines `ProvideLocalCxTy` and
`GlobalContext`.

A global context may implement provider traits defined by other crates. Those
providers do not all have to live in `rimecraft-global-cx`; the base crate
contains the common configuration types, while each domain owns its own
provider vocabulary.

### Common cases for global-context-defined types

A type is a good candidate for an associated type on the global context when it
is a **build-wide representation or policy choice** that multiple crates must
agree on. Changing the type in `Cx` should consistently change every dependent
API and data structure; it must not be a value that varies for each operation.

The codebase commonly uses global-context types in the following categories.

| Category | Why it belongs on `Cx` | Examples in the codebase |
| --- | --- | --- |
| Interchange and representation types | Multiple crates must use the exact same identifier, text, or data-format representation | `ProvideIdTy::Id`, `ProvideVersionTy::Version`, `ProvideNbtTy::{Compound, IntArray, LongArray}`, `ProvideTextTy::{Content, StyleExt}` |
| Pluggable performance or storage backends | The chosen implementation determines types and layouts across the codebase, while a concrete instance is still created separately | `ProvideRng::{FastRng, CryptoRng}`, `ProvideSmallBoxSpaceTy::GenericTraitObjectSpace`, `ProvideHasherTy<Marker>::BuildHasher` |
| Extension payload types | A configuration or extension chooses the type attached to core objects | `ProvideBlockStateExtTy::BlockStateExt<'a>`, `ProvideFluidStateExtTy::FluidStateExt`, `ProvideEntityExtTy::EntityExt<'a>`, `ProvideSettingsTy::Settings<'a>`, `EntityCx::PlayerEntityData` |
| Context-family types | Downstream APIs must agree on which type represents an operation context | `ProvideLocalCxTy::LocalContext<'cx>` |
| Context-selected policy families | The type family chooses storage or processing behavior for that family | Palette configuration through `ProvidePalette<L, T>` |

The identifier type is a representative example. `Registry<T, Cx>`, `Key<T,
Cx>`, `Reg<'a, T, Cx>`, serialization, and hashing all depend on `Cx::Id`.
If one crate used a string identifier and another used an interned integer
identifier, their registry and codec types would not meet. Selecting `Id` once
through the global context keeps the entire type family coherent.

The same reasoning applies to representation types such as `Cx::Compound` and
text content types. They are format or configuration contracts, not registry
instances. A single NBT compound value still lives in a local context or in an
object field; `Cx` only selects its type.

Extension types follow the same rule. A block-state, entity, or item extension
is the payload selected by the build configuration, while the actual extension
value belongs to the corresponding state, entity, or item instance. The
lifetime-bearing extension types are GATs because the selected payload may
borrow for the operation lifetime described below.

Hash-map hashers are another global type choice:
`ProvideHasherTy<Marker>` selects a `BuildHasher` type, and
`Hasher<Marker, Cx>` names the result. Markers distinguish different hashing
policies, while each table still constructs its own hasher instance.

### What a global context is not

A global context must not hold concrete registrations, operation buffers,
counters, locks, or other mutable per-operation state. Those values vary
between saves, tests, and operations and belong in the local context.

In particular, a global context can select the *type* of an identifier, a
registry's element type, or an extension type, but it does not provide the live
registry instance that maps identifiers to entries. Supplying that instance is
a local-context responsibility.

## Constraining `Cx`

There are two different reasons to write `Cx: ...`:

1. a definition structurally depends on an associated item from `Cx`;
2. an implementation or method uses behavior supplied by `Cx`.

The first constraint belongs on the type or trait definition. The second
usually belongs on the narrowest implementation or method that needs it.

### When a type definition needs a bound

A bound is required when a field cannot be written without projecting through
`Cx`. For example, `ComponentType` stores a function table parameterized by the
global context's local-context type:

```rust
pub struct ComponentType<'a, T, Cx>
where
    Cx: ProvideLocalCxTy,
{
    f: Funcs<'a, Cx::LocalContext<'a>>,
    // ...
}
```

The `Cx: ProvideLocalCxTy` bound is part of the type's well-formedness: without
it, the field type `Cx::LocalContext<'a>` is not known to exist or implement
`BaseLocalContext`.

The same logic applies when a field uses `Cx::Id`, `Cx::Settings<'a>`,
`Cx::EntityExt<'a>`, or another provider projection. A composite trait such as
`EntityCx<'a>` can stand in for the required group of providers.

### When a type definition should not add a bound

Do not add a bound merely because `Cx` appears in `PhantomData` or because some
particular method will eventually need a provider. A bound on the type makes
every construction, type alias, and generic signature pay for a capability that
may not be used.

`global_cx::edcode::Nbt` is a useful example:

```rust
pub struct Nbt<T, Cx>(pub T, PhantomData<Cx>);
```

Its definition needs no constraint on `Cx`, because it does not project
through `Cx` while forming its fields. The codec implementations add exactly
the behavior they need:

```rust
impl<B, T, Cx> Encode<B> for Nbt<T, Cx>
where
    B: BufMut,
    Cx: for<'s> WriteNbt<&'s T>,
{
    // ...
}

impl<'de, B, T, Cx> Decode<'de, B> for Nbt<T, Cx>
where
    B: Buf,
    Cx: ReadNbt<T>,
{
    // ...
}
```

`WithLocalCx<T, LocalCx>` similarly has no `BaseLocalContext` bound on the
struct itself. Bounds are placed on the implementations that need the context
behavior, such as `ForwardToWithLocalCx`, serde support, and buffer forwarding.

### Put operation-specific constraints on impls and methods

Do not force an operation's resource requirement onto every use of a type.
`ItemStack<'r, Cx>` does not require an item registry everywhere; only the
`empty` constructor needs one:

```rust
impl<'r, Cx> ItemStack<'r, Cx>
where
    Cx: ItemStackCx,
{
    pub fn empty<Local>(cx: Local) -> Self
    where
        Local: LocalContext<&'r Registry<RawItem<'r, Cx>, Cx>>,
    {
        // ...
    }
}
```

The same principle applies to:

- serde and `edcode2` implementations, which add only the registry providers
  needed by that encoding or decoding direction;
- methods that use an associated constant or function;
- `Debug`, `Clone`, `Eq`, `Hash`, and other utility impls, which should bound
  only the associated types they actually format, compare, or hash;
- serialization of a local context through a generic `L`, which should not add
  a new bound to the global context when the generic implementation can use the
  minimum `LocalContext<...>` requirements directly.

If `Cx` is never formatted by a `Debug` implementation, do not require
`Cx: Debug`. If an associated extension type is formatted, put
`Cx::Extension<'a>: Debug` on that `Debug` implementation instead.

### Prefer the narrowest existing provider trait

Use the provider trait whose capability the code actually names:

- use `ProvideIdTy` when only `Cx::Id` is required;
- use `RegistryCx` when the code requires the registry's global-context
  convention (`RegistryCx` extends `ProvideIdTy`, which extends
  `GlobalContext`);
- use `ProvideLocalCxTy` when only the associated local-context type is needed;
- use `GlobalProvideLocalCxTy` when both `GlobalContext` and the local-context
  type are structurally required;
- use a domain provider such as `ProvideBlockStateExtTy` only when that
  domain's associated types or operations are used.

Avoid repeating `GlobalContext` when a narrower provider already implies it.
Avoid requiring a large composite trait such as `EntityCx<'a>` in a function
that only needs `Cx::Id`.

## Combining many `Cx` constraints

There are two levels at which constraints should be combined.

### One-off combinations: use a `where` clause

When only one implementation or method needs several capabilities, combine them
directly in its `where` clause, including associated-type bounds:

```rust
fn decode_something<'a, 'de, Cx, E>(
    // ...
) -> Result<(), E>
where
    E: serde::de::Error,
    Cx: RegistryCx<Id: FromStr> + ProvideLocalCxTy,
    Cx::LocalContext<'a>:
        LocalContext<&'a Registry<RawThing<'a, Cx>, Cx>>,
{
    // ...
}
```

This keeps the general type reusable and documents exactly what the operation
needs. Associated-type bounds such as `RegistryCx<Id: FromStr>` are preferable
to long postfix projections when possible.

### Repeated combinations: define a semantic composite trait

When the same group of providers appears on many public signatures, define a
composite context trait in the crate that owns the concept:

```rust
pub trait BlockEntityCx<'a>:
    ProvideLocalCxTy + ProvideBlockStateExtTy
{
}

impl<T> BlockEntityCx<'_> for T
where
    T: ProvideLocalCxTy + ProvideBlockStateExtTy,
{
}
```

The blanket implementation makes the composite trait additive: any global
context that implements all component providers automatically implements the
composite trait. Examples in the codebase include:

- `BlockEntityCx<'a>` for block-entity operations;
- `EntityDataCx<'a>` for tracked entity data;
- `EntityCx<'a>` for entity-level features;
- `ItemStackCx` for item-stack features.

Treat these as semantic service requirements, not as a place to hide unrelated
constraints. A good composite trait:

- is named after the subsystem or operation family that requires it;
- extends only providers that are part of that family's contract;
- has a blanket implementation rather than requiring every `Cx` to implement it
  manually;
- stays in the core crate owning the subsystem;
- remains small enough that using it does not accidentally demand unrelated
  parts of the game.

Do not create one universal `GameCx` containing every provider. That would make
otherwise independent crates and algorithms depend on the union of all game
features. Prefer a small set of domain composite traits, plus one-off `where`
clauses at narrow boundaries.

When a composite trait gains a supertrait, every existing `Cx` type must be able
to satisfy the new requirement. Strengthening a widely used composite trait is
therefore a public API change, especially when it affects test contexts or
client-only configurations.

## Lifetimes in global-context traits

`GlobalContext` itself is `'static`: the marker type is a compile-time identity,
not a value whose lifetime is tied to an operation. Some provider and composite
traits nevertheless take a lifetime because their associated *types* may borrow
from runtime resources.

For example, block-state and entity extensions are generic associated types:

```rust
pub trait ProvideBlockStateExtTy: RegistryCx {
    type BlockStateExt<'a>: BlockStateExt<'a, Self>;
}

pub trait ProvideEntityExtTy: GlobalContext {
    type EntityExt<'a>: Serialize + for<'de> Update<'de>;
}
```

The selected extension type for `'a` may contain references valid only for that
operation or registry lifetime. Similarly, `ProvideSettingsTy::Settings<'a>`
and `ProvideLocalCxTy::LocalContext<'cx>` are GATs because their instantiations
can depend on the lifetime of the available resources.

Composite traits that constrain those instantiations also carry the lifetime:

```rust
pub trait EntityCx<'a>:
    RegistryCx
    + ProvideNbtTy
    + ProvideEntityExtTy
    + ProvideBlockStateExtTy
    + ProvideLocalCxTy
    + EntityDataCx<'a>
{
    type PlayerEntityData: ?Sized + 'a;
}
```

This does not mean that `EntityCx` is a value alive only for `'a`. `Cx` is
still the zero-sized `'static` marker. `EntityCx<'a>` selects one lifetime
instantiation of the context's associated types and states the lifetime bounds
needed by operations using those types.

Because `Cx` is already `'static`, generic code does not need to repeat
`Cx: 'a`; the explicit lifetime constrains the associated types and borrowed
resources, not the marker type itself.

The lifetime in a global-context bound such as `Cx: EntityCx<'a>` is intended
to be the same operation lifetime used by `Cx::LocalContext<'a>`. The global
bound says which instantiation of the context's associated types is valid for
the operation; the local-context type is the runtime handle that supplies the
registries and resources from which those values may borrow. Rust does not
automatically equate two independently named lifetimes, so an API that needs
both sides should write the same `'a`:

```rust
fn process<'a, Cx>(cx: Cx::LocalContext<'a>, /* ... */)
where
    Cx: EntityCx<'a>,
    Cx::LocalContext<'a>:
        LocalContext<&'a Registry<RawThing<'a, Cx>, Cx>>,
{
    // ...
}
```

This ties `EntityExt<'a>`, `PlayerEntityData: 'a`, the local-context handle,
and references acquired from it to one lifetime. If the global constraint used
a different lifetime, the compiler would not be able to connect extension
types to the resources in the local context, leading to unnecessary outlives
requirements or impossible trait bounds.

Add a lifetime to a global-context trait only when at least one associated type
or method genuinely depends on it. `ProvideFluidStateExtTy::FluidStateExt` and
`ProvideIdTy::Id` are owned types and need no operation lifetime. Adding a
lifetime everywhere would make formerly independent traits harder to compose.

## What is a local context?

A local context is a small, copyable runtime handle used during an operation.
Its base trait is:

```rust
pub trait BaseLocalContext: Sized + Copy {}
```

The handle can be a reference to an owned context bundle, such as
`&'a OwnedContext<'a>`, or a compact by-value collection of handles. Because it
is `Copy`, codecs and operation helpers can pass it freely by value.

Unlike a global context, a local context supplies actual resources. Those can
include:

- references to immutable registries such as
  `&'a Registry<RawThing<'a, Cx>, Cx>`;
- codec registries and other operation metadata;
- descriptor types used for dynamic classification;
- counters, generator handles, and other small mutable capabilities;
- input and output resources required by an operation.

The resource is requested through `LocalContext<T>`:

```rust
pub trait LocalContext<T>: BaseLocalContext {
    #[must_use]
    fn acquire(self) -> T;
}
```

One handle can implement `LocalContext<T>` for many different `T` values. Most
of those implementations return either an owned `Copy` capability or a shared
reference to a registry owned elsewhere.

`PeekLocalContext<T>` provides scoped access to a value. It is automatically
implemented for any `L: LocalContext<&'a T>`:

```rust
pub trait PeekLocalContext<T>: BaseLocalContext {
    fn peek_acquire<F, U>(self, f: F) -> U
    where
        F: FnOnce(&T) -> U;
}
```

This is useful for short-lived lookups or for mutating an interior resource
without exposing the reference to callers.

### Carrying and forwarding a local context

The principal helper types are:

- `LocalContextExt::with`, which constructs `WithLocalCx<T, L>`;
- `WithLocalCx<T, L>`, which pairs an inner value, serializer, deserializer, or
  buffer with a local context;
- `ForwardToWithLocalCx`, which extracts or forwards the pair while preserving
  the context through wrappers, mutable references, and limited buffers;
- `HoldLocalContext`, which lets a type expose a local context when it
  intentionally stores one.

Serialization and packet codecs layer their context behavior on these types.
`WithLocalCx` implements serde and buffer traits in `rimecraft-local-cx`;
`SerdeCodec` and `EdcodeCodec` store the concrete local context type used by
their erased function pointers.

### Dynamic local contexts

When the concrete local-context type is not available at a generic boundary,
`local_cx::dyn_cx` provides:

- `ContextTable`, where each resource type is enabled explicitly;
- `DynamicContext`, which pairs a context with a table;
- `UnsafeDynamicContext`, which erases the table lookup and recovers `Copy`
  values by `TypeId`.

Dynamic contexts are an escape hatch for type erasure. They are unsafe because
they rely on the enabled type table matching the requested type, and they are
not a replacement for preserving the concrete `L` where it is already known.

## Using `Cx::LocalContext` versus a generic `LCx`

The choice is not about how important the context is. It is about whether the
type must use the exact local context selected by a particular global context,
or whether the operation can accept any compatible local context.

### Use `Cx::LocalContext<'a>` when the type is tied to its global context

Use the projected local-context type when a type already depends on `Cx` and
must store or expose an operation table whose context type is fixed by `Cx`.

Examples include:

- `ComponentType<'a, T, Cx>`, which stores codec functions parameterized by
  `Cx::LocalContext<'a>`;
- `RawErasedComponentType<'a, Cx>`, which erases component values but must keep
  the global context's canonical local-context type;
- `CodecRegistry<'a, Cx>`, which stores erased tracked-data codecs carrying
  `Cx::LocalContext<'a>`;
- implementations such as
  `SerializeWithCx<Cx::LocalContext<'a>> for ComponentMap<'a, Cx>`, where the
  map's component metadata already carries that same context type.

The projection keeps the metadata internally consistent. A `ComponentType`
registered for one `Cx` cannot silently retain a function table expecting a
different local-context type.

When the type itself is parameterized by `Cx`, do not add another independent
`LCx` parameter merely to carry this canonical context. The projection
`Cx::LocalContext<'a>` is already the correct association.

### Passively accept a generic `LCx` when the operation is context-agnostic

Accept a generic `LCx` or `L` when the type or operation does not care which
global context produced the handle. It only needs the handle to implement the
required `LocalContext<...>` providers.

This is the preferred pattern in low-level traits and reusable operations:

```rust
impl<'a, 'de, T, Cx, L> DeserializeWithCx<'de, L> for Reg<'a, T, Cx>
where
    Cx: RegistryCx,
    L: LocalContext<&'a Registry<T, Cx>>,
{
    // ...
}
```

`Reg<'a, T, Cx>` is parameterized by the global context and registry value type,
but its deserializer accepts any `L` that can acquire the matching registry.
This allows a test context, a borrowed runtime bundle, a dynamic context
wrapper, or another equivalent handle to be used without creating a new
specialized registry type.

The same style appears in method-level APIs:

```rust
impl<'a, Cx> ItemStack<'a, Cx> {
    pub fn empty<Local>(cx: Local) -> Self
    where
        Local: LocalContext<&'a Registry<RawItem<'a, Cx>, Cx>>,
    {
        // ...
    }
}
```

`Local` is a trait-implementation or method parameter, not a field of
`ItemStack`. The data type stays `ItemStack<'a, Cx>`.

The local-context utility traits themselves follow this principle. For example,
`SerializeWithCx<LocalCx>` and `DeserializeWithCx<'de, LocalCx>` are generic
over the context type, and `WithLocalCx<T, LocalCx>` carries one without
requiring it to come from a particular global context.

### Keep `LCx` out of ordinary data-type generics

Do not turn an ordinary game type into `Type<'a, Cx, LCx>` merely because one
operation needs a local context. Instead:

1. If the type stores canonical context-dependent codec metadata, project
   `Cx::LocalContext<'a>` from its existing `Cx` parameter.
2. If only methods or trait implementations need context, make `L` generic on
   those implementations and constrain it with the required `LocalContext<T>`
   bounds.
3. If the value is only being used during an operation, pass `cx.with(value)`
   as a `WithLocalCx<T, L>` at the call boundary rather than storing `L` in the
   type.

There are intentional exceptions whose purpose is to carry or erase the
context itself:

- `WithLocalCx<T, L>` pairs a value with a context;
- `ForwardToWithLocalCx` preserves that pairing through wrappers;
- `SerdeCodec<T, L, ...>` and `EdcodeCodec<T, L, ...>` store a context type in
  their erased function-pointer descriptors;
- seeds and context adapters such as `OptionSeed<T, L>` must carry `L` to
  forward it through a serde operation.

Those adapters are context plumbing. An ordinary domain type such as a
registry value, component map, item stack, or entity data type should retain
only its domain generics and accept a context passively at operation
boundaries.

## The implicit shared lifetime of a local context

There is no named `GlobalLifetime` or `LocalContext::Lifetime` associated item
in the base traits. Nevertheless, actual local contexts have an operation-wide
lifetime in practice.

The GAT in `ProvideLocalCxTy` chooses a lifetime at every use:

```rust
type LocalContext<'cx>: BaseLocalContext;
```

When a lifetime-bearing global-context bound is present, its lifetime and the
local context's GAT lifetime describe the same interval. For example,
`Cx: EntityCx<'a>` uses `'a` for the context's operation-dependent associated
types, while `Cx::LocalContext<'a>` is the matching handle for that interval.
When the operation accepts a generic `L` instead, `L` may have no lifetime
parameter of its own, but its acquired registry references still use the same
`'a`:

```rust
fn resolve<'a, Cx, L>(cx: L, id: &Cx::Id) -> Option<Reg<'a, RawThing<'a, Cx>, Cx>>
where
    Cx: RegistryCx,
    L: LocalContext<&'a Registry<RawThing<'a, Cx>, Cx>>,
{
    cx.acquire().get(&Query(id))
}
```

The global constraint lifetime and the local-context lifetime should therefore
be chosen from the same operation-wide `'a`. Replacing the local context with a
generic `L` changes how the handle is supplied, not which resource lifetime is
required.

That lifetime is typically the lifetime of the resources held by the local
context. A registry handle supplied by the context has the form
`&'a Registry<E, Cx>`, and values decoded from that registry have the same
lifetime, such as `Reg<'a, E, Cx>`. The local context, the registry reference,
the registry's element type, and the returned value are all instantiated with
the same `'a`.

For example, `ComponentMap` deserialization is parameterized by `'a` across all
of those pieces:

```rust
impl<'a, 'de, Cx> DeserializeWithCx<'de, Cx::LocalContext<'a>>
    for ComponentMap<'a, Cx>
where
    Cx: RegistryCx + ProvideLocalCxTy,
    Cx::LocalContext<'a>:
        LocalContext<&'a Registry<RawErasedComponentType<'a, Cx>, Cx>>,
{
    // ...
}
```

Here `'a` is not just the borrow of one local variable. It is the shared
lifetime of:

- the local-context GAT instantiation `Cx::LocalContext<'a>`;
- the registry reference `&'a Registry<...>`;
- registry element types such as `RawErasedComponentType<'a, Cx>`;
- the decoded `ComponentMap<'a, Cx>`.

All registries provided by the same local context are expected to remain valid
for that shared lifetime. This is the implicit "global" lifetime of an
operation: it covers the whole local context and every registry it supplies,
even though no base trait declares it as a single named lifetime.

The benefit is that a decoded reference can borrow an entry from any registry
provided by the context without introducing a separate lifetime for each
registry. The local context must outlive all values that borrow from its
resources.

Do not replace this lifetime with `'static` by default. A runtime context and
its registries may be created for an operation and dropped afterward. Choosing
`'a` at each use allows both long-lived and short-lived registry bundles;
`'static` should be reserved for resources that genuinely live for the entire
program.

## Keep contexts out of `util/`

Contexts are Rimecraft-level configuration mechanisms, not reusable primitives.
New global/local context abstractions must not be introduced under `util/`.
Utility crates should not:

- define new `Cx` or `LCx` type parameters on their core data types;
- introduce new global-context provider traits;
- depend on `rimecraft-global-cx` or `rimecraft-local-cx` to implement their
  basic functionality;
- make a general-purpose primitive depend on registries or operation resources.

The existing layering demonstrates the intended boundary:

- `rimecraft-edcode2` defines buffer encoding without knowing about local
  contexts; `rimecraft-local-cx` adds buffer and forwarding support in `core`;
- `rimecraft-serde-update` updates values without knowing about contexts;
  context-aware serde traits are layered over it in core crates;
- `rimecraft-voxel-math` defines plain positions with plain serde and edcode2
  implementations; registry-based resolution is implemented by the registry
  crate in `core`;
- `rimecraft-registry` owns `RegistryCx`, `Reg`, and their context-aware
  serialization rather than moving those capabilities into identifier or
  serialization utilities.

If a utility needs an extension point, express it as a plain trait or generic
parameter that does not mention Rimecraft contexts. A core crate can then
implement that trait for its `Cx` or provide a context-aware adapter.

Some existing input utilities currently expose provider hooks tied to
`GlobalContext`. Those are existing exceptions, not a precedent for adding new
context machinery under `util/`.

## Checklist

- A global context is a zero-sized `'static` marker type selected at compile
  time; it is not a runtime object.
- Put `Cx` bounds on a type only when forming its fields requires associated
  items from `Cx`; put operation-specific bounds on the narrowest impl or
  method.
- Combine recurring constraints in a small semantic composite trait with a
  blanket implementation; use `where` clauses for one-off combinations.
- Select a global-context type only when it is a build-wide representation,
  backend, extension, or policy choice that dependent crates must share; keep
  concrete instances and per-operation state in the local context.
- Add a lifetime to a global-context trait only when an associated type or
  method depends on it. The marker type itself remains `'static`.
- A local context is a small `Copy` handle that acquires concrete resources,
  typically registry references and operation capabilities.
- Use `Cx::LocalContext<'a>` when a type's stored context-bound metadata is
  fixed by its global context.
- Accept a generic `LCx`/`L` when an operation is reusable across compatible
  local contexts; do not add that parameter to the ordinary data type's generic
  list.
- The shared lifetime of a local context and all registries it provides is an
  implicit per-operation lifetime, instantiated through `LocalContext<'a>`, not
  a named lifetime in the base traits.
- Keep new context abstractions and dependencies out of `util/`.
