# Adding a Vanilla feature

This document describes the usual process for porting a feature from Vanilla
Minecraft into Rimecraft. The goal is to preserve Vanilla behavior while fitting
the feature into Rimecraft's framework architecture instead of copying Java
structure directly.

Read [philosophy](philosophy.md), [architecture](architecture.md), and the
relevant specialized guides before starting. Human maintainers guide the design;
LLM assistance should remain an implementation aid, as described in
`philosophy.md`.

## 1. Identify the feature and its Vanilla reference

First determine what you are implementing and where it belongs:

- reusable, context-free primitives belong under `crates/util/`;
- shared architecture and game semantics belong under `crates/core/`;
- client-only or server-only behavior belongs under `crates/client/` or
  `crates/server/`;
- reusable test contexts and fixtures belong under `crates/test/`.

Find the corresponding Java package, class, and methods in Vanilla. Record both
Yarn and Mojang mapping names when available so the Rust code can later carry
accurate `remap` attributes.

## 2. Decide how much to implement now

Choose a coherent vertical slice rather than all closely related Vanilla
classes at once.

For example, the Vanilla `item` package contains definitions, stack behavior,
components, predicates, tooltips, and many special cases. If the current task
only needs to introduce item definitions, implement the definition and the
minimum registry/settings support it requires first. Do not add every item
behavior or subclass in one change.

Smaller changes are easier to review and refactor when later features reveal a
better model. Avoid speculative APIs, placeholder classes, and large amounts of
generated glue code.

Before editing, state what is included and what is intentionally deferred.

## 3. Study Vanilla and design the Rimecraft shape

Read the Vanilla implementation to understand its behavior and invariants, but
design the Rust representation at a higher level.

Consider:

- what owns the data, and whether it is compile-time configuration, a local
  resource, or object state;
- which parts are naturally closed and should become enum branches;
- which parts must remain open so extensions or mods can add types and behavior;
- which operations should be traits, registries, descriptors, or function
  tables;
- how the feature should depend on other crates without creating mutual hard
  dependencies;
- whether subsystem behavior should be optional capabilities that another
  system can adopt passively;
- allocation, ownership, and lifetime costs before choosing the representation;
- how values will eventually be identified, compared, serialized, and updated.

Treat Vanilla as the behavioral specification, not as an architectural template.
Avoid copying Java class hierarchies, mixin-oriented extension patterns, or
unnecessary global coupling.

## 4. Start from the most iconic part

Begin with the smallest concrete feature that demonstrates the design. A good
starting point for a registry feature, for example, is `SimpleRegistry`; it
forces the basic registration and lookup model to become concrete before more
advanced registry behavior is added.

While building that representative path, missing supporting pieces will become
visible. Implement those prerequisites as part of the same coherent change,
but keep the scope minimal.

At this stage, work at the detailed level while keeping priorities clear:

- implement the core data structures, invariants, and operations that carry
  real game semantics;
- implement supporting registry, context, identity, equality, hashing, or
  descriptor integration when the representative type requires it;
- skip Vanilla glue code, convenience overloads, and helpers that are not yet
  needed;
- do not add stubs merely to claim that a Vanilla API exists.

When Rimecraft intentionally replaces a Vanilla API with a different idiomatic
shape—for example, replacing a visitor API with an iterator API—consider keeping
the original shape as a thin compatibility shim and marking it deprecated. The
shim should delegate to the preferred API rather than duplicate logic. This
signals to other crate authors that the feature is already implemented and
reduces the chance that they will implement a second, incompatible version.

The first implementation should make the common path usable and leave obvious
extension points for the rest.

## 5. Implement `serde` and `edcode2` codecs

When the feature needs persistence or networking, implement its codecs before
considering the type port complete.

- Use `serde` and the context-aware `SerializeWithCx`/`DeserializeWithCx` traits
  for data-oriented, `Codec`-like representations.
- Use `edcode2` and context-aware `Encode`/`Decode` implementations for binary
  `PacketCodec`-like representations.
- Carry registries and operation resources through `LocalContext` rather than
  global state.
- Implement `serde-update::Update`, or a manual update path where appropriate,
  when existing values must be updated in place.

Vanilla may use several codecs for the same Rust type, for example human-readable
and network forms, different string/integer representations, or multiple
protocol revisions. Do not force distinct Vanilla wire formats into one codec.
Represent them with clear wrapper types, as done by the `serde-compat` UUID
wrappers, and implement the relevant codecs for each representation.

At minimum, add a basic round-trip test and a representative decode failure.
See [serde](serde.md) for the serialization architecture and recipes.

## 6. Write tests and documentation

Tests may be simple. Contexts, registries, erased types, and codecs form complex
systems that are often difficult to isolate; prefer focused smoke tests and
small unit tests over elaborate harnesses or exhaustive mocking.

Useful tests usually include:

- unit tests for the core invariants and the most important methods;
- registry or context integration tests using `crates/test/` where appropriate;
- `serde` and `edcode2` round-trip smoke tests for the relevant representations;
- behavior tests that capture the Vanilla-compatible semantics being ported.

Document public APIs and explain non-obvious ownership, lifetime, or extension
decisions. Update the relevant guide under `docs/` if the feature establishes a
new architectural convention.

Run formatting, Clippy, tests, and documentation checks as described in
`AGENTS.md`.

## 7. Add Vanilla mapping attributes where appropriate

`remap` markers are not mandatory. They are mainly useful—and essential for
exact API counterparts—to show which Vanilla class, method, or constant an item
was ported from. Omit them when the Rust design is intentionally different and
there is no exact Vanilla counterpart.

For an item such as a type, constant, free function, or alias, use `remap`:

```rust
#[remap(yarn = "Text", mojmaps = "Component")]
pub type Text<Cx> = /* ... */;
```

For a method or associated function, use `remap_method`:

```rust
#[remap_method(yarn = "getContent", mojmaps = "getContents")]
pub fn content(&self) -> &T {
    &self.content
}
```

Use exact mapping names, adding both `yarn` and `mojmaps` when known. Keep the
Rust identifier idiomatic; the attribute records the Java names it corresponds
to. Use `remap_method` for exact methods and associated functions, and avoid the
deprecated `remap_fn` attribute.

## Completion checklist

- The implemented slice and deferred behavior are clear.
- Vanilla behavior was used as the specification, not copied as architecture.
- The Rust design leaves appropriate extension points and avoids hard coupling.
- Required context, registry, and identity infrastructure is implemented.
- `serde` and `edcode2` codecs cover the relevant Vanilla representations.
- Focused tests and documentation are present.
- Exact Vanilla API counterparts carry accurate `remap`/`remap_method`
  annotations where appropriate.
