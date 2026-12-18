---
type: build-pipeline
title: CI Pipeline
description: GitHub Actions workflow that lints, tests, and compiles Flaggo on every push and pull request to main.
tags: [ci, github-actions, build, testing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# CI Pipeline

## Responsibility

`.github/workflows/ci.yml` ("Flaggo CI Pipeline") automates quality checks on
every `push` and `pull_request` to `main`: static analysis (`go vet`), unit
tests, and compilation of all three binaries.

## Triggers and Filtering

- **Triggers**: `push` and `pull_request` targeting the `main` branch, as well as manual `workflow_dispatch`.
- **Path Ignores**: The workflow ignores documentation and wiki changes to prevent unnecessary CI runs on non-code updates:
  - `**/*.md`
  - `docs/**`
  - `openwiki/**`
  - `mkdocs.yml`
  - `requirements.txt`
  - `.github/workflows/docs-deploy.yml`
  - `.github/workflows/openwiki-update.yml`

## Job Architecture & Execution

The workflow executes on `ubuntu-latest` via the `test-and-build` job:

1. **Checkout Code**: Uses `actions/checkout@v4` to fetch repository content.
2. **Setup Go**: Uses `actions/setup-go@v5` to configure Go `1.27.2` with dependency caching enabled (`cache: true`).
3. **Run Linter**: Executes `go vet ./...` for static analysis and correctness checks.
4. **Run Unit Tests**: Executes `go test -v ./...` with `STORE=memory` so tests run entirely in-memory without requiring an external PostgreSQL instance.
5. **Compile Binaries**: Verifies compilation success and CLI/binary integrity by building all three target binaries (`flaggo`, `flaggo-web`, and the example client) and discarding output to `/dev/null`:
   - `go build -v -o /dev/null ./cmd/flaggo`
   - `go build -v -o /dev/null ./cmd/flaggo-web`
   - `go build -v -o /dev/null ./examples/client`

## Related Workflows

- **Documentation Deployment**: `.github/workflows/docs-deploy.yml` builds and deploys the OpenWiki documentation site via MkDocs when documentation or wiki files change on `main`.

## Related Pages

- [Containerization](../build/containerization.md)
- [Test Strategy](../testing/test-strategy.md)
