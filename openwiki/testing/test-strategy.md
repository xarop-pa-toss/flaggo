---
type: testing-strategy
title: Testing Strategy
description: Unit and handler tests for Flaggo, the in-memory store in tests, and STORE=memory usage.
tags: [testing, unit-tests, handlers, eval]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T16:38:12.143Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-1272ca1baf6d0cd9ea048363
    resource: repo://internal/eval/eval_test.go
  - id: openwiki-source-932b905de7c3220be428f5c6
    resource: repo://internal/http/flags_test.go
  - id: openwiki-source-34807c38e67e1c45c91262c2
    resource: repo://internal/web/server_test.go
generated: { by: "openwiki/0.9.0", at: "2026-12-04T16:38:12.143Z" }
---

# Testing Strategy

## Responsibility

Tests live next to code (`*_test.go`) and run with `STORE=memory` so no
Postgres is needed. CI runs `go vet ./...` followed by `go test -v ./...`.

## Test Files

- `internal/eval/eval_test.go` — pure function tests for flag evaluation logic including kill switches, disabled states, rollout percentages (0%, 100%, and intermediate distribution), and determinism of `Evaluate`.
- `internal/http/flags_test.go` — HTTP handler tests for flag CRUD operations, rollout updates, and error handling using a fake store implementation.
- `internal/web/server_test.go` — end-to-end integration tests using in-process test servers (`httptest.Server`) with `store.NewMemory()`, verifying dashboard shell serving, static asset delivery, and API proxying through the gateway.

## Approach

- Handler and evaluation tests use in-memory stores and mock logger / stubs so they run without requiring an external PostgreSQL instance.
- CI sets `STORE=memory` during unit test execution.
- HTTP-level assertions utilize `httptest.NewRecorder` and `httptest.NewServer`.
- All tests must pass cleanly under `go test ./...` and `go vet ./...`.

## Gaps

- No integration tests against real Postgres instances in regular CI.
- No end-to-end test of the external polling client binary/package against a live control plane.
- No load or soak tests.

## Related

- [Control Plane API](../api/control-plane-api.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
- [Storage Layer](../storage/storage-layer.md)
- [CI Pipeline](../build/ci-pipeline.md)
