# Architecture Decision Records

ADRs capture decisions about the kit that are costly to reverse. Format: Status, Context, Decision, Consequences, Source. Only decisions already recorded in the suite docs are here; each cites its source. `FSD` = `../../../../docs/FSD_Stery_Suite.en.md`, `BRD` = `../../../../docs/BRD_Stery_Suite.en.md` (suite repo `docs/`).

## Index

| # | Title | Status |
|---|---|---|
| [0001](0001-shared-kit-lifted-from-sela.md) | Shared kit, lifted from SELA, product-agnostic | Accepted |
| [0002](0002-separate-module-and-tag-scheme.md) | Separate Go module, tag scheme, local wiring | Proposed |
| [0003](0003-tenant-rls-helper-in-kit.md) | Tenant RLS transaction helper lives in the kit | Accepted |
| [0004](0004-observability-optional-kit-module.md) | Observability as an optional kit module | Proposed |

## Status values

- **Proposed**: direction recorded, a named gate is still open (here: suite docs mark it `[INFERENCE]` or `tbd`).
- **Accepted**: in force; changes need a superseding ADR.
- **Superseded by NNNN** / **Deprecated**: kept for history, never deleted.

## Adding an ADR

1. File `NNNN-kebab-title.md`, next free number; keep 30-80 lines; cite the source (suite doc section or kit path).
2. Add a row to the index. Never edit an Accepted ADR's decision; supersede it.
3. A decision that changes a public package API also updates [api-standards](../../engineering/api-standards.md).
4. ADRs carry no work status; see [github-workflow](../../engineering/github-workflow.md).
