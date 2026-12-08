## Summary

<!-- One or two sentences: what and why. -->

## What changed

-

## API impact

<!-- Class per docs/engineering/api-standards.md: patch | minor | major. Major: list consumer PRs. -->

## How verified

<!-- Exact commands and results. Screenshots for UI changes. -->

## Checks

The kit has no CI workflow today (a kit CI workflow is `Proposed`, see docs/engineering/testing-strategy.md). Run locally for the half you changed and paste results above:

- [ ] Go: `cd go && go build ./... && go vet ./... && go test ./...` (set `TEST_DATABASE_URL` so Postgres tests do not skip)
- [ ] Web: `cd web && npm run check && npm run test:unit`
- [ ] All three consumers still build against this change (HRIS-Stery, POS-Stery, SELA siblings)

## Definition of Done

- [ ] Reviewed PR that references the issue
- [ ] Tests added or updated; negative test for any trust-boundary change
- [ ] API class stated; compat rules followed (`docs/engineering/api-standards.md`)
- [ ] No secrets in code, logs or fixtures; new dependencies justified in this PR
- [ ] Deliberate ceilings marked with a `ponytail:` comment
- [ ] Docs updated if the public surface changed (`docs/architecture/system-architecture.md`)
- [ ] GREEN commit hash or `n/a (reason)` to be recorded on the issue

Closes #
