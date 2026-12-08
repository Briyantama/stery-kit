# Risk register

No status here; tracking lives in GitHub issues. Ratings (L = likelihood, I = impact) are `Proposed` assessments. IDs `RSK-nn` are local to this repo and never reused. Suite-level risks are `RISK-SUI-nn` in the BRD.

| ID | Risk | L | I | Mitigation | Source |
|---|---|---|---|---|---|
| RSK-01 | HRIS and POS CI check out the kit unpinned: a breaking `master` commit fails both at once | M | H | Consumer-build check before merge ([github-workflow](../engineering/github-workflow.md) DoD); kit CI and pinning (`Proposed`) | consumers' `ci.yml` |
| RSK-02 | SELA pins an old kit commit and drifts from the tree | M | M | Bump the pin with each kit change SELA needs | `SELA/.github/actions/setup-sela/action.yml` |
| RSK-03 | A major change to a shared contract (`set_config` keys, envelope, claim names) breaks RLS or auth in HRIS and POS | L | H | [api-standards](../engineering/api-standards.md) compat rules; deprecate before remove | BRD D-SUI-08; `go/pgtenant/pgtenant.go` |
| RSK-04 | Kit has no CI and no tags: regressions are found by consumers | H | M | `Proposed` kit CI ([testing-strategy](../engineering/testing-strategy.md)); tag scheme ([ADR 0002](../architecture/adr/0002-separate-module-and-tag-scheme.md)) | no `.github/workflows`; `git tag` empty |
| RSK-05 | Postgres-dependent tests skip without `TEST_DATABASE_URL`, hiding failures | M | M | Run with the variable set before merge | `go/testdb/testdb.go` |
| RSK-06 | Plan and tree diverge: FSD lists `config`, `audit`, `piicrypt`, `session`, `outbox` (not in tree); tree has `events`, `authn`, `ratelimit` (not in FSD) | H | M | Reconcile through stage epics: update FSD or file kit tasks | FSD 2.6.2; tracker `S1.1` |
| RSK-07 | FSD tag scheme `kit/vX.Y.Z` does not match this repo (`go/` subdirectory of its own repo) | M | M | Owner decision on OQ-F3 | FSD OQ-F3; [ADR 0002](../architecture/adr/0002-separate-module-and-tag-scheme.md) |
| RSK-08 | Web ships as source with peer ranges: a consumer on an older Svelte or SvelteKit fails to compile | L | M | Peer ranges in `web/package.json`; consumers stay within range | `web/package.json` |
| RSK-09 | npm 10 peer resolution fails; `legacy-peer-deps=true` plus lockfile can mask real conflicts | M | L | Keep the lockfile committed; revisit when npm resolves it | `web/.npmrc` |
| RSK-10 | Design-audit findings not re-checked against current code | M | L | Re-run the audit as a task when the UI is touched | [design-audit-2026-11-11-rerun.md](../design-audit-2026-11-11-rerun.md) |
| RSK-11 | `ratelimit` fails open on Redis errors: no throttling during a cache outage | L | M | By design for availability; products add their own guard where needed | `go/ratelimit/ratelimit.go` |
| RSK-12 | Product-specific code leaks into the kit (names, schemas, routes) | M | M | Review checklist in [coding-standards](../engineering/coding-standards.md) | root README |

## Open questions from the suite

| Ref | Question | Where |
|---|---|---|
| OQ-F2 | Location of `kit/port` | suite FSD |
| OQ-F3 | Separate module and tag scheme | suite FSD; [ADR 0002](../architecture/adr/0002-separate-module-and-tag-scheme.md) |
| D-SUI-11 | OpenTelemetry/Prometheus as an optional kit module | BRD; [ADR 0004](../architecture/adr/0004-observability-optional-kit-module.md) |
