---
type: build-pipeline
title: CI Pipeline
description: GitHub Actions workflows that lint, test, compile Flaggo, and deploy documentation on pushes and pull requests to main.
tags: [ci, github-actions, build, testing, docs, mkdocs]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-ac18e224ca730c3bd8cec0db
    resource: repo://.github/workflows/docs-deploy.yml
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# CI Pipeline

## Overview

Flaggo uses GitHub Actions to automate code quality checks, test execution, binary compilation, and documentation deployment. The pipelines are split into two primary workflows located in `.github/workflows/`:
1. **Flaggo CI Pipeline** (`ci.yml`): Runs static analysis (`go vet`), unit tests, and compile checks on Go code.
2. **Deploy Docs site** (`docs-deploy.yml`): Builds and deploys the OpenWiki MkDocs documentation site to GitHub Pages.

---

## Flaggo CI Pipeline (`ci.yml`)

### Triggers and Paths

The CI pipeline triggers on `push` and `pull_request` events targeting the `main` branch, as well as manual `workflow_dispatch` triggers [repo://.github/workflows/ci.yml#L4-L24]. To optimize CI resources and avoid running Go tests when only documentation changes, the workflow ignores documentation and wiki paths (`**/*.md`, `docs/**`, `openwiki/**`, `mkdocs.yml`, `requirements.txt`, etc.) [repo://.github/workflows/ci.yml#L8-L23].

### Job Specification

The single job `test-and-build` runs on `ubuntu-latest` and executes the following sequence:

1. **Checkout Code**: Uses `actions/checkout@v4` to clone the repository [repo://.github/workflows/ci.yml#L31-L34].
2. **Setup Go**: Uses `actions/setup-go@v5` configured for Go `1.27.2` with module dependency caching enabled (`cache: true`) [repo://.github/workflows/ci.yml#L36-L41].
3. **Static Analysis**: Runs `go vet ./...` to catch static analysis errors and suspicious constructs [repo://.github/workflows/ci.yml#L43-L46].
4. **Unit Tests**: Executes `go test -v ./...` with `STORE=memory` set in the environment, ensuring unit tests run entirely in-memory without requiring an external PostgreSQL database [repo://.github/workflows/ci.yml#L48-L53].
5. **Binary Compilation Checks**: Compiles all three main binaries to verify there are no compilation errors [repo://.github/workflows/ci.yml#L55-L58]:
   - `./cmd/flaggo` (Control Plane API server)
   - `./cmd/flaggo-web` (Frontend gateway)
   - `./examples/client` (Example SDK client application)
   *(Binaries are compiled with `-o /dev/null` output redirection to verify buildability without retaining artifacts).*

---

## Documentation Deployment Pipeline (`docs-deploy.yml`)

The documentation pipeline runs on pushes to `main` when files under `openwiki/`, `mkdocs.yml`, or `requirements.txt` are modified, or via manual `workflow_dispatch` [repo://.github/workflows/docs-deploy.yml#L3-L7]:

1. **Build Job**: Sets up Python (`3.x`), installs dependencies from `requirements.txt`, and builds the static site with strict Mkdocs checks (`mkdocs build --strict`) [repo://.github/workflows/docs-deploy.yml#L16-L29]. The output directory `site` is uploaded as a GitHub Pages artifact (`actions/upload-pages-artifact@v3`) [repo://.github/workflows/docs-deploy.yml#L30-L33].
2. **Deploy Job**: Deploys the artifact to GitHub Pages via `actions/deploy-pages@v4` under the `github-pages` environment [repo://.github/workflows/docs-deploy.yml#L34-L37].

---

## Related Pages

- [Containerization](containerization.md)
- [Test Strategy](../testing/test-strategy.md)
