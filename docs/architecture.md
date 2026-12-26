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
