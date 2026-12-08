# System architecture

Two independently versioned halves in one repo; no code shared between them. Consumers use sibling-directory wiring ([api-standards](../engineering/api-standards.md)).

## Go packages (`go/`, module `github.com/Briyantama/stery-kit/go`)

Consumer column = importing source files found under each product (`rg` of `stery-kit/go/<pkg>"`), a snapshot, not a contract.

| Package | Purpose | HRIS | POS | SELA |
|---|---|---|---|---|
| `httpx` | `{success,data,error}` envelope (`WriteSuccess`, `WriteError`), `DecodeJSON`, `PageParams`, `TrustedProxies`, `RequestID`, `RequestIDFrom` | yes | yes | yes |
| `health` | `/healthz` `Handler` | yes | yes | yes |
| `objstore` | `Store` interface, S3 and in-memory implementations, `PresignedRequest`, `ObjectInfo` | yes | no | yes |
| `migrate` | goose `Up`/`Down` over caller `fs.FS`, `Fingerprint`, `CheckUniqueVersions` | yes | yes | yes |
| `testdb` | Per-test Postgres DBs cloned from a migrated template; skips without `TEST_DATABASE_URL` | yes | yes | yes |
| `pgtenant` | `WithTenantTx`: tx with `app.tenant_id` and `app.store_id` via `set_config(..., true)` | yes | yes | no |
| `events` | `Envelope`, `Publisher`, `RunConsumer` groups over Redis streams, idle reclaim | yes | yes | no |
| `authn` | RS256 `Verifier`, `Authenticate`/`WithRole` middleware, `Claims`, optional Redis revocation | yes | yes | no |
| `ratelimit` | Fixed-window Redis `Middleware`, `ClientIP` | no | yes | no |

Not in the kit (FSD 2.6.2 lists them as lift targets; tracker task S1.1 notes `piicrypt`, `audit`, `config` were not lifted): `config`, `audit`, `piicrypt`, `outbox`, `session`, `port`, `contract`.

## Web modules (`web/`, npm `@stery/kit`, exports from `web/package.json`)

| Export | Source | Purpose | HRIS | POS | SELA |
|---|---|---|---|---|---|
| `@stery/kit` | `src/index.ts` -> `src/api.ts` | `unwrap`, `unwrapEnvelope`, `ApiError`, `createClient` | yes | yes | yes |
| `@stery/kit/sveltekit/*` | `src/sveltekit/{proxy,session}.ts` | `createApiProxy` (`/api/[...path]` BFF), `createSessionHandlers`, `createSessionStore`, `parseSession` | yes | yes | no |
| `@stery/kit/ui` | `src/ui/index.ts` | Svelte 5 components (bits-ui + tailwind-variants), one folder per component | yes | no | no |
| `@stery/kit/styles/*` | `src/styles/{tokens,theme,base}.css` | Design tokens, Tailwind v4 theme | yes | yes | no |

`web/showcase/Showcase.svelte` is a gallery, not exported. Token and component reference: [../../web/docs/design-system.md](../../web/docs/design-system.md).

## Dependency graph

```mermaid
flowchart LR
  subgraph kit[stery-kit]
    direction TB
    subgraph go[go/ module]
      httpx; health; objstore; migrate; testdb; pgtenant; events; authn; ratelimit
    end
    subgraph web[web/ @stery/kit]
      api; sveltekit; ui; styles
    end
  end
  testdb --> migrate
  authn --> httpx
  health --> httpx
  ratelimit --> httpx
  authn --> Redis[(Redis)]
  events --> Redis
  ratelimit --> Redis
  objstore --> S3[(S3-compatible)]
  pgtenant --> PG[(Postgres)]
  migrate --> PG
  testdb --> PG
  SELA --> httpx & health & objstore & migrate & testdb & api
  HRIS[HRIS-Stery] --> go
  HRIS --> web
  POS[POS-Stery] --> httpx & health & migrate & testdb & pgtenant & events & authn & ratelimit & api & sveltekit & styles
```

Rules: the only intra-kit imports are `authn`, `health`, `ratelimit` -> `httpx` and `testdb` -> `migrate` (verify: `grep -rn stery-kit/go go/ --include=*.go` excluding tests); no import of a product module; web `ui` does not import `sveltekit` (none today). New intra-kit edges need a reason in the PR.

## Boundary rule

No product claim names, schema names, routes or product components (root [README](../../README.md)). Migrations, config structs and RLS policies belong to the caller.
