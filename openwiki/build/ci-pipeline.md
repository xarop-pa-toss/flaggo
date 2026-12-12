---
type: concept
title: CI Pipeline
description: Automated GitHub Actions workflows for continuous integration, code vetting, unit testing, binary compilation, and documentation deployment.
tags: [ci, github-actions, build, testing, deployment, docs]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:07:23.791Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-ac18e224ca730c3bd8cec0db
    resource: repo://.github/workflows/docs-deploy.yml
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:07:23.791Z" }
---

# CI Pipeline

## Overview

The repository utilizes GitHub Actions to automate continuous integration (CI) and documentation deployment workflows:

1. **Flaggo CI Pipeline** (`.github/workflows/ci.yml`): Validates code quality, runs unit tests, and verifies binary compilation on pushes and pull requests to `main`.
2. **Deploy Docs Site** (`.github/workflows/docs-deploy.yml`): Builds and deploys the OpenWiki documentation site to GitHub Pages whenever wiki content or documentation configs change.

---

## Flaggo CI Pipeline (`ci.yml`)

### Triggers & Scope
The CI workflow runs on:
- `push` to `main` (ignoring changes restricted to Markdown docs, `openwiki/`, `mkdocs.yml`, `requirements.txt`, and workflow files for docs/OpenWiki updates).
- `pull_request` against `main` (ignoring documentation and OpenWiki file paths).
- `workflow_dispatch` manual triggers.

### Job Specification: `test-and-build`
Runs on `ubuntu-latest` and executes the following sequence:

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub Actions
    participant Go as Go 1.27.2 Runtime
    participant Test as Test Suite
    participant Build as Go Compiler

    GH->>GH: Checkout code (actions/checkout@v4)
    GH->>Go: Setup Go 1.27.2 with caching
    GH->>Go: Run Linter (go vet ./...)
    GH->>Test: Run Unit Tests (STORE=memory go test -v ./...)
    GH->>Build: Compile Binaries (flaggo, flaggo-web, examples/client)
```

1. **Checkout Code**: Uses `actions/checkout@v4`.
2. **Setup Go**: Installs Go `1.27.2` via `actions/setup-go@v5` with dependency caching enabled.
3. **Vetting**: Executes `go vet ./...` to catch static analysis issues and suspicious constructs.
4. **Unit Testing**: Runs tests with `STORE=memory` (`STORE=memory go test -v ./...`), ensuring unit tests run entirely in-memory without requiring an external PostgreSQL instance.
5. **Binary Compilation Verification**: Compiles all three primary executables to ensure there are no build regressions:
   - CLI tool: `./cmd/flaggo`
   - Web backend: `./cmd/flaggo-web`
   - Example client: `./examples/client`

---

## Deploy Docs Site (`docs-deploy.yml`)

The documentation workflow automates publishing the OpenWiki documentation site:

- **Triggers**: Pushes to `main` affecting `openwiki/**`, `mkdocs.yml`, or `requirements.txt`, plus manual `workflow_dispatch`.
- **Permissions**: Grants `contents: read`, `pages: write`, and `id-token: write`.
- **Jobs**:
  1. **`build`**: Checks out code, sets up Python (`3.x`), installs dependencies from `requirements.txt`, runs `mkdocs build --strict`, and uploads the generated `site` artifact using `actions/upload-pages-artifact@v3`.
  2. **`deploy`**: Depends on `build`, targeting GitHub Pages environment (`github-pages`) and deploying via `actions/deploy-pages@v4`.

---

## Related Pages

- [Containerization](containerization.md)
- [Test Strategy](../testing/test-strategy.md)
