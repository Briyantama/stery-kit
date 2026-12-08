# Testing strategy

What the kit can run today and what each test layer owns. No coverage numbers are set: the repo defines none, and none are invented here.

## 1. Principles

- Test where the behavior lives; public behavior over internals.
- Real local resources over mocks at I/O: Redis via `miniredis` (`github.com/alicebob/miniredis/v2`), Postgres via `testdb`, S3 via the shared contract test.
- Never call a real external service; a test that needs Postgres skips without `TEST_DATABASE_URL` (`testdb`).
- Every task ships its tests ([github-workflow](github-workflow.md) DoD). Changes to a consumer-visible contract need a test that fails if it breaks.

## 2. Layers

| Layer | Tooling | Scope in the tree | Command |
|---|---|---|---|
| Go unit | `go test` | `httpx`, `health`, `ratelimit`, `authn`, `events`, `migrate`, `pgtenant`, `testdb` (`*_test.go` beside source, 16 files) | `cd go && go test ./...` |
| Go contract | shared test | `objstore/contract_test.go` runs against the memory and S3 stores (`memory_test.go`, `s3_test.go`, `s3_public_test.go`) | same |
| Go + Postgres | `testdb` | `pgtenant`, `migrate`, `testdb` need a database: set `TEST_DATABASE_URL`, else skipped | `TEST_DATABASE_URL=... go test ./...` |
| Web node | `vitest` project `node` | `src/*.test.ts`, `src/sveltekit/**/*.test.ts` (api, proxy, session) | `cd web && npm run test:unit` |
| Web UI | `vitest` project `ui`, jsdom, `@testing-library/svelte` | `src/ui/**/*.test.ts`, setup `vitest.setup.ts` | same |
| Types | `svelte-check` | whole `web/` | `cd web && npm run check` |
| Static | `go vet` | whole `go/` | `cd go && go vet ./...` |

## 3. Conventions

| Rule | Source |
|---|---|
| Go test names state behavior: `TestTrustedProxies_anUntrustedPeerCannotSpoofItsAddress` | `go/httpx/proxy_test.go` |
| Security-relevant behavior gets a negative test (spoofed header, expired/refresh/revoked token, oversize body) | `httpx`, `authn`, `ratelimit` tests |
| One contract suite per interface with two implementations | `objstore/contract_test.go` |
| UI test per component folder: `<name>.test.ts` | `web/src/ui/*/` |
| Test helpers that ship (`testdb`) follow [api-standards](api-standards.md) like any export | root README |

## 4. Consumer verification (gap)

A kit change can pass its own tests and still break a product. The DoD requires all three consumers to build against the change. Today that is manual: check out the sibling products and run their build (`go build ./...` in `<product>/apps/api`, the web `npm run check`). HRIS and POS CI check out the kit unpinned so they detect breakage after merge; SELA pins a commit in `.github/actions/setup-sela/action.yml`.

## 5. CI (Proposed)

The kit has no `.github/workflows`. Proposed workflow, not created here:

| Job | Steps | Notes |
|---|---|---|
| `go` | `go build ./...`, `go vet ./...`, `go test ./...` in `go/` with a Postgres service and `TEST_DATABASE_URL` | consumers use `postgres:18.6` (see [tech-stack](../architecture/tech-stack.md)) |
| `web` | `npm ci`, `npm run check`, `npm run test:unit` in `web/` | Node 22 as in HRIS CI; `legacy-peer-deps` is in `web/.npmrc` |
| `consumers` | build HRIS, POS, SELA against the PR | ties to risk RSK-01 in [risk-register](../planning/risk-register.md) |

Suite target for `kit` (FSD FR-SUI-08.14): `scripts/check.sh` with gofmt, golangci-lint, `go test -cover`, `-race` in CI, 80% coverage floor, svelte-check, vitest coverage. Not implemented in this repo; adopting any part is a task under [epic-breakdown](../planning/epic-breakdown.md), and the numbers come from the FSD, not from this doc.

## 6. Definition of tested

- [ ] Gate commands green for the changed half
- [ ] New or changed behavior has a test that fails without the change
- [ ] Negative path covered for any trust-boundary code
- [ ] Postgres-dependent tests were run with `TEST_DATABASE_URL`, not just skipped
