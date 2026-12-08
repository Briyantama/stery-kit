# 0004. Observability as an optional kit module

## Status

Proposed. BRD D-SUI-11 records it as an open owner decision (`tbd`).

## Context

SELA baseline is `slog` JSON plus `/healthz`. OpenTelemetry and Prometheus exist in HRIS and POS but are not in the suite baseline (BRD D-SUI-11).

## Decision (as recorded)

If adopted, OpenTelemetry/Prometheus becomes an optional kit module, not a dependency of the existing packages. Today the kit has `health` (`/healthz`) and `httpx.RequestID` only; no OTel or Prometheus import (`go/go.mod`).

## Consequences

- Nothing to build until the owner decides; no task exists.
- If added, it must not force OTel dependencies into products that do not use it (separate package, no change to `httpx`/`health` signatures).

## Source

BRD D-SUI-11; `go/go.mod`.
