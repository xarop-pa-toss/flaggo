---
type: build-pipeline
title: CI Pipeline
description: GitHub Actions workflows for continuous integration testing and automated documentation deployment.
tags: [ci, github-actions, build, testing, documentation, mkdocs]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-ac18e224ca730c3bd8cec0db
    resource: repo://.github/workflows/docs-deploy.yml
  - id: openwiki-source-373640cd8a0886cee69db282
    resource: repo://requirements.txt
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# CI Pipeline

## Overview

Flaggo maintains automated workflows using GitHub Actions under `.github/workflows/`:
1. **CI Pipeline** (`.github/workflows/ci.yml`): Validates code quality, runs unit tests, and verifies compilation across pull requests and pushes to `main`.
2. **Documentation Deployment** (`.github/workflows/docs-deploy.yml`): Builds and deploys the OpenWiki MkDocs documentation site to GitHub Pages upon updates to documentation sources.

## CI Workflow (`ci.yml`)

### Triggers and Exclusions
The CI pipeline runs on:
- `push` to `main`
- `pull_request` to `main`
- `workflow_dispatch` (manual trigger)

To conserve CI resources and avoid redundant test runs, pushes and pull requests targeting documentation or wiki files (`**/*.md`, `docs/**`, `openwiki/**`, `mkdocs.yml`, `requirements.txt`, and workflow files related to docs/wiki updates) are excluded via `paths-ignore`.

### Job Steps (`test-and-build`)
Running on `ubuntu-latest`, the `test-and-build` job executes the following sequential steps:

1. **Checkout Code**: Uses `actions/checkout@v4`.
2. **Setup Go**: Uses `actions/setup-go@v5` with Go version `1.27.2` and dependency caching enabled.
3. **Run Linter (`go vet`)**: Executes static analysis across all packages via `go vet ./...`.
4. **Run Unit Tests**: Executes all unit tests with `STORE=memory` set in the environment so tests run entirely in-memory without requiring an external PostgreSQL instance.
5. **Compile Binaries**: Verifies that all binaries compile successfully without errors by building them with output discarded to `/dev/null`:
   - `./cmd/flaggo` (CLI tool)
   - `./cmd/flaggo-web` (Web UI/Gateway service)
   - `./examples/client` (Go example client)

## Documentation Deployment Workflow (`docs-deploy.yml`)

The documentation workflow automates publishing the OpenWiki documentation site:
- **Triggers**: Pushes to `main` affecting `openwiki/**`, `mkdocs.yml`, or `requirements.txt`, as well as manual `workflow_dispatch`.
- **Permissions**: Configured with strict repository permissions (`contents: read`, `pages: write`, `id-token: write`) and concurrency controls.
- **Build Job**: Sets up Python (`3.x`), installs dependencies specified in `requirements.txt` (`mkdocs>=1.5`, `mkdocs-material>=9.5`), and builds the static site strictly (`mkdocs build --strict`), uploading the generated `site` artifact.
- **Deploy Job**: Deploys the built artifact to GitHub Pages via `actions/deploy-pages@v4`.

## Gaps and Future Enhancements

- **Container Image Builds**: Container builds and publishing (e.g., to GHCR using `docker/build-push-action`) are handled separately from standard code CI. See [Containerization](containerization.md).
- **Vulnerability Scanning**: Security tooling such as `govulncheck` or Trivy scanning can be integrated into future pipeline stages.
- **Action Pinning**: GitHub Actions are currently referenced by major version tags (`@v4`, `@v5`) rather than immutable commit SHAs.

## Related

- [Containerization](containerization.md)
- [Test Strategy](../testing/test-strategy.md)
