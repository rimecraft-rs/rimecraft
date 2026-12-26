# architecture

## Modules and Crates

rimecraft is consisted of many modules, in the form of library crates.
Every crate should be treated and polished as a library. People could maintain
their own crates so the codebase won't fight against each other.

Below are rough categories of the crates:

- `util`: reusable primitives that are not meant to be served _only for_ rimecraft.
- `core`: rimecraft architectual definitions and Minecraft-specific semantics for both client and server.
- `server`: server-side (both dedicated and integrated) semantics.
- `client`: client-side semantics.
- `test`: reusable test contexts and utilites, alongwith unit tests.

## Global and Local Context

`Cx` appears throughout nearly every core type.
It is the central mechanism for avoiding a hard-coded game configuration.

A global context is a zero-sized marker type.
It supplies compile-time type and behavior choices through narrow provider traits:

- identifier and version types;
- NBT compound and array types;
- global context behaviors;
- extension types such as block-state and entity extensions;
- the associated local-context type;
- codec-related behavior.

The base definitions are in `global-cx`.

A local context is a small copyable runtime handle.
It provides concrete resources needed by an operation:

- references to registries;
- descriptor types;
- codec input or output resources;
- world or chunk-specific capabilities.

The base definitions are in `local-cx`.

The intended distinction is important:

- GlobalContext answers: “Which type system and configuration family are we using?”
- LocalContext answers: “Which concrete registries and resources are available during this operation?”

Neither is intended to be a mutable global singleton.
See [contexts](context.md) for the detailed rules and usage patterns.

## Type Erasure

Rimecraft is extensible, so heterogeneous components, entity data, registries,
and runtime codecs are stored behind erased handles. Erased values may borrow
from registries and are therefore not necessarily `'static`; type erasure uses
runtime type identity, function-pointer tables, invariant lifetimes, and
carefully audited unsafe downcasts. See [type erasure](type-erasure.md).

## Serialization

Serialization has two context-aware layers. `serde` implements the
data-oriented, format-independent equivalent of Minecraft's `Codec`, while
`edcode2` implements binary `PacketCodec`-style encoding and decoding;
`serde-update` adds in-place updating where needed. See
[serialization](serde.md) and [contexts](context.md).
