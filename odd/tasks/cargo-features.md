# Feature: Migrate from CLI codegen to Cargo feature flags

Migrate consumption from shadcn-style codegen (CLI copying validator sources) to
Cargo feature flags: enable countries on `idenumbra-std` or depend on
`idenumbra-<code>` directly.

## Specs

- S1: `idenumbra-std` declares one optional dependency per country crate and one feature per country (`arg`..`ven`), plus `all`.
- S2: Country crates are published (`publish = true`).
- S3: No codegen CLI; consumption happens via Cargo.
- S4: Publish workflow publishes core → 19 country crates → std.
- S5: README/AGENTS document feature-flag consumption.

## Tasks

- T1: Wire features/deps in `crates/std/Cargo.toml` — S1 — done
- T2: Remove `publish = false` from country crates — S2 — done
- T3: Remove `crates/cli` and its workspace member/alias — S3 — done
- T4: Update `publish.yml` (countries + no cli) — S4 — done
- T5: Update README and AGENTS — S5 — done
- T6: Verify build/test/fmt/clippy/doc + publish dry-run — S1-S5 — done

## Log

- L1: Original request verbatim: "el proyecto actualmente tiene una filosofía cli install owner code, es decir el cli copia los validadores en el el porycto que los usa, hay que migrar a uso mediante feature flag desde cargo, antes de comenzar realiza un plan"
- L2: Decision: reverse codegen model; alpha, breaking changes acceptable. Country crates published; CLI removed.
