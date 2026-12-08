# 0002. Separate Go module, tag scheme, local wiring

## Status

Proposed. FSD marks the module split and tag scheme `[INFERENCE]` (OQ-F3). Gate: owner decision on OQ-F3.

## Context

FSD 2.6.1 targets `stery-suite/kit/` as a Go module separate from the platform module, imported by products at tag `kit/vX.Y.Z`, with `go.work` for local development. The repo that exists is a standalone repo `Briyantama/stery-kit` with `go/` and `web/`, and consumers use relative paths, not tags.

## Decision (as built today, root README)

| Concern | Today |
|---|---|
| Go | `require github.com/Briyantama/stery-kit/go v0.0.0` plus `replace ... => ../../../stery-kit/go` in `<product>/apps/api/go.mod` |
| npm | `"@stery/kit": "file:../../../stery-kit/web"` |
| CI | Consumer CI checks the kit out as a sibling directory. SELA pins a commit in `.github/actions/setup-sela/action.yml`; HRIS and POS use the default branch unpinned |
| Version tags | None in this repo (`git tag` is empty); npm version `0.1.0`, `private: true` |

Open: adopt FSD's tag scheme, or keep sibling checkout. Subdirectory-module tags for `go/` would be `go/vX.Y.Z` here, not `kit/vX.Y.Z`; this mismatch is for the owner to resolve.

## Consequences

- Unpinned consumers (HRIS, POS CI) see every `master` commit at once: see [risk-register](../../planning/risk-register.md) RSK-01.
- Pinning only moves a risk to the pin-bump moment.

## Source

FSD 2.6.1, OQ-F3 (FSD open questions); root README "Using it from a product"; consumers' `.github/workflows/ci.yml`.
