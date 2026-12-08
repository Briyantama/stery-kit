# GitHub workflow

GitHub Issues in this repo plus user Project #1 "Stery Suite" (https://github.com/users/Briyantama/projects/1, shared by five suite repos) are the only work tracker. Docs carry no status. Suite repo `Briyantama/stery-suite-saas` holds the cross-repo stage epics S0-S5; this repo's epic is a sub-issue of the S1 stage epic. What exists here: [epic-breakdown](../planning/epic-breakdown.md).

Provenance: issues were migrated from the frozen archive `docs/tracking/tracker.json` (suite repo) by suite scripts `scripts/tracker_to_issues.py` and `scripts/split_issues_per_repo.py`. The archive is never edited.

## 1. Hierarchy and IDs

```mermaid
flowchart TD
  S["Suite stage epic S1 (stery-suite-saas)"] --> E["Epic [S1] stery-kit extraction + platform IAM/ENT"]
  E --> ST["Story [S1-KIT-08] (suite FSD module 08 DEP)"]
  ST --> T["Task [S1.x] (tracker id kept)"]
```

| Level | ID form | Issue type | Labels |
|---|---|---|---|
| Epic | `[S1]` (stage id; name from tracker `milestones`) | `Feature` | `type:epic`, `stage:S1`, `product:KIT` |
| Story | `[S1-KIT-08]` = stage + `KIT` + suite FSD module code (08 = DEP, Deployment and Product Contract) | `Feature` | `type:story`, `stage:S1`, `product:KIT` |
| Task | `[S1.x]`, the tracker task id | `Task` | `type:task`, `stage:S1`, `product:KIT` |
| Bug | free title | `Bug` | `product:KIT`, link to the affected story |

Status labels: `status:in-progress`, `status:pending-verification`. IDs are never reused or renumbered. Dependencies use native "blocked by" links, not prose. Titles are `[ID] Title`, task titles verb-first.

## 2. Project `Status`

| Value | Meaning |
|---|---|
| Todo | not started |
| In Progress | branch or draft PR exists; label `status:in-progress` |
| Pending Verification | implemented, check still open; issue stays open; label `status:pending-verification` |
| Done | issue closed (task via PR `Closes #N`; story/epic when children are Done and own DoD holds) |

A task is Completed only with its GREEN commit hash, or `n/a (reason)` (docs-only, config).

## 3. Branches, commits, PRs

- Branch `<type>/<issue>-<slug>`, e.g. `feat/12-ratelimit-prefix`. Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`.
- [Conventional Commits](https://www.conventionalcommits.org/): `feat(go/httpx): cap PageParams perPage`. Breaking change: `!` and `BREAKING CHANGE:` footer, plus the checks in [api-standards](api-standards.md).
- One task = one PR, body `Closes #N`; template [`.github/pull_request_template.md`](../../.github/pull_request_template.md).
- No CI workflow exists in this repo today (`.github/workflows` absent). Checks are run locally and pasted into the PR; a kit CI workflow is `Proposed` ([testing-strategy](testing-strategy.md)).

## 4. Definition of Done

### Epic
- [ ] All child stories Done
- [ ] Every consumer builds against the kit state the epic ships (HRIS-Stery, POS-Stery, SELA siblings)
- [ ] Docs affected (architecture, ADR, standards) updated
- [ ] Follow-ups filed as issues, not left as comments in code

### Story
- [ ] All child tasks Done
- [ ] Story acceptance criteria verified by the proof each names
- [ ] Public surface change reflected in [api-standards](api-standards.md) and [system-architecture](../architecture/system-architecture.md)
- [ ] Follow-up work filed as new issues

### Task
- [ ] Reviewed PR merged to `master`, `Closes #N`
- [ ] Go: `cd go && go build ./... && go vet ./... && go test ./...` green; web: `cd web && npm run check && npm run test:unit` green (whichever half changed)
- [ ] Tests added or updated for new or changed behavior ([testing-strategy](testing-strategy.md))
- [ ] All three consumers still build against this change (HRIS-Stery, POS-Stery, SELA siblings)
- [ ] Compat rules honored; breaking change flagged and consumers' fix PRs linked ([api-standards](api-standards.md))
- [ ] No secrets in code, logs or fixtures; no new dependency without justification ([security-standards](security-standards.md))
- [ ] Deliberate ceilings marked `ponytail:` with an upgrade path
- [ ] GREEN commit hash or `n/a (reason)` recorded on the issue

## 5. Adding new work

1. Search issues in all states for the topic and the prefix (`is:issue "[S1" in:title`).
2. Take the next free ID under the parent; never reuse a closed one.
3. Create with title `[ID] Title`, labels, issue type, parent, blocked-by links; add to Project #1.
4. Body sections, in order: Summary, Scope, Expected outcome, Requirements, Acceptance criteria, Definition of Done, Dependencies.
5. A new Go package or npm export is a story or task here, never a drive-by in another PR.
