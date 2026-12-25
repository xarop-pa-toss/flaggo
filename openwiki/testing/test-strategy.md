---
type: testing-strategy
title: Test Strategy
description: Comprehensive testing strategy and test suite documentation for Flaggo unit tests, handler tests, evaluation tests, and test execution scripts.
tags: [testing, unit-tests, handlers, eval, ci, test-stack]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-1272ca1baf6d0cd9ea048363
    resource: repo://internal/eval/eval_test.go
  - id: openwiki-source-932b905de7c3220be428f5c6
    resource: repo://internal/http/flags_test.go
  - id: openwiki-source-34807c38e67e1c45c91262c2
    resource: repo://internal/web/server_test.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Test Strategy

## Responsibility & Architecture

Flaggo employs a multi-layered testing strategy designed to ensure reliability, correctness, and speed without requiring heavyweight external dependencies for core test suites. The testing framework spans:
- **Pure Function & Logic Tests**: Validating evaluation algorithms and determinism without I/O.
- **Handler & API Unit Tests**: Verifying CRUD, rollout, and kill-switch endpoints using in-memory mock stores and `net/http/httptest`.
- **Integration & Stack Verification Scripts**: End-to-end operational script validation (`repo://test_stack.sh`) testing the running HTTP and API server stack.
- **Continuous Integration Pipeline**: Automated execution via GitHub Actions (`repo://.github/workflows/ci.yml`) enforcing `go vet`, in-memory unit tests, and binary compilation checks.

---

## Test Suite Structure

### 1. Evaluation Engine Tests (`internal/eval/eval_test.go`)
`repo://internal/eval/eval_test.go` exercises the core feature flag evaluation engine (`Evaluate`) as a pure function:
- **`TestEvaluate`**: Tests boundary conditions including disabled flags, active kill switches, `0%` rollouts, and `100%` rollouts [repo://internal/eval/eval_test.go#L10-L31].
- **`TestEvaluateDeterministic`**: Asserts that repeated evaluations for a given user (`alice`) yield identical results [repo://internal/eval/eval_test.go#L33-L41].
- **`TestEvaluateDistribution`**: Validates the statistical rollout distribution across 10,000 synthetic keys for a `30%` rollout flag, ensuring the active rate remains within expected tolerance (`0.25` to `0.35`) [repo://internal/eval/eval_test.go#L43-L54].

### 2. HTTP Handler & CRUD Tests (`internal/http/flags_test.go`)
`repo://internal/http/flags_test.go` (and related web and handler tests) validates API endpoints using lightweight in-memory fake stores (`fakeStore`) and `net/http/httptest`:
- **In-Memory Store Isolation**: Handler and eval tests use in-memory stores so they run entirely without Postgres; CI configures `STORE=memory` [repo://.github/workflows/ci.yml#L48-L53, repo://internal/http/flags_test.go#L16-L61].
- **CRUD & Control Endpoints**: Tests flag creation, retrieval, listing, rollout updates, and kill-switch triggers against HTTP multiplexers without external database dependencies [repo://internal/http/flags_test.go#L63-L100].

### 3. Gateway Server Tests (`internal/web/server_test.go`)
Tests gateway routing, frontend serving, and liveness/readiness probes (`/healthz` and `/readyz`).

---

End-to-end stack verification script `repo://test_stack.sh` automates a full lifecycle test against a running Flaggo container or server instance:
1. Verifies `/healthz` liveness probe.
2. Creates a test feature flag (`dark-mode`) via REST API (`POST /api/flags`).
3. Lists active flags (`GET /api/flags`).
4. Fetches specific flag details (`GET /api/flags/dark-mode`).
5. Triggers the instant kill-switch (`POST /api/flags/dark-mode/kill-switch`).
6. Verifies state update post-kill-switch.
7. Cleans up the test flag (`DELETE /api/flags/dark-mode`).

---

## Continuous Integration (`ci.yml`)

The CI pipeline (`repo://.github/workflows/ci.yml`) runs on push and pull requests to `main` (excluding documentation-only changes) [repo://.github/workflows/ci.yml#L4-L24]:
- Sets up Go `1.27.2` with module caching [repo://.github/workflows/ci.yml#L36-L41].
- Runs `go vet ./...` for static analysis [repo://.github/workflows/ci.yml#L43-L46].
- Executes `STORE=memory go test -v ./...` to ensure all unit and handler tests pass cleanly without requiring a live Postgres instance [repo://.github/workflows/ci.yml#L48-L53].
- Compiles binaries (`flaggo`, `flaggo-web`, and example client) to verify build integrity [repo://.github/workflows/ci.yml#L55-L58].

---

## Related Pages

- [CI Pipeline](../build/ci-pipeline.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
- [Control Plane API](../api/control-plane-api.md)
- [Storage Layer](../storage/storage-layer.md)
