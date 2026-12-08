# Security standards

The kit sits on every product's trust boundary: tokens, cookies, proxy headers, tenant isolation, uploads. Rules below are what the code already enforces; a regression is a security bug. Verify claims in the named source before relying on them.

## 1. Controls by package

| Package | Control | Source |
|---|---|---|
| `authn` | RS256 only, `exp` required, optional `WithIssuer`/`WithAudience`; refresh tokens (`typ=refresh`) never authenticate; a token needs user and tenant; with a revocation func every token needs `jti` and a failed lookup rejects (fail closed) | `go/authn/rsa.go` |
| `pgtenant` | Rejects empty `tenantID`; sets `app.tenant_id` and `app.store_id` with `set_config(..., true)` (transaction-local) so RLS policies see them; rollback on error and panic | `go/pgtenant/pgtenant.go` |
| `httpx` | `TrustedProxies` rewrites `RemoteAddr` only for peers in the trusted list; a client cannot spoof the chain; `DecodeJSON` caps body with `http.MaxBytesReader`; `PageParams` caps page and per_page | `go/httpx/*.go` |
| `ratelimit` | Atomic counter+expiry in one Lua script; **fails open** on Redis error (logged) by design | `go/ratelimit/ratelimit.go` |
| `objstore` | Private bucket; access through short-lived presigned URLs; `PresignPut` binds exact size and type; `Get`/`Open` refuse over `maxBytes` with `ErrTooLarge` | `go/objstore/store.go` |
| `events` | At-least-once; ack only after handler success; handlers must be idempotent; stream length bounded | `go/events/events.go` |
| `web` session | Cookie `httpOnly`, `sameSite: 'lax'`, `secure` from caller option, default maxAge 30 days; JWT stays server-side | `web/src/sveltekit/session.ts` |
| `web` proxy | Strips hop/forwarding headers on request, strips `set-cookie` and encoding headers on response; 15 s upstream timeout; bearer injected server-side | `web/src/sveltekit/proxy.ts` |

## 2. Rules for changes

- Never weaken a control in the table without an ADR and consumer sign-off; tightening is a patch/minor ([api-standards](api-standards.md)).
- Default to deny: new verifiers, parsers and proxies reject unknown input.
- Any new fail-open path must be documented in its doc comment, logged, and listed in the table above.
- Secrets never appear in code, logs, fixtures, errors or test names. Keys and credentials are passed in by the caller (`NewRSAVerifier(pub, ...)`, S3 credentials).
- Error text sent to clients must be safe (`PageParams` documents this); internal detail goes to logs.
- No new dependency without a reason in the PR: smaller supply chain is cheaper than reviewing it. Go deps are pinned by `go.sum`; web by `web/package-lock.json`.
- Rate limit and CSRF/CORS policy belong to the product; the kit supplies the building block (`ratelimit.Middleware`) and the same-origin BFF proxy.

## 3. Test requirements

Each control has a negative test (spoof, refresh token, revoked jti, oversize body, malformed header). Adding a control adds one ([testing-strategy](testing-strategy.md)).

## 4. Supply chain and scanning

No scanner is configured in this repo. `Proposed`: run `govulncheck` and `npm audit` in the kit CI ([testing-strategy](testing-strategy.md) section 5).

## 5. Reporting

A suspected vulnerability is filed as a private security advisory on `Briyantama/stery-kit`, not a public issue (`Proposed`; no `SECURITY.md` exists).

## 6. Checklist

- [ ] No control in section 1 weakened
- [ ] Negative test for new trust-boundary code
- [ ] Fail-open paths documented and logged
- [ ] No secret material in diff
- [ ] Consumer impact of tightening checked ([api-standards](api-standards.md) section 6)
