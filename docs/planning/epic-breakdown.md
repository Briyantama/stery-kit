# Epic breakdown

Lists what exists as tracker items for this repo. Work status lives in GitHub ([github-workflow](../engineering/github-workflow.md)); this file carries none. Do not invent items: add by the rules in github-workflow section 5.

## Hierarchy

```mermaid
flowchart TD
  SE["[S1] stage epic (Briyantama/stery-suite-saas)"] --> E["Epic [S1] stery-kit extraction + platform IAM/ENT (this repo)"]
  E --> ST["Story [S1-KIT-08] DEP: Deployment and Product Contract"]
  ST --> T["Task [S1.1] Extract stery-kit from SELA internal packages"]
```

## Items

| Level | ID | Title | Source |
|---|---|---|---|
| Epic | `[S1]` | stery-kit extraction + platform IAM/ENT | `milestones` S1 name in suite `docs/tracking/tracker.json` |
| Story | `[S1-KIT-08]` | Suite FSD module 08 DEP, Deployment and Product Contract (kit part) | FSD section 4.08; module codes in FSD section 1 (`08 DEP`) |
| Task | `[S1.1]` | Extract stery-kit from SELA internal packages | tracker task `S1.1`, `product == "KIT"`; the only KIT task |

Tracker task `S1.1` scope (archive): stery-kit repo with Go module (`httpx health objstore migrate testdb pgtenant events authn ratelimit`) and `@stery/kit` web package (API client, design tokens, UI components); `piicrypt`, `audit`, `config` not lifted. FRs it links: FR-SUI-08.3, FR-SUI-08.6, FR-SUI-08.14. Cross-stage dependencies: [dependencies](dependencies.md).

The platform half of stage S1 (IAM/ENT) lives in the platform repo, not here.

## Kit packages to consumers

Importer presence is from the products' source at the time of writing; a snapshot for planning, not a contract. Package purposes: [system-architecture](../architecture/system-architecture.md).

| Package / export | HRIS-Stery | POS-Stery | SELA | FSD 2.6.2 name |
|---|---|---|---|---|
| `go/httpx` | yes | yes | yes | `kit/httpx` |
| `go/health` | yes | yes | yes | `kit/health` |
| `go/objstore` | yes | no | yes | `kit/objstore` |
| `go/migrate` | yes | yes | yes | `kit/db` |
| `go/testdb` | yes | yes | yes | `kit/testdb` |
| `go/pgtenant` | yes | yes | no | `kit/tenantdb` |
| `go/events` | yes | yes | no | not listed |
| `go/authn` | yes | yes | no | not listed |
| `go/ratelimit` | no | yes | no | not listed |
| `@stery/kit` | yes | yes | yes | not listed |
| `@stery/kit/sveltekit/*` | yes | yes | no | not listed |
| `@stery/kit/ui` | yes | no | no | not listed |
| `@stery/kit/styles/*` | yes | yes | no | not listed |

## FSD kit packages without code here

| FSD name | State in tree | Source |
|---|---|---|
| `kit/config`, `kit/audit`, `kit/piicrypt` | not lifted | tracker `S1.1` note; FSD 2.6.2 |
| `kit/session`, `kit/outbox` | not present | FSD 2.6.2, 2.5.3 |
| `kit/port`, `kit/contract` | not present; location open (OQ-F2) | FSD 2.4.2 |

These are candidates, not planned tasks. Turn one into a task only through the new-work procedure.

## ID rules

- Epic and story IDs follow the suite stage and FSD module codes; task IDs keep the tracker id (`S1.x`).
- IDs are never reused or renumbered. A new KIT task takes the next free `S1.x` number.
- Title `[ID] Title`; branch, commit and DoD rules in [github-workflow](../engineering/github-workflow.md).
