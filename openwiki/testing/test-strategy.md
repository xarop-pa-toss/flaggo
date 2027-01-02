---
type: testing-strategy
title: Testing Strategy
description: Unit testing architecture, test suites, in-memory store isolation, and CI execution for Flaggo.
tags: [testing, unit-tests, ci, in-memory-store]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-1272ca1baf6d0cd9ea048363
    resource: repo://internal/eval/eval_test.go
  - id: openwiki-source-932b905de7c3220be428f5c6
    resource: repo://internal/http/flags_test.go
  - id: openwiki-source-34807c38e67e1c45c91262c2
    resource: repo://internal/web/server_test.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Testing Strategy

## Overview

Flaggo's testing philosophy emphasizes fast, isolated, deterministic unit and integration tests that run without external infrastructure like PostgreSQL. By utilizing in-memory storage implementations (`store.NewMemory()`), test suites execute rapidly and reliably in local developer environments and continuous integration pipelines.

## CI Execution

Continuous integration is defined in `.github/workflows/ci.yml` (`repo://.github/workflows/ci.yml`). The CI pipeline executes the following checks on every push and pull request to `main`:

1. **Linter**: `go vet ./...` to catch common static analysis issues.
2. **Unit Tests**: Runs all unit and integration test packages with the environment variable `STORE=memory` (`repo://.github/workflows/ci.yml#L50-L53`):
   ```bash
   STORE=memory go test -v ./...
   ```
3. **Binary Compilation**: Validates that all binaries build successfully:
   - `cmd/flaggo`
   - `cmd/flaggo-web`
   - `examples/client`

## Test Packages & Suites

Test files are located alongside source code across packages:

- **Evaluation Package (`internal/eval/eval_test.go`)**
  - Tests pure evaluation logic without I/O dependencies (`repo://internal/eval/eval_test.go`).
  - Covers disabled flags, kill switches, 0% and 100% rollout bounds (`repo://internal/eval/eval_test.go#L10-L28`).
  - Validates determinism (`TestEvaluateDeterministic`) and hash distribution rates (`TestEvaluateDistribution`) across large samples (`repo://internal/eval/eval_test.go#L30-L54`).

- **HTTP & Flags Handler Package (`internal/http/flags_test.go`)**
  - Tests HTTP handlers, REST API endpoints (CRUD, kill switches, rollout percentage updates), and error handling (`repo://internal/http/flags_test.go`).
  - Uses fake in-memory stores and `net/http/httptest` response recorders to verify status codes, headers, and JSON payloads.

- **Web Gateway & Server Package (`internal/web/server_test.go`)**
  - Spawns in-process test servers (`httptest.Server`) using `store.NewMemory()` (`repo://internal/web/server_test.go#L24-L52`).
  - Tests dashboard HTML shell rendering (`TestDashboardShellIsServed`), static asset delivery (`TestStaticAssetsAreServed`), proxying of flag APIs through the frontend gateway (`TestGatewayProxiesFlagAPI`), and health check endpoints (`/healthz` and `/readyz`).

## In-Memory Store Isolation

Handler and server integration tests rely on the in-memory store implementation (`store.NewMemory()`). This avoids requiring a live PostgreSQL instance during test execution, ensuring tests are fully parallelizable, hermetic, and independent of database state.

## Related

- [CI Pipeline](../build/ci-pipeline.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
- [Control Plane API](../api/control-plane-api.md)
- [Storage Layer](../storage/storage-layer.md)
