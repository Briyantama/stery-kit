# Implementation roadmap

Stage order from suite BRD D-SUI-12 and FSD section 3. No dates, no status: stage epics and progress live in GitHub ([github-workflow](../engineering/github-workflow.md)).

## Stages and the kit

```mermaid
flowchart LR
  S0["S0 Documents + SELA closed-beta closure"] --> S1["S1 stery-kit extraction + platform IAM/ENT"]
  S1 --> S2["S2 POS alignment"] --> S3["S3 HRIS alignment"] --> S4["S4 Suite-mode adapters + billing + console"] --> S5["S5 Cross-product integrations + new-product onboarding"]
```

| Stage | Kit role | Kit entry | Kit exit |
|---|---|---|---|
| S0 | none | n/a | n/a |
| S1 | Kit is created; SELA adopts it with no behavior change | SELA `internal/` packages exist (FSD 2.6.2) | `kit` used by SELA with no behavior change (FSD stage table, verbatim) |
| S2 | POS consumes the kit; ports first introduced with a local adapter (FR-SUI-08.3) | S1 exit | POS builds against the kit (`Proposed`) |
| S3 | HRIS consumes the kit | S2 exit | HRIS builds against the kit (`Proposed`) |
| S4 | `kit/port` suite adapters and contract tests in all three (FSD, effort L) | S2, S3 exits | all three pass the same contract suite (FR-SUI-08.3) |
| S5 | New products adopt the kit and the Product Contract | S4 exit | a new product joins using the kit (`Proposed`) |

One alignment runs at a time; each ends at that product's stabilisation gate (D-SUI-12). Stage names come from tracker `milestones`.

## Reality check against the tree

| Fact | Source |
|---|---|
| All three products already import the kit through `replace` and `file:` | consumers' `go.mod`/`package.json`; [api-standards](../engineering/api-standards.md) |
| Tree has packages the FSD does not list (`events`, `authn`, `ratelimit`, whole `web/`) | [epic-breakdown](epic-breakdown.md) |
| Tree lacks packages the FSD lists (`config`, `audit`, `piicrypt`, `session`, `outbox`) | same |
| No tags, no CI in this repo | [ADR 0002](../architecture/adr/0002-separate-module-and-tag-scheme.md), [testing-strategy](../engineering/testing-strategy.md) |

## Kit-level ordering rules (Proposed)

1. A package is added only when a consumer in the current stage needs it.
2. A breaking change lands only with consumer PRs ready ([api-standards](../engineering/api-standards.md)).
3. FSD packages not in the tree (`outbox`, `session`, `port`) are scheduled by the stage epic that needs them.
4. Kit CI and tags are enablers; sequence them before a stage consumes new kit surface.

## Exit criteria (every stage)

- [ ] Kit gate green: `go build/vet/test`, `npm run check`, `npm run test:unit`
- [ ] HRIS-Stery, POS-Stery, SELA siblings build against the kit state
- [ ] [system-architecture](../architecture/system-architecture.md) and [api-standards](../engineering/api-standards.md) match the tree
