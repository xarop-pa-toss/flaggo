---
type: testing-strategy
title: Test Strategy
description: Unit testing patterns, evaluation tests, HTTP handler tests with mock stores, script-based stack verification, and CI execution in Flaggo.
tags: [testing, unit-tests, handlers, evaluation, ci, test-stack]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:07:23.791Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-1272ca1baf6d0cd9ea048363
    resource: repo://internal/eval/eval_test.go
  - id: openwiki-source-932b905de7c3220be428f5c6
    resource: repo://internal/http/flags_test.go
  - id: openwiki-source-34807c38e67e1c45c91262c2
    resource: repo://internal/web/server_test.go
  - id: openwiki-source-0c62e1057fbe1bfed0e85a31
    resource: repo://test_stack.sh
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:07:23.791Z" }
---

# Test Strategy

## Overview

Flaggo employs a multi-tiered testing strategy spanning pure unit tests for feature flag evaluation algorithms, isolated HTTP handler tests with fake/in-memory store implementations, web server endpoint checks, and automated script-based stack verification. CI execution ensures test hygiene via `go vet` and `go test` with in-memory storage configurations (`STORE=memory`).

## Test Suite Structure

Tests live alongside package code (`*_test.go`) across the Go modules:

- **Evaluation Tests (`internal/eval/eval_test.go`)**: Validates pure deterministic evaluation logic, including kill switches, disabled flags, boundary rollout percentages (0% and 100%), hash determinism, and statistical rollout distributions.
- **HTTP Handler Tests (`internal/http/flags_test.go`)**: Exercises CRUD operations, rollout updates, kill-switch triggers, and validation error paths using `httptest.NewRecorder` and an in-memory fake store (`fakeStore`).
- **Web Gateway Tests (`internal/web/server_test.go`)**: Verifies health and readiness endpoint behavior (`/healthz`, `/readyz`).

## Execution Mechanisms

### Local Unit Testing

Developers run tests locally across the module with Go test tooling:

```bash
go test -v ./...
go vet ./...
```

By setting environment variables like `STORE=memory`, tests and runtime components operate against transient memory stores without requiring an external PostgreSQL instance.

### Script-Based Stack Verification (`test_stack.sh`)

For end-to-end local validation of a running containerized or standalone Flaggo stack, `/test_stack.sh` executes an automated sequence of API calls against `http://127.0.0.1:8080`:

1. **Health Check**: Queries `/healthz` to verify service availability.
2. **Flag Creation**: Sends a `POST /api/flags` request to create a test feature flag (`dark-mode`).
3. **Listing & Retrieval**: Queries `/api/flags` and `/api/flags/dark-mode`.
4. **Kill-Switch Trigger**: Posts to `/api/flags/dark-mode/kill-switch` and verifies immediate operational state changes.
5. **Cleanup**: Deletes the test flag via `DELETE /api/flags/dark-mode`.

### CI Pipeline (`.github/workflows/ci.yml`)

The GitHub Actions CI pipeline runs on pull requests and pushes to `main`:
- **Setup**: Configures Go 1.27.2 with dependency caching.
- **Linting**: Executes `go vet ./...`.
- **Unit Testing**: Runs `go test -v ./...` with `STORE=memory`.
- **Compilation**: Verifies binary build integrity for `cmd/flaggo`, `cmd/flaggo-web`, and `examples/client`.

## Related Pages

- [Request Flow](../architecture/request-flow.md)
- [CI Pipeline](../build/ci-pipeline.md)
