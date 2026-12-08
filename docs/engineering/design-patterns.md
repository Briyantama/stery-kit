# Design patterns

Patterns the kit already uses, where, and when to add another. Repo conventions win; balance rule: no interface with one implementation unless it is a real boundary, no factory for one product, duplicate twice and abstract on the third.

## 1. In use

| Pattern | Where | Why it earns its place |
|---|---|---|
| Middleware chain (decorator over `http.Handler`) | `httpx.RequestID`, `httpx.TrustedProxies`, `authn.Authenticate`/`WithRole`, `ratelimit.Middleware` | Stdlib idiom; products compose order themselves |
| Functional options | `authn.VerifierOption` (`WithIssuer`, `WithAudience`) | Add checks without a signature break ([api-standards](api-standards.md)) |
| Strategy / port at a boundary | `authn.Verifier` (token check), `objstore.Store` (S3 and in-memory), revocation func in `NewRSAVerifier` | Real boundaries: crypto/IO, external system; memory store is the test seam |
| Contract test for an interface | `objstore/contract_test.go` against memory and S3 | Keeps both implementations equivalent |
| Unit-of-work helper | `pgtenant.WithTenantTx(ctx, pool, tenantID, storeID, fn)` | Tenant context set exactly once per transaction; cleanup on panic |
| Template database | `testdb` clones a migrated template named by `migrate.Fingerprint` | Fast isolated DB per test |
| Caller-supplied resources | `migrate` and `testdb` take `fs.FS`; `events` takes `*redis.Client` | Kit stays product-agnostic, dependency inversion without an extra interface |
| Consumer group, at-least-once | `events.RunConsumer` with idle reclaim | Handlers are idempotent; no exactly-once claim |
| Envelope | `httpx.WriteSuccess`/`WriteError`, web `unwrap` | One wire shape for three products |
| Factory for a configured handler | web `createApiProxy`, `createSessionHandlers`, `createSessionStore`, `createClient` | Closure holds options; each has many call sites |
| Compound component + headless base | `src/ui/dialog`, `dropdown-menu`, `accordion` on `bits-ui` | Accessibility from the headless layer |
| Variant map | `variants.ts` with `tailwind-variants` | One place for style variants |

## 2. Add a pattern only if

| Test | Needed |
|---|---|
| Does a second implementation or a real I/O boundary exist today? | else no interface |
| Do at least three call sites repeat the code? | else duplicate |
| Does it keep the Go package a leaf (no new intra-kit import)? | else justify in the PR |
| Does it add exported surface? | then it is an [api-standards](api-standards.md) change |

## 3. Candidates from the suite docs (not built)

| Candidate | Source | Note |
|---|---|---|
| Transactional outbox (`kit/outbox`) | FSD 2.5.3, FR-SUI-08.6 | New work; would add SQL, then add `database-standards.md` ([README](../README.md)) |
| Ports and contract tests (`kit/port`, `kit/contract`) | FSD 2.4.2, FR-SUI-08.3, OQ-F2 | Location unresolved; `[INFERENCE]` in FSD |
| `session` store with introspection cache | FSD 2.6.2 | Overlaps web `createSessionStore`; decide boundary first |

None has an issue under this repo's epic today ([epic-breakdown](../planning/epic-breakdown.md)).

## 4. Anti-patterns to reject

- Product names, schema names or routes in an exported identifier.
- Package-level mutable singletons (logger, client, config).
- A `Manager`/`Service` wrapper around a single function.
- Hiding a fail-open path ([security-standards](security-standards.md)).
