# stery-kit documentation

Shared library for SELA, HRIS-Stery and POS-Stery: Go module `github.com/Briyantama/stery-kit/go` (`go/`) and npm `@stery/kit` (`web/`). It holds no product-specific code. Entry point and wiring snippets: [root README](../README.md).

**Tracker:** GitHub Issues in this repo plus user Project #1 "Stery Suite" are the only place work status lives. Docs carry no status. See [github-workflow](engineering/github-workflow.md).

**Source of truth:** `go/go.mod`, `web/package.json`, the source tree, and suite FSD 2.6.2-2.6.3 (`../../docs/FSD_Stery_Suite.en.md`). `Proposed` marks a standard the repo is silent on.

## Reading order

1. [System architecture](architecture/system-architecture.md): package map and consumers.
2. [Tech stack](architecture/tech-stack.md), [ADR index](architecture/adr/README.md).
3. [API standards](engineering/api-standards.md): the public surface and compat rules (most important).
4. [Coding standards](engineering/coding-standards.md), [design patterns](engineering/design-patterns.md), [testing](engineering/testing-strategy.md), [security](engineering/security-standards.md).
5. [GitHub workflow](engineering/github-workflow.md).
6. [Epic breakdown](planning/epic-breakdown.md), [roadmap](planning/implementation-roadmap.md), [dependencies](planning/dependencies.md), [risks](planning/risk-register.md).

## Index

| Doc | Purpose |
|---|---|
| [architecture/system-architecture.md](architecture/system-architecture.md) | Go packages, web modules, consumers, dependency graph |
| [architecture/tech-stack.md](architecture/tech-stack.md) | Pinned versions from manifests |
| [architecture/adr/README.md](architecture/adr/README.md) | Decisions about the kit, with sources |
| [engineering/github-workflow.md](engineering/github-workflow.md) | Tracker model, IDs, branches, DoD |
| [engineering/coding-standards.md](engineering/coding-standards.md) | Go and TS/Svelte rules |
| [engineering/testing-strategy.md](engineering/testing-strategy.md) | What runs, where, and gates |
| [engineering/security-standards.md](engineering/security-standards.md) | Trust boundaries of the shipped packages |
| [engineering/api-standards.md](engineering/api-standards.md) | Public package API, semver, consumer pinning |
| [engineering/design-patterns.md](engineering/design-patterns.md) | Patterns the kit uses and how to add one |
| [engineering/scalability-and-maintainability.md](engineering/scalability-and-maintainability.md) | Limits and upgrade paths |
| [planning/epic-breakdown.md](planning/epic-breakdown.md) | Epic, story, task that exist; package to consumer table |
| [planning/implementation-roadmap.md](planning/implementation-roadmap.md) | Stage order and kit entry/exit criteria |
| [planning/dependencies.md](planning/dependencies.md) | Consumers and the stage each aligns in |
| [planning/risk-register.md](planning/risk-register.md) | Risks (`RSK-nn`) |

Existing audits, kept in place: [design-audit-2026-11-11.md](design-audit-2026-11-11.md), [design-audit-2026-11-11-rerun.md](design-audit-2026-11-11-rerun.md). Web design system reference: [../web/docs/design-system.md](../web/docs/design-system.md), [../web/README.md](../web/README.md).

## Not written

| Doc | Why |
|---|---|
| `engineering/database-standards.md` | Kit ships no SQL and no schema (`git ls-files` has no `.sql`). `migrate`, `pgtenant`, `testdb` take the caller's migrations. The FSD 2.5.3 outbox schema (`kit/outbox`) is not in the tree; write this doc when it lands. |
| `planning/traceability.md` | Out of scope for this set. |

## Maintaining the docs

- A new Go package or npm export: update [system-architecture](architecture/system-architecture.md), [api-standards](engineering/api-standards.md) and the epic table in the same PR.
- A decision costly to reverse: new ADR, never edit an Accepted one.
