# 0003. Tenant RLS transaction helper lives in the kit

## Status

Accepted. Source: BRD D-SUI-08 (multi-tenancy invariant).

## Context

D-SUI-08 makes row-level security mandatory for HRIS, POS and the platform: `ENABLE` + `FORCE`, a `tenant_isolation` policy, `current_setting('app.tenant_id', true)::uuid` set per transaction; POS adds `app.store_id`; application role NOBYPASSRLS, separate migration role.

## Decision

The per-transaction setting is applied by one kit helper, so policies read the same keys in every product. Name in FSD/BRD is `kit/tenantdb.WithTenant`; the tree's name is `go/pgtenant.WithTenantTx(ctx, pool, tenantID, storeID, fn)`. It runs `set_config('app.tenant_id', $1, true), set_config('app.store_id', $2, true)` in a transaction, always sets `app.store_id` (empty when none), rejects empty `tenantID`, rolls back on error and panic (`go/pgtenant/pgtenant.go`).

## Consequences

- Changing the setting keys or signature breaks every RLS policy and call site in HRIS and POS: major change per [api-standards](../../engineering/api-standards.md).
- SELA has no tenant RLS change (D-SUI-08) and does not import `pgtenant`.
- Cross-tenant tests stay the product's job (D-SUI-08); `testdb` supplies the database.

## Source

BRD D-SUI-08; FSD 2.6.2 (`kit/tenantdb`); `go/pgtenant/pgtenant.go`.
