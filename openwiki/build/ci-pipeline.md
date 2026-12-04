---
type: build-pipeline
title: CI Pipeline
description: GitHub Actions workflows that automate testing, linting, compilation, and documentation deployment for Flaggo.
tags: [ci, github-actions, build, testing, documentation, workflows]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T16:38:12.143Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
generated: { by: "openwiki/0.9.0", at: "2026-12-04T16:38:12.143Z" }
---

# CI Pipeline

## Overview

Flaggo uses GitHub Actions to automate code quality checks, build verification, and documentation deployment. The continuous integration and deployment setup comprises two primary workflow files in `.github/workflows/`:
1. **CI Pipeline (`ci.yml`)**: Automates static analysis (`go vet`), unit testing, and binary compilation on pushes and pull requests to `main`. It also skips redundant runs on docs-only changes.
2. **Docs Deployment Workflow (`docs-deploy.yml`)**: Builds and deploys the MkDocs OpenWiki documentation site to GitHub Pages whenever documentation or configuration files change on `main`.

---

## 1. CI Workflow (`ci.yml`)

The main continuous integration pipeline runs on GitHub-hosted runners (`ubuntu-latest`) whenever code is pushed to `main` or a pull request targets `main`.

### Triggers and Path Filtering

To optimize CI resource usage and speed up feedback on non-code changes, the CI workflow ignores documentation and wiki changes. Specifically, pushes and pull requests ignoring the following paths trigger the CI job:
- Markdown files (`**/*.md`)
- Documentation and wiki directories (`docs/**`, `openwiki/**`)
- MkDocs configuration and requirements (`mkdocs.yml`, `requirements.txt`)
- GitHub workflows for docs or updates (`.github/workflows/docs-deploy.yml`, `.github/workflows/openwiki-update.yml`)

In addition, manual trigger dispatch (`workflow_dispatch`) is enabled.

### Job Details: `test-and-build`

The workflow executes a single job (`test-and-build`) comprising the following sequential steps:

1. **Checkout Code**: Uses `actions/checkout@v4` to clone the repository into the runner environment.
2. **Setup Go**: Uses `actions/setup-go@v5` to provision Go version `1.27.2` with module caching enabled (`cache: true`).
3. **Run Linter (`go vet`)**: Executes static analysis via `go vet ./...`.
4. **Run Unit Tests**: Executes unit tests with `STORE=memory` configured in the environment (`STORE: memory`), ensuring tests run purely in-memory without requiring an external PostgreSQL instance.
5. **Compile Binaries**: Validates that all three core Go packages compile successfully by building them and discarding the output:
   - Backend API: `go build -v -o /dev/null ./cmd/flaggo`
   - Frontend Dashboard: `go build -v -o /dev/null ./cmd/flaggo-web`
   - Example Client: `go build -v -o /dev/null ./examples/client`

---

## 2. Docs Deployment Workflow (`docs-deploy.yml`)

The documentation deployment workflow manages building and publishing the OpenWiki documentation site to GitHub Pages.

### Triggers
- Pushes to the `main` branch affecting documentation paths (`openwiki/**`, `mkdocs.yml`, `requirements.txt`).
- Manual workflow dispatch (`workflow_dispatch`).

### Jobs
1. **`build`**: Sets up Python 3.x, installs dependencies from `requirements.txt`, builds the static site strictly (`mkdocs build --strict`), and uploads the output directory (`site`) as a GitHub Pages artifact (`actions/upload-pages-artifact@v3`).
2. **`deploy`**: Depends on the `build` job and deploys the artifact to GitHub Pages (`actions/deploy-pages@v4`) under the `github-pages` environment.

---

## Related Documentation

- [Quickstart Guide](../quickstart.md)
- Architecture and testing guides under the OpenWiki knowledge base.
