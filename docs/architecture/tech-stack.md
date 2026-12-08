# Tech stack

Every version is copied from a manifest; nothing here is chosen by this doc.

## Go (`go/go.mod`)

| Item | Pin |
|---|---|
| Module | `github.com/Briyantama/stery-kit/go` |
| Go | `1.27.3` (same in HRIS, POS, SELA `apps/api/go.mod`) |
| JWT | `github.com/golang-jwt/jwt/v5 v5.3.1` (`authn`) |
| Postgres driver | `github.com/jackc/pgx/v5 v5.11.0` (`pgtenant`) |
| Migrations | `github.com/pressly/goose/v3 v3.26.0` (`migrate`) |
| Redis | `github.com/redis/go-redis/v9 v9.22.0` (`events`, `ratelimit`, `authn` revocation) |
| Redis test double | `github.com/alicebob/miniredis/v2 v2.39.0` (tests) |
| S3 | `aws-sdk-go-v2 v1.47.0`, `service/s3 v1.113.2`, `credentials v1.20.5`, `smithy-go v1.28.1` (`objstore`) |

Postgres 18.6 is pinned in the consumers' CI, not here (`HRIS-Stery/.github/workflows/ci.yml`); `testdb` needs `TEST_DATABASE_URL`.

## Web (`web/package.json`, `@stery/kit` 0.1.0, `private: true`)

| Item | Pin |
|---|---|
| Node | `engines.node >=20.19` (consumer CI uses 22) |
| Delivery | TypeScript and Svelte as source, no build step (`files: ["src"]`) |
| Peer deps | `svelte ^5.56.1`, `@sveltejs/kit ^2.63.0` |
| Types / build | `typescript ^6.0.3`, `vite ^8.0.16`, `@sveltejs/vite-plugin-svelte ^7.1.2` |
| Tests | `vitest ^4.1.11`, `@testing-library/svelte ^5.4.2`, `@testing-library/jest-dom ^6.9.1`, `jsdom ^27.0.0` |
| Check | `svelte-check ^4.6.0` |
| Styling | `tailwindcss ^4.3.5`, `@tailwindcss/vite ^4.3.5`, `tailwind-variants ^4.0.1`, `tailwind-merge ^3.7.0` |
| Headless UI | `bits-ui ^2.20.6`, `@internationalized/date ^3.8.1` |
| Install quirk | `web/.npmrc` sets `legacy-peer-deps=true`: npm 10 fails to resolve the vitest peer set; the lockfile pins it |

## Commands (from root README, verified present)

| Where | Command |
|---|---|
| `go/` | `go build ./... && go vet ./... && go test ./...` |
| `web/` | `npm run check && npm run test:unit` |

## Rule

No API deprecated for these pins (Go 1.27, Svelte 5 runes, Tailwind v4, SvelteKit 2). Consult `Knowledge/Stack Features` in the vault before using a post-pin feature; propose the upgrade first.
