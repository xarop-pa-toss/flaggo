---
type: testing-strategy
title: Testing Strategy
description: Unit tests, handler tests, evaluation tests, and CI test execution for Flaggo using in-memory stores.
tags: [testing, unit-tests, handlers, eval, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-1272ca1baf6d0cd9ea048363
    resource: repo://internal/eval/eval_test.go
  - id: openwiki-source-932b905de7c3220be428f5c6
    resource: repo://internal/http/flags_test.go
  - id: openwiki-source-34807c38e67e1c45c91262c2
    resource: repo://internal/web/server_test.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Testing Strategy

## Overview

Flaggo maintains a lightweight testing approach anchored on unit and handler tests co-located with source code (`*_test.go`). Tests run without external dependencies such as PostgreSQL by leveraging in-memory store implementations or fakes.

## Test Suites & Structure

- **Evaluation Tests (`internal/eval/eval_test.go`)**:
  - Tests pure evaluation logic (`Evaluate`) under various flag states: disabled flags, kill switches, 0% rollouts, and 100% rollouts.
  - Verifies determinism (evaluating the same user and flag multiple times yields identical results).
  - Verifies distribution across a large sample size for intermediate rollout percentages (e.g., ~30%).
- **Handler & API Tests (`internal/http/flags_test.go`)**:
  - Uses `httptest.NewRequest`, `httptest.NewRecorder`, and in-memory store fakes to test HTTP handlers without database overhead.
  - Covers CRUD operations (`POST /flags`, `GET /flags`, `GET /flags/{name}`, etc.), rollout updates, and error paths.
- **Web / Gateway Tests (`internal/web/server_test.go`)**:
  - Verifies health and readiness probes (`/healthz`, `/readyz`).

## CI Pipeline Integration

GitHub Actions runs the test suite on push and pull requests to `main` (ignoring markdown documentation changes). As defined in `.github/workflows/ci.yml`:

1. Sets up Go (version `1.27.2`) with caching enabled.
2. Runs static analysis via `go vet ./...`.
3. Executes unit and handler tests with `STORE=memory` and verbose output (`go test -v ./...`).
4. Compiles binaries (`flaggo`, `flaggo-web`, and client examples) to ensure compilation integrity.
