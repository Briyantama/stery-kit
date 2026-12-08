---
name: Task
about: One PR-sized unit of kit work
title: "[S1.x] "
labels: ["type:task", "product:KIT"]
type: Task
---

<!-- Title `[ID] Title`, verb-first; ID = next free number, never reused. Add label `stage:<id>`. Set parent story; add to Project #1. Branch `<type>/<issue>-<slug>`; one task = one PR with `Closes #N`. -->

## Summary

## Scope

<!-- Package or export touched (go/<pkg>, @stery/kit/...). -->

## Expected outcome

## Requirements

<!-- Suite FRs or decisions this serves. -->

## Acceptance criteria

<!-- Each names its proof: test, command, consumer build. -->

## Definition of Done

- [ ] Reviewed PR merged to `master`, `Closes #N`
- [ ] Go `cd go && go build ./... && go vet ./... && go test ./...` and/or web `cd web && npm run check && npm run test:unit` green
- [ ] Tests added or updated
- [ ] All three consumers still build against this change (HRIS-Stery, POS-Stery, SELA siblings)
- [ ] API class stated; compat rules followed (`docs/engineering/api-standards.md`)
- [ ] No secrets in code, logs or fixtures; new dependencies justified
- [ ] Deliberate ceilings marked `ponytail:`
- [ ] GREEN commit hash or `n/a (reason)` recorded on the issue

## Dependencies

<!-- Native "blocked by" links; list here for reference. -->
