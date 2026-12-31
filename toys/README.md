# Verification toys

Each toy targets one obligation from `obligations.json` and ships two variants
that differ only in the construct under test. The check must reject the `defect`
variant and accept the `sound` one. A toy that compiles both ways is a miss.

Governed by `drafts/2026-12-31/rattle-toys/prereg.md`. Bead `gc-amh8emu`.

| toy | obligation | grade vs Rust | mechanism |
|---|---|---|---|
| `absence-*` | `M1b` | L1 | a value absent from a parsed external representation is decoded as a valid value |
