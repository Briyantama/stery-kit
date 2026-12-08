# 0001. Shared kit, lifted from SELA, product-agnostic

## Status

Accepted. Source: BRD D-SUI-01 (decision log, option A "Chosen").

## Context

SELA, HRIS-Stery and POS-Stery were built separately and share no code (BRD section 1). Each re-implements envelope, config, DB, test DB, object storage and health code. Maintenance cost reduction through one stack and a shared `kit` is a BRD objective (BRD objective 6).

## Decision

- Shared Go code lives in one kit imported by all products, lifted from SELA `apps/api/internal/{httpx,config,db,testdb,audit,piicrypt,objstore,health}`, plus new `tenantdb`, `session`, `outbox` (BRD D-SUI-01; FSD 2.6.2 gives per-package source and change).
- The kit holds no product-specific code: no claim names, schema names, routes, or product UI components (root [README](../../../README.md)).
- Lifting is real work, not a rename: SELA `internal/` is not importable from outside its module (FSD 2.1 notes).

## Consequences

- A breaking kit change breaks three products: compat rules in [api-standards](../../engineering/api-standards.md).
- Packages in the tree today: see [system-architecture](../system-architecture.md). FSD lists `config`, `audit`, `piicrypt`, `outbox`, `session` too; they are not in the tree (tracker task S1.1 says `piicrypt`, `audit`, `config` were not lifted). New work needs a new issue, see [epic-breakdown](../../planning/epic-breakdown.md).
- The tree also has packages FSD 2.6.2 does not list: `events`, `authn`, `ratelimit`, and the whole `web/` half.

## Source

BRD D-SUI-01, D-SUI-12 (S1 = kit extraction); FSD 2.6.2; `../../../../docs/tracking/tracker.json` task S1.1 (archive).
