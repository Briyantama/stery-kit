# Scalability and maintainability

A library scales by staying small, stable and cheap for consumers. Limits below are read from the code; each ceiling carries an upgrade path.

## 1. Runtime limits (as built)

| Package | Ceiling | Source | Upgrade path |
|---|---|---|---|
| `events` | Stream trimmed to about 100000 entries (`maxLen`), batch 100, block 5 s, idle reclaim after 1 min (`claimIdle`) | `go/events/events.go` | Make values options only when a product needs another; keep defaults |
| `events` | At-least-once; no dedupe in the kit; handlers idempotent | package doc | Outbox plus idempotency helper (FSD 2.5.3), new work |
| `ratelimit` | Fixed window, Redis `INCR`+`PEXPIRE` in one script; bursts at window edges | `go/ratelimit/ratelimit.go` | Sliding window if a product needs it |
| `ratelimit` | Fail-open on Redis error | same | Option for fail-closed if a consumer needs it (minor change) |
| `httpx.PageParams` | `page` capped at 100000 so `OFFSET` math is safe | `go/httpx/page.go` | Keyset pagination is a product concern |
| `objstore` | `Get` loads whole object up to `maxBytes`; `Open`/`PutStream` stream | `go/objstore/store.go` | Use streaming methods for large objects |
| `testdb` | One template DB per migration fingerprint, a clone per test | `go/testdb/testdb.go` | None needed |
| web proxy and session | 15 s upstream timeout, fixed in code | `web/src/sveltekit/proxy.ts`, `session.ts` | Option on the factory, minor change |
| web delivery | Source shipped, consumers compile all of `src/ui` they import | `web/package.json` | Tree-shaking is the bundler's job; no build step added until a consumer proves a need |

## 2. Maintainability

| Risk | Control |
|---|---|
| One kit change breaks three products | [api-standards](api-standards.md) compat rules; DoD "all three consumers build"; deprecate before remove |
| Consumer drift: SELA pins a kit commit, HRIS/POS do not | Bump the pin in the same effort as a kit release; record in the PR |
| Package sprawl | New package only with a consumer need and an issue; one purpose per package |
| Dependency growth | Go: `go.mod` pins direct deps (AWS SDK, pgx, goose, jwt, redis); web: lockfile plus `legacy-peer-deps`. Add nothing for a few lines of code |
| Design-system drift | Tokens only through `src/styles/tokens.css`; audits in [design-audit-2026-11-11.md](../design-audit-2026-11-11.md) and [rerun](../design-audit-2026-11-11-rerun.md) |
| Docs rot | Docs carry no status; surface changes update [system-architecture](../architecture/system-architecture.md) in the same PR |
| Tooling debt | No linter or formatter configured for web, `go vet` only for Go ([coding-standards](coding-standards.md)); add by issue |

## 3. Versioning and release (Proposed)

| Item | State |
|---|---|
| Go module version | `v0.0.0` in consumers (via `replace`); no tags exist |
| npm | `0.1.0`, `private: true`, consumed as `file:` |
| Release | No release process; a tag scheme is open ([ADR 0002](../architecture/adr/0002-separate-module-and-tag-scheme.md)) |

Proposed minimum when adopted: semver per half, a changelog entry per merged task, consumers bump a pin rather than track `master`.

## 4. Review triggers

- A package gains a third importer outside its first consumer: check the API for product assumptions.
- A package has exactly one consumer for a long time: question whether it belongs in the kit (consumer table in [system-architecture](../architecture/system-architecture.md): `ratelimit` has one importer today).
- A `ponytail:` ceiling is hit by a consumer: file the upgrade issue.
