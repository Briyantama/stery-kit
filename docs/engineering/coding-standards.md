# Coding standards

Applies to `go/` and `web/`. Existing code wins over this doc on style; this doc records what the code already does. Pinned versions: [tech-stack](../architecture/tech-stack.md). Rule that outranks the rest: [api-standards](api-standards.md).

## 1. Both halves

| Rule | Detail |
|---|---|
| Product-agnostic | No product claim names, schema names, routes or product components (root [README](../../README.md)). A need from one product is generalized or stays in that product. |
| Smallest surface | Export only what a consumer needs; unexported by default. |
| No one-implementation interface | An interface needs a real boundary (I/O, external system, test seam) or a second implementation: `objstore.Store` (S3 + memory), `authn.Verifier` (boundary). |
| Ceilings are marked | `ponytail: <ceiling>, <upgrade path>` comment; file an issue when the upgrade is real. |
| Fail visible | Never swallow an error silently; a deliberate fail-open is documented and logged (`ratelimit.Middleware`). |
| Comments say why | Public identifiers carry a doc comment (Go) or JSDoc (TS), stating contract and failure behavior. |

## 2. Go (`go/`, Go 1.27.3)

- Gate: `go build ./... && go vet ./... && go test ./...` from `go/`. Formatter and linter beyond `go vet`: none configured; `gofmt` clean is `Proposed`.
- One package = one purpose, package doc comment at the top of the main file (`// Package pgtenant ...`).
- `context.Context` first, `error` last; wrap with `fmt.Errorf("...: %w", err)`; sentinel errors only when callers branch.
- HTTP middleware: `func(http.Handler) http.Handler`; handlers write through `httpx.WriteSuccess`/`WriteError`.
- Options: functional options (`VerifierOption`); no config structs the caller cannot construct.
- Package-level state: constants and `var` test hooks only (`events` `blockTime` is a variable so tests can shorten it).
- Recover then re-panic after cleanup (`pgtenant.WithTenantTx` rolls back, then `panic(p)`); never recover and hide.
- Intra-kit imports are rare and listed in [system-architecture](../architecture/system-architecture.md); a new edge needs a reason.
- Import grouping: stdlib, third party, then `github.com/Briyantama/stery-kit/go/...` (as in `ratelimit.go`).

## 3. Web (`web/`, TypeScript ^6.0.3, Svelte ^5.56.1)

- Gate: `npm run check` (`svelte-check --tsconfig ./tsconfig.json`) and `npm run test:unit` (`vitest run`) from `web/`.
- Source is shipped as-is: no build step, no compiled output committed; keep imports relative and `exports` entries in `package.json` current.
- Svelte 5 runes API; components in `src/ui/<name>/` with `index.ts`, `<Name>.svelte`, `<name>.test.ts`, and `variants.ts` where variants exist (`tailwind-variants`, `tailwind-merge`).
- Headless behavior from `bits-ui`; do not hand-roll focus traps, dialogs or menus.
- Styling only through tokens in `src/styles/tokens.css`; no hard-coded colors or durations (the 2026-11-11 audit fixed hard-coded `duration-*`: [design-audit-2026-11-11.md](../design-audit-2026-11-11.md)). Motion uses transform/opacity and honors reduced motion.
- Accessibility is a requirement: keyboard path, focus ring, labels, contrast (audit baseline in the two design-audit docs).
- Tabs for indentation (matches `package.json`/`api.ts`); no formatter or ESLint is configured: `Proposed` to add one only by issue.
- `src/ui` must not import `src/sveltekit`; `src/sveltekit` must not import `src/ui`.

## 4. Review checklist

- [ ] Gate green for the changed half
- [ ] No product-specific name or default
- [ ] New exported symbol documented and listed in [system-architecture](../architecture/system-architecture.md)
- [ ] [api-standards](api-standards.md) class stated
- [ ] No new dependency without a reason in the PR ([security-standards](security-standards.md))
- [ ] No leftover `console.log`, debug prints, or `TODO` without an issue
