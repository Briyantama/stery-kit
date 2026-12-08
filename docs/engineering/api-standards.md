# API standards (public package API)

The "API" of this repo is what consumers import. Breaking it breaks three products, so this is the strictest doc here. Surface listing: [system-architecture](../architecture/system-architecture.md).

## 1. What is public

| Half | Public | Not public |
|---|---|---|
| Go `go/` | Every exported identifier in a non-`_test` file of every package; package paths `github.com/Briyantama/stery-kit/go/<pkg>` | unexported identifiers; `*_test.go` helpers (`testdb` is itself test support, its exports are public) |
| Web `web/` | Entries in `package.json` `exports`: `.`, `./sveltekit/*`, `./ui`, `./styles/*`; CSS custom property names in `src/styles/tokens.css`; Svelte component props | `showcase/`, `src/ui/**/*.test.ts`, deep imports not covered by `exports` |

The envelope `{success,data,error}` is a wire contract between `httpx` (writer) and `@stery/kit` `unwrap` (reader): change both sides together.

## 2. Compatibility rules (Proposed; the repo has no tags or changelog yet)

| Change | Class | Rule |
|---|---|---|
| New exported symbol, new package, new optional field or functional option (like `WithIssuer`) | minor | allowed; update docs |
| Bug fix; tighter validation that only rejects previously invalid input | patch | allowed; note behavior change in PR |
| Remove or rename an exported symbol or package; change a signature (`WithTenantTx(ctx, pool, tenantID, storeID, fn)`); change a context key, header name, `set_config` key (`app.tenant_id`, `app.store_id`), CSS variable, or query/env name | major | deprecate in one change, remove in a later one; each consumer gets a PR before the kit merge |
| Change default behavior (fail-open vs fail-closed, timeout, size cap) | major unless it only reduces risk | call out in PR; consumers re-tested |

Deprecate with a `// Deprecated:` Go comment or `@deprecated` JSDoc naming the replacement. Never reuse a removed name with new semantics.

## 3. Go API shape

- Accept interfaces at real boundaries only (`authn.Verifier`, `objstore.Store`); return concrete types.
- Middleware is `func(http.Handler) http.Handler`; options are functional (`VerifierOption`).
- `context.Context` first; no package-level mutable state except test hooks (`events` `blockTime`).
- Caller owns config and schema: `migrate` takes `fs.FS`, `testdb.NewMigrated` takes `fsys`, `pgtenant` takes a pool. Never embed product migrations.
- Errors wrap with `%w`; export sentinels only when callers branch on them (`objstore.ErrTooLarge`).

## 4. Web API shape

- Source delivery, no build: consumers compile it, so their TS/Svelte must satisfy the peer ranges in `package.json` (`svelte ^5.56.1`, `@sveltejs/kit ^2.63.0`).
- Factories take explicit options (`createApiProxy`, `createSessionHandlers`); no global config.
- Error texts localizable via `ErrorMessages` (`unwrap`); defaults English.
- Components: typed props, variants via `tailwind-variants` in `variants.ts`; renaming a variant is major.

## 5. How consumers pin

| Consumer | Go | npm | CI |
|---|---|---|---|
| HRIS-Stery, POS-Stery, SELA | `require github.com/Briyantama/stery-kit/go v0.0.0` + `replace ... => ../../../stery-kit/go` | `"@stery/kit": "file:../../../stery-kit/web"` | kit checked out as sibling; HRIS/POS unpinned, SELA pinned to a commit in `.github/actions/setup-sela/action.yml` |

`file:` links skip the link target's own deps, so HRIS CI runs `npm ci` in `../stery-kit/web` (`HRIS-Stery/.github/workflows/ci.yml`). Tag scheme is undecided: [ADR 0002](../architecture/adr/0002-separate-module-and-tag-scheme.md).

## 6. Change checklist

- [ ] Class (patch/minor/major) stated in the PR
- [ ] Search of the three products for the symbol (`stery-kit/go/<pkg>`, `@stery/kit`) attached for any major change
- [ ] Each consumer builds with the change
- [ ] [system-architecture](../architecture/system-architecture.md) updated if the surface changed
