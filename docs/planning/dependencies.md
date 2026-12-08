# Dependencies

Who depends on the kit, and what the kit depends on. Stage meaning: [implementation-roadmap](implementation-roadmap.md).

## Consumers

| Consumer | Repo | Stage that aligns it | Go wiring | Web wiring | CI wiring |
|---|---|---|---|---|---|
| SELA | `SELA/` | S1 (adopts kit, behavior preserved) | `apps/api/go.mod` `replace` | `file:` for `@stery/kit` | `.github/actions/setup-sela/action.yml` pins a kit commit |
| POS-Stery | `POS-Stery/` | S2 | `apps/api/go.mod` `replace` | `file:` | `.github/workflows/ci.yml` checks kit out, unpinned |
| HRIS-Stery | `HRIS-Stery/` | S3 | `apps/api/go.mod` `replace` | `file:` | `.github/workflows/ci.yml` checks kit out, unpinned; `npm ci` in `../stery-kit/web` |
| Platform | suite repo | S1 (IAM/ENT) | FSD target: `kit/` inside the suite repo, not wired from this tree | `apps/web` target | n/a |

Evidence: root [README](../../README.md) "Using it from a product"; the named files in each product.

## Graph

```mermaid
flowchart TD
  Kit["stery-kit (go/ + web/)"]
  SELA --> Kit
  POS["POS-Stery"] --> Kit
  HRIS["HRIS-Stery"] --> Kit
  Suite["stery-suite platform (target)"] -.-> Kit
  Kit --> PG[(PostgreSQL)]
  Kit --> RD[(Redis-protocol store)]
  Kit --> S3[(S3-compatible store)]
```

## Rules

- Kit never depends on a product; products depend on the kit.
- Merge order: kit change with consumer PRs prepared, then consumers bump a pin (SELA) or pick it up on the next CI run (HRIS, POS).
- Cross-repo "blocked by" links go on the GitHub issues (kit task blocks consumer task), not in prose.
- The tracker archive `docs/tracking/tracker.json` (suite) is frozen: a source for IDs, not a place to add dependencies.

## External dependencies of the kit

| Need | Used by | Pin |
|---|---|---|
| PostgreSQL | `migrate`, `pgtenant`, `testdb` | server version set in consumers' CI (`postgres:18.6`); driver `pgx/v5 v5.11.0` |
| Redis-protocol server | `events`, `ratelimit`, `authn` revocation | client `go-redis/v9 v9.22.0`; tests use `miniredis` |
| S3-compatible storage | `objstore` | `aws-sdk-go-v2` family |
| Node / npm | `web/` | `engines.node >=20.19` |

Full list with versions: [tech-stack](../architecture/tech-stack.md).

## Upstream

The Go packages were lifted from SELA `apps/api/internal/*` (FSD 2.6.2). Once SELA adopts the kit, fixes go to the kit, not to a SELA copy.
