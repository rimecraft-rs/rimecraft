# Serialization and deserialization

Rimecraft keeps two serialization families separate:

- `serde` is used for data-oriented, format-independent representation of game
  data. It corresponds most closely to Minecraft Java Edition's `Codec` over a
  `DynamicOps`.
- `edcode2` is used for binary network representation. Its `Encode` and
  `Decode` traits correspond to Minecraft's `PacketCodec` over a byte buffer.

Both families can carry a `LocalContext` so that serialization code can look up
registries and other runtime resources without global mutable state. The
`local-cx` crate supplies the context-carrying traits, wrappers, and erased
codec types for both families.

## Crate map

| Crate / module | Responsibility |
| --- | --- |
| `rimecraft-local-cx` | `LocalContext`, `WithLocalCx`, context-aware codec traits, and forwarding wrappers |
| `local_cx::serde` | `SerializeWithCx`, `DeserializeWithCx`, serde seeds, and erased-serde serialization |
| `local_cx::nbt` | Context-aware NBT read/write/update traits |
| `local_cx::edcode` | `Buf`/`BufMut` implementations and forwarding for context-carrying buffers |
| `local_cx::dyn_codecs` | Runtime-erased `SerdeCodec` and `EdcodeCodec`, plus their construction macros |
| `rimecraft-serde-update` | `Update`, in-place deserialization, and erased updates for trait objects |
| `rimecraft-edcode2` | `Encode`, `Decode`, `DecodeSeed`, binary codec helpers, and optional derive macros |
| `rimecraft-serde-compat` | Wrappers matching Minecraft codec representations, such as UUID codecs |
| `rimecraft-serde-humanreadctl` | A serde adapter that overrides `is_human_readable` for a format |
| `rimecraft-global-cx` | Global context traits, NBT bridge traits, the NBT packet wrapper, and the `Nbt` edcode adapter |

The crates are feature-gated. In particular, `rimecraft-local-cx` provides
`serde`, `erased-serde`, `edcode`, and `dyn-codecs`; `rimecraft-serde-update`
provides `erased`; and `rimecraft-edcode2` provides `derive`.

## `serde` and `serde-update`: Minecraft `Codec`

### Why serde represents `Codec`

Minecraft's `Codec<A>` encodes and decodes a value through a `DynamicOps<T>`,
allowing the same codec to work with JSON, NBT, and other data models. In
Rimecraft, serde's `Serializer` and `Deserializer` are the equivalent
format-independent boundary. A format's serde implementation can be JSON, NBT,
or any other serializer.

The main difference is architectural: serde streams between a Rust value and a
serializer-driven data model, while Minecraft's `Codec` produces intermediate
`DynamicOps` values. Rimecraft does not have a separate `MapCodec` type either.
Record-like Minecraft codecs are written with serde's `serialize_struct` or
`serialize_map`, and extension fields can be flattened with `serde_private`'s
flat-map adapters.

`Codec.dispatch` is also not a special serde feature. Rimecraft implements it
explicitly with:

- the conventional `TYPE_KEY` constant, whose value is `"type"`;
- a registry or local lookup that resolves the tag to a concrete codec;
- runtime-erased codecs in `local_cx::dyn_codecs`;
- `serde_private` content buffering when a map must first be inspected for its
  tag and then replayed into the selected codec.

### Plain serde and context-aware serde

Ordinary serde traits have no parameter for a runtime context. Rimecraft adds
two traits in `local_cx::serde`:

```rust
pub trait SerializeWithCx<LocalCx> {
    fn serialize_with_cx<S>(
        &self,
        serializer: WithLocalCx<S, LocalCx>,
    ) -> Result<S::Ok, S::Error>
    where
        S: serde::Serializer;
}

pub trait DeserializeWithCx<'de, LocalCx>: Sized {
    fn deserialize_with_cx<D>(
        deserializer: WithLocalCx<D, LocalCx>,
    ) -> Result<Self, D::Error>
    where
        D: serde::Deserializer<'de>;
}
```

`WithLocalCx<T, L>` attaches a context value `L` to a value, serializer,
deserializer, or codec seed. The local context is a side channel; it is not
encoded into the output.

Two blanket implementations connect plain serde to the context-aware API:

- any `T: serde::Serialize` automatically satisfies `SerializeWithCx<L>` for
  every `L`;
- any `T: serde::Deserialize<'de>` automatically satisfies
  `DeserializeWithCx<'de, L>` for every `L`.

This means leaf types such as `String`, `BlockPos`, `Identifier`, and
`serde_compat::IntStreamCodec` require no special context code. For a type that
really needs the context, implement `SerializeWithCx` or `DeserializeWithCx`
manually instead of `serde::Serialize` or `serde::Deserialize`. A type normally
uses one side of this bridge: once it has a plain `Serialize` implementation, it
already has blanket `SerializeWithCx` implementations for every context.

In the other direction, `WithLocalCx<T, L>` itself implements
`serde::Serialize`, and `WithLocalCx<PhantomData<T>, L>` implements
`serde::DeserializeSeed`. Therefore the usual call sites are:

```rust
// Serialization: pass a context-carrying value to any serde format.
let bytes = fastnbt::to_bytes(&local_cx.with(&value))?;

// Deserialization with a seed.
let value = map.next_value_seed(local_cx.with(PhantomData::<MyType>))?;

// Or invoke the context-aware trait directly.
let value = MyType::deserialize_with_cx(local_cx.with(&mut deserializer))?;
```

For an `Option<T>` whose `T` needs a context, `local_cx::serde::codecs::OptionSeed`
carries `L` through `deserialize_option` and calls `T::deserialize_with_cx` only
for `Some`.

### Serde as a runtime codec

A Minecraft `Codec` is a value that can be stored in a registry and invoked for
a type at runtime. Rimecraft's serde equivalent is the pair
`local_cx::dyn_codecs::SerdeCodec` and `UnsafeSerdeCodec`.

`UnsafeSerdeCodec<L, DynS, Dyn>` stores two function pointers:

- a serializer accepting `WithLocalCx<&Dyn, L>` and returning an
  `erased_serde::Serialize` trait object;
- a deserializer accepting an erased deserializer and `L`, and returning
  `Box<DynS>`.

`SerdeCodec<T, L, DynS, Dyn>` adds a `PhantomData<T>` marker so the concrete
type is present at the type level while the value remains copyable and storable
in a registry. For example, component types use `Object` as the boxed erased
value and `dyn Any` as the input object type.

The usable pattern is usually the macro in `local_cx::dyn_codecs`:

```rust
let codec = local_cx::serde_codec!(Local<MyLocalCx<'a>> Foo: Any + 'a);
```

The trait after the colon is the erased trait used by the registry; the
concrete `Foo` is recovered inside the generated functions. These codecs are
used for component types and polymorphic registry values such as game-event
position sources. Entity tracked data uses the corresponding erased
`EdcodeCodec` described below.

`SerdeCodec` is an erasure boundary, not the normal serde implementation trait.
Code whose concrete type is statically known should call
`SerializeWithCx`/`DeserializeWithCx` or use `WithLocalCx` directly. Only use
`SerdeCodec` when heterogeneous concrete types must be stored and invoked
through a common runtime representation, such as component metadata or
dispatched registry values. Erasure additionally requires `Send + Sync`, boxing
on decode, function-pointer dispatch, and the unchecked pointer casts used by
`serde_codec!`.

For a dispatched `Codec`, the normal serialization pattern is to write the
`type` field and then flatten the selected codec's map into the same map. In
`server/world/src/game_event.rs`, `PositionSource` serialization writes
`TYPE_KEY` and passes the erased serializer through
`serde_private::ser::FlatMapSerializer`. Deserialization collects all fields
except `type` into `serde_private::de::Content`, resolves the type through the
local context, and replays the remaining content into that codec's erased
deserializer.

### In-place deserialization with `serde-update`

`rimecraft-serde-update` provides:

```rust
pub trait Update<'de> {
    fn update<D>(&mut self, deserializer: D) -> Result<(), D::Error>
    where
        D: serde::Deserializer<'de>;
}
```

Its blanket implementation delegates to
`serde::Deserialize::deserialize_in_place`. That is useful when a value must be
updated rather than replaced:

- an entity has already been instantiated from its registry type before its
  saved fields are read;
- block entity data must be inserted into an existing instance while preserving
  its position, state, and relationships;
- a `PalettedContainer` can reuse its palette list and precomputed dimensions;
- an existing `State` can replace its interned state handle without rebuilding
  the surrounding object graph.

Entity deserialization shows the extension-field pattern. Records such as
`RawEntity` consume their known fields (`Pos`, `Motion`, `Rotation`, `UUID`,
`data`, and so on), collect every other field as
`(Content, Content)`, and pass those fields to the extension and data portions:

```rust
this.ext.update(serde_private::de::FlatMapDeserializer(
    &mut collect,
    PhantomData,
))?;
this.data.update(serde_private::de::FlatMapDeserializer(
    &mut collect,
    PhantomData,
))?;
```

The same approach is used for block entities: resolve and instantiate the block
entity type, update its data from the remaining flattened map, and then attach
the deserialized component map.

`serde-update`'s optional `erased` feature supplies `ErasedUpdate<'de>`, an
object-safe update trait, together with `update_trait_object!` and the
`__internal_update_from_erased!` helper. Entity and block-entity `ErasedData`
traits use these so a `dyn ErasedData` can participate in `Update` even though
ordinary serde `Deserialize` is not object-safe.

### Related serde adapters

- `serde_private` supplies `Content`, `ContentVisitor`, `FlatMapSerializer`,
  `FlatMapDeserializer`, and `ContentDeserializer`. These are essential for
  preserving unknown fields for extensions and for two-pass type dispatch.
- `rimecraft-serde-compat` contains wrappers whose serialized shape matches a
  specific Minecraft codec. `IntStreamCodec<Uuid>`, `StringCodec<Uuid>`, and
  `VanillaCodec<Uuid>` are implemented there. Entity UUIDs use
  `IntStreamCodec` to match the four-int representation.
- `rimecraft-serde-humanreadctl` wraps a serializer or deserializer and forces
  its `is_human_readable` answer. This allows the same codec to select JSON-like
  or binary/NBT-like representations independently of the underlying format.
- `global_cx::ProvideNbtTy` supplies the context-specific NBT compound and
  array types and a serde deserializer for a compound. `local_cx::nbt` supplies
  `ReadNbtWithCx`, `WriteNbtWithCx`, and `UpdateNbtWithCx` so the same serde
  codecs can be used for context-aware NBT. The test context implements these
  with `fastnbt`; production contexts can supply another NBT implementation.

## `edcode2`: Minecraft `PacketCodec`

### Traits and byte buffers

Minecraft's `PacketCodec<B, A>` describes conversion between a value of type
`A` and a `FriendlyByteBuf`. Rimecraft splits the two directions in
`rimecraft-edcode2`:

```rust
pub trait Encode<B> {
    fn encode(&self, buf: B) -> Result<(), BoxedError<'static>>;
}

pub trait Decode<'de, B>: Sized {
    fn decode(buf: B) -> Result<Self, BoxedError<'de>>;

    const SUPPORT_NON_IN_PLACE: bool = true;

    fn decode_in_place(&mut self, buf: B) -> Result<(), BoxedError<'de>> {
        *self = Self::decode(buf)?;
        Ok(())
    }
}
```

`B` is generic over `bytes::BufMut` for encoding and `bytes::Buf` for decoding.
This is the binary counterpart to Minecraft's packet buffer rather than a serde
data model.

When runtime erasure is needed, `local_cx::dyn_codecs::EdcodeCodec` combines an
encode function and a decode function into a copyable codec value. The component
crate aliases this type as `PacketCodec`; entity tracked data similarly uses
`EdcodeCodec` for each data entry. Thus the conceptual Minecraft
`PacketCodec` is `edcode2::{Encode, Decode}` at the typed layer, and
`EdcodeCodec` at the erased registry layer.

As with `SerdeCodec`, use `EdcodeCodec` only at a genuine type-erasure
boundary. A statically typed field or packet should directly call
`Encode::encode`/`Decode::decode` on its concrete type. Wrapping every type in
`EdcodeCodec` adds boxing, indirect calls, the `SUPPORT_NON_IN_PLACE`
requirement, and unsafe concrete-type recovery without providing any benefit
when the type is already known.

### Built-in wire helpers

`rimecraft-edcode2` implements codecs for:

- primitive integers and floats in `bytes`' big-endian encoding;
- `bool` as one byte (`0` or `1`);
- `Variable<T>` for Minecraft variable-width integers and longs;
- `String`, `Box<str>`, and `Cow<str>` with a variable-length byte prefix;
  decoding enforces a maximum string length;
- `ByteArray<T>` for length-prefixed bytes;
- `Option<T>` with a boolean presence byte;
- vectors, boxed slices, maps, sets, and tuples up to eleven elements;
- `LengthPrepended<T>`, which writes a variable-length byte count and limits
  decoding through `bytes::buf::Take`;
- `FixedLength<T>`, which encodes a sequence without a length prefix.

`LengthPrepended` is useful when the inner value has its own codec or when the
decoded value must be restricted to a bounded region. For seed-based decoding it
uses `DecodeSeed`. `PhantomData<T>` also implements `DecodeSeed`, which allows
the same decoding machinery to be used for statically known types and for
caller-supplied state.

`Decode::SUPPORT_NON_IN_PLACE` is significant. Slices and paletted containers can
decode directly into existing storage and mark non-in-place decoding as
unsupported. The erased `edcode_codec!` macro asserts
`SUPPORT_NON_IN_PLACE` because it must return a newly boxed value. Such codecs
must provide a working `decode` implementation if they are to be registered as
erased packet codecs.

### Packets that contain NBT

Rimecraft supports NBT payloads inside binary packets through two wrappers:

- `global_cx::edcode::Nbt<T, Cx>` uses the global-context traits
  `WriteNbt` and `ReadNbt` and implements `Encode`/`Decode` for any byte buffer.
  Text uses this as `EdcodeSeed<Cx>`.
- `local_cx::edcode_codec!(Nbt<Cx> T: Trait + 'a)` uses the context-aware
  `WriteNbtWithCx` and `ReadNbtWithCx` traits. The generated packet codec
  reserves the normal buffer and delegates the payload to the global context's
  NBT implementation, passing the current local context.

This is how a serde-style data codec can be reused on a packet path when the
protocol specifies an NBT payload. It does not make the packet itself a serde
format: the outer packet framing and field order remain `edcode2` code.

### Wire-format examples in the codebase

- `Reg` implements `Encode` by writing its raw registry index, and `Decode`
  resolves that index through the local context's registry.
- `RefEntry` writes `raw_id + 1`; `Entry` reserves `0` for an inline/direct
  value and uses `raw_id + 1` for a registry reference.
- `ComponentChanges` writes separate present and absent counts, then all added
  values followed by all removed type IDs.
- `ItemStack` handles an empty stack with a zero count sentinel; otherwise it
  delegates to the item and component-change codecs.
- `PositionSource` writes its registry type followed by the selected packet
  codec's payload, mirroring the serde dispatch path.

These choose their own field ordering and special cases, which is why packet
codecs are generally implemented manually.

## How `LocalContext` travels through codecs

A codec never serializes its `LocalContext`; it carries the context as a
copyable side channel in `WithLocalCx<T, L>`. Codec types usually refer to it as
`Cx::LocalContext<'a>`, while the caller attaches the live handle with
`cx.with(...)`. The wrapper's public `local_cx` field remains available
throughout the operation.

### Through serde

- **Serialization:** `cx.with(&value)` wraps the value in `WithLocalCx`.
  Its `serde::Serialize` implementation calls `SerializeWithCx` with a
  `WithLocalCx` containing both the real serializer and the same `L`. A manual
  codec copies `serializer.local_cx` and wraps nested context-dependent fields
  as `local_cx.with(&field)`; plain serde fields need no wrapper. An erased
  `UnsafeSerdeCodec` follows the same path with `cx.with(object)`.
- **Deserialization:** `cx.with(PhantomData::<T>)` is a `DeserializeSeed` that
  invokes `T::deserialize_with_cx`, or the caller can invoke that method
  directly with `cx.with(deserializer)`. Context is forwarded to a known nested
  type with `map.next_value_seed(cx.with(PhantomData::<FieldTy>))`, to an
  optional value with `OptionSeed`, and to a runtime-selected value through the
  erased codec's `de` function.
- **Registry lookup:** context-consuming codecs call `cx.acquire()` when they
  need a registry. For example, serde `Reg` writes a stable identifier and
  resolves that identifier through the registry while deserializing.
  `ComponentMap` reads a component type with a context-carrying seed and passes
  the same context on to that type's value codec.
- **Lifetimes:** decoded values may borrow from resources behind the local
  context. Both the input lifetime `'de` and the context/result lifetime `'a`
  are therefore significant; the local context must outlive any value borrowing
  from it.

### Through `edcode2`

`WithLocalCx<T, L>` implements `Buf` and `BufMut` by delegating to `inner`.
The context therefore travels alongside the bytes without appearing on the
wire.

- Context-aware packet codecs accept a forwarding buffer such as
  `Fw: ForwardToWithLocalCx<Forwarded: BufMut, LocalCx = Cx::LocalContext<'a>>`.
  `Fw::forward()` exposes the inner buffer and the same `local_cx`.
- Forwarding also preserves `local_cx` through mutable references,
  `bytes::buf::Limit`, and `bytes::buf::Take`. Nested codecs should receive the
  `WithLocalCx` buffer, not a bare inner buffer, so the context continues to
  travel down the packet.
- Encoding may use the context to map an identifier to a network raw ID, while
  decoding uses it to resolve that raw ID back to a registry reference.
  Codecs that only write an already-known raw ID need the context only on the
  decoding path.

The complete packet path is simply:

```rust
let mut bytes = Vec::new();
changes.encode(cx.with(&mut bytes))?;

let decoded = ComponentChanges::decode(cx.with(bytes.as_slice()))?;
```

## Implementing codecs

### Standard serde for context-free types

If a type has no registry, descriptor, or other runtime dependency, implement
ordinary serde. Derive is appropriate for leaf types and private wire-format
helpers:

```rust
#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
struct SerializedBorder {
    #[serde(rename = "BorderCenterX")]
    center_x: f64,
    #[serde(rename = "BorderCenterZ")]
    center_z: f64,
}
```

This is also how generic types can use derive when their type parameters
themselves implement the standard serde traits. `text::style::Style<Ext>` is one
example: it derives serde generically and uses `#[serde(flatten)]` for `Ext`.
`RawText<T, StyleExt>` is implemented manually because its on-wire form is an
untagged choice among a literal string, a list, a boolean, a number, and an
object, and deserialization must convert literals through `T: Plain`.

### Implementing a context-aware serde codec

For a type that needs a registry or other runtime resource:

1. Choose the local-context type parameter. Production types commonly tie it to
   the global context as `Cx::LocalContext<'a>`.
2. Implement `SerializeWithCx<Cx::LocalContext<'a>>`. Destructure
   `WithLocalCx` to obtain the inner serializer and a copy of the context.
3. Implement `DeserializeWithCx<'de, Cx::LocalContext<'a>>`, usually with a
   custom `Visitor`, `DeserializeSeed`, or registry lookup.
4. Wrap every nested value that requires context with `local_cx.with(value)` or
   decode it with a context-carrying seed.
5. If a reference to the type itself must be serialized through
   `WithLocalCx`, implement `SerializeWithCx` for `&MyType` as a forwarding
   implementation. This is necessary for manually context-aware types because
   `&T: Serialize` only exists for types implementing plain `serde::Serialize`.

A typical manual serializer has this shape:

```rust
impl<'a, Cx> SerializeWithCx<Cx::LocalContext<'a>> for Holder<'a, Cx>
where
    Cx: MyCx,
    Cx::Id: serde::Serialize,
{
    fn serialize_with_cx<S>(
        &self,
        serializer: WithLocalCx<S, Cx::LocalContext<'a>>,
    ) -> Result<S::Ok, S::Error>
    where
        S: serde::Serializer,
    {
        let local_cx = serializer.local_cx;
        let mut state = serializer
            .inner
            .serialize_struct("Holder", 2)?;
        state.serialize_field("entry", &local_cx.with(&self.entry))?;
        state.serialize_field("nested", &local_cx.with(&self.nested))?;
        state.end()
    }
}
```

For deserialization, either mirror the fields with a `Visitor` or deserialize a
private DTO whose context-dependent fields are replaced by
`map.next_value_seed(...)` calls. If the format is type-dispatched, inspect
`TYPE_KEY` first, resolve the concrete type from the registry, and replay the
remaining fields through that codec. Do not deserialize unknown fields into
their final types before the codec has been selected.

### Registering an erased serde codec

This step is only for type-erased APIs. Ordinary statically typed values should
stop at `SerializeWithCx`/`DeserializeWithCx` and should not be wrapped in
`SerdeCodec`.

Once the concrete type implements `SerializeWithCx`/`DeserializeWithCx`, use
the macro to build a copyable runtime codec:

```rust
const fn foo_serde_codec<'a>() -> component::SerdeCodec<'a, Foo, Local<'a>> {
    local_cx::serde_codec!(Local<Local<'a>> Foo: Any + 'a)
}
```

The concrete type must satisfy the erased trait expected by the caller, such as
`Any`, and must be `Send + Sync` when that is required by the entity or
component registry. `serde_codec!` uses pointer casts to erase the concrete
type; the caller must therefore ensure that the codec is stored only in a
context where the erased object really has that type.

The generated serializer operates on `&Foo`, so a manually context-aware type
must also implement `SerializeWithCx` for `&Foo`. Plain serde types get this
automatically through the standard blanket implementation.

For a component type, attach both codecs through the builder:

```rust
let component_ty = ComponentType::<'_, Foo, Cx>::builder()
    .packet_codec(foo_edcode_codec())
    .serde_codec(foo_serde_codec())
    .build();
```

The packet codec is required for a component type; the serde codec is optional.
A missing serde codec marks the component as transient, so persistent maps skip
it while packet component changes can still contain it.

### Implementing an `edcode2` codec

A basic type encodes and decodes its fields in explicit wire order:

```rust
impl<B> Encode<B> for Foo
where
    B: BufMut,
{
    fn encode(&self, mut buf: B) -> Result<(), edcode2::BoxedError<'static>> {
        buf.put_i32(self.value);
        self.info.encode(&mut buf)?;
        Ok(())
    }
}

impl<'de, B> Decode<'de, B> for Foo
where
    B: Buf,
{
    fn decode(mut buf: B) -> Result<Self, edcode2::BoxedError<'de>> {
        let value = buf.get_i32();
        let info = String::decode(&mut buf)?;
        Ok(Self { value, info })
    }
}
```

Use `Variable<T>` or `BufExt::get_variable`/`BufMutExt::put_variable` when the
protocol expects a VarInt/VarLong, and use the raw `put_*`/`get_*` methods when
it expects fixed-width values. Do not rely on Rust field layout or
`serde`'s field names: each packet field must be read and written in the exact
order and width required by the protocol.

When decoding needs to preserve an existing allocation, implement
`decode_in_place`. The mutable slice (`&mut [T]`) and `PalettedContainer`
implementations do this. By default, decoding creates a new value and replaces
`*self`.

For a context-aware packet codec, use `ForwardToWithLocalCx` instead of a plain
`BufMut` bound:

```rust
impl<'a, Cx, Fw> Encode<Fw> for MyPacket<'a, Cx>
where
    Cx: MyCx,
    Fw: ForwardToWithLocalCx<
        Forwarded: BufMut,
        LocalCx = Cx::LocalContext<'a>,
    >,
{
    fn encode(&self, buf: Fw) -> Result<(), edcode2::BoxedError<'static>> {
        let mut buf = buf.forward();
        let registry = buf.local_cx.acquire();
        let raw_id = registry.get(&Query(&self.key))
            .map(Reg::to_raw_id)
            .ok_or_else(|| format!("unknown key: {}", self.key))?;

        buf.inner.put_variable(raw_id as u32);
        self.payload.encode(&mut buf)?;
        Ok(())
    }
}
```

The `BufMut` bound carries through to nested types only when the nested codec
also accepts the context-carrying buffer. Keep the context in the buffer all
the way down the packet instead of acquiring it from a separate global.

To register an erased packet codec, use:

```rust
const fn foo_edcode_codec<'a>() -> component::PacketCodec<'a, Foo, Local<'a>> {
    local_cx::edcode_codec!(Local<Local<'a>> Foo: Any + 'a)
}
```

The erased packet codec requires `Foo` to implement
`Encode<WithLocalCx<&mut dyn BufMut, L>>` and
`Decode<'de, WithLocalCx<&mut dyn Buf, L>>`, with
`Decode::SUPPORT_NON_IN_PLACE = true`.

The same macro also has an NBT form:

```rust
const fn foo_nbt_codec<'a>() -> component::PacketCodec<'a, Foo, Local<'a>> {
    local_cx::edcode_codec!(Nbt<MyGlobalCx> Foo: Any + 'a)
}
```

The NBT form does not require `Foo: Encode/Decode`; it requires the global
context to implement `WriteNbtWithCx<&Foo, _>` and
`ReadNbtWithCx<Foo, _>`. This keeps the packet outer layer binary while
delegating the inner payload to serde-based NBT.

### Why derive is often ineffective

Derive is useful for simple, context-free values, but it cannot express the
main architectural requirements of this codebase.

For `serde`:

- `#[derive(Serialize, Deserialize)]` generates implementations of the standard
  serde traits. It does not generate `SerializeWithCx` or `DeserializeWithCx`,
  and it has no way to pass a `LocalContext` to a field.
- Generated bounds follow `T: Serialize`/`Deserialize` and cannot infer that a
  generic `Cx` selects an associated `Cx::LocalContext<'a>`, that a registry
  must be acquired, or that a decoded value borrows from that registry.
- It cannot perform registry lookup, type-tag dispatch, dynamic codec
  selection, in-place updates, or splitting unknown fields for extensions.
- `#[serde(bound(...))]` can adjust bounds for plain generic wrappers, but it
  cannot introduce a context argument or change how a nested field is
  deserialized.

For `edcode2`:

- The derive macros currently support only fieldless enums.
- An enum must have `#[repr(u8/u16/u32/u64/i8/i16/i32/i64)]`, an explicit
  discriminant on every variant, and no variant fields. Structs and unions are
  rejected.
- The generated implementation only quantifies over the buffer type `B`; it
  does not substitute generic type parameters from the derived enum, so a
  generic enum is not supported by the macro in its current form.
- It cannot express local context, registry ID lookup, conditional fields,
  protocol versions, special zero-value cases, length prefixes, or in-place
  decoding. A fieldless enum whose wire value is simply its explicit
  discriminant can use the derive; most game types and packet codecs cannot.

A useful rule is:

| Type | Recommended implementation |
| --- | --- |
| Plain scalar, coordinate, identifier, UUID wrapper | Standard serde; manual `edcode2` when it crosses a packet boundary |
| Private DTO with no registry dependencies | Optional standard serde derive |
| Generic wrapper over plain serde fields, such as `Style<Ext>` | Standard serde derive with appropriate bounds |
| Registry ref, component map, item stack, chunk section | Manual `SerializeWithCx`/`DeserializeWithCx` and/or context-aware `Encode`/`Decode` |
| Polymorphic or heterogeneous registry value | Manual codec plus `serde_codec!`/`edcode_codec!`; otherwise call the typed codec directly |
| Existing object that must be updated in place | `rimecraft_serde_update::Update`, usually manually for trait objects or allocation reuse |
| Fieldless integer enum with an exact discriminant wire format | `edcode2` derive |

In short, serde and edcode2 provide the reusable low-level mechanics, while the
context-aware traits, explicit codecs, and erased dispatch layer supply the
Minecraft `Codec` and `PacketCodec` semantics.
