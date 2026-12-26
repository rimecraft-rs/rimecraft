# AGENTS.md

Rimecraft is a modular Rust Minecraft implementation built as a framework of
library crates. Preserve user changes and follow existing project conventions.

## Read first

Read the relevant files in `docs/` before changing architecture or APIs:

- `philosophy.md`: design principles and compatibility expectations.
- `architecture.md`: crate boundaries and the context model.
- `develop.md`: the workflow for porting a Vanilla feature.
- `context.md`, `serde.md`, and `type-erasure.md`: detailed implementation rules.

## Repository layout

- `crates/util/`: reusable, Rimecraft-independent primitives.
- `crates/core/`: shared architecture and game semantics.
- `crates/client/` and `crates/server/`: side-specific behavior.
- `crates/test/`: reusable test contexts, fixtures, and shared tests.

## Working rules

- Treat Vanilla Minecraft as the behavioral specification, not as the required
  internal architecture.
- Keep crates decoupled and avoid unnecessary dependencies or global mutable
  state. Consider allocation and performance costs.
- Follow the documented context, serialization, type-erasure, feature, and
  safety boundaries. Do not introduce context machinery into `util/`.
- Make the smallest coherent change, add focused tests, and do not reformat or
  rewrite unrelated code.
- As `docs/philosophy.md` requires, LLMs assist like a compiler rather than act
  as the developer. Humans guide the design and the whole process; do not
  dictate code or architecture or produce generated-looking boilerplate.

## Verification

Use `rg` for searches. For code changes, run formatting, Clippy, and relevant
tests; for broad changes, prefer:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-features --all-targets -- -D warnings
cargo test --workspace --all-features
```

For public API changes, also check documentation builds:

```sh
cargo doc --workspace --all-features
```
