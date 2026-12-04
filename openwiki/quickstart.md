---
type: guide
title: Quickstart
description: Quickstart routing map and setup guide for Flaggo, covering local execution, Docker Compose, configuration, and testing.
tags: [quickstart, setup, routing, development, docker]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-04T16:38:12.143Z
sources:
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-04T16:38:12.143Z" }
---

# Quickstart

Flaggo is a lightweight, self-hosted feature flag platform designed to decouple software deployment from feature release. It separates centralized control from client-side evaluation, enabling rapid rollout adjustments, percentage-based targeting, and instant kill switches without requiring client restarts or redeployments [repo://README.md].

This guide provides a quick routing map to explore the wiki hierarchy and step-by-step instructions for running, configuring, and testing Flaggo locally or via Docker Compose.

---

## Architecture & Wiki Routing Map

Use the following wiki hierarchy to explore Flaggo's architecture, pipelines, and testing strategy:

| Domain / Topic | Wiki Page | Description |
|----------------|-----------|-------------|
| **Architecture** | [Architecture Overview](architecture/overview.md) | High-level architectural overview of the control plane backend, frontend API gateway, data-plane client, and storage abstraction [repo://openwiki/architecture/overview.md]. |
| **CI Pipeline** | [CI Pipeline](build/ci-pipeline.md) | GitHub Actions workflows automating static analysis (`go vet`), unit tests with in-memory storage, binary compilation, and documentation deployment [repo://openwiki/build/ci-pipeline.md]. |
| **Testing** | [Test Strategy](testing/test-strategy.md) | Testing strategy, coverage across packages, and test execution commands [repo://openwiki/testing/test-strategy.md]. |

---

## System Components

Flaggo consists of three primary binaries in a single Go module, supported by optional relational persistence [repo://go.mod#L1-L3, repo://README.md]:

1. **Backend API (`cmd/flaggo`)**: Exposes REST endpoints for flag CRUD operations, rollout percentage configurations, and instant kill switches. Supports in-memory and PostgreSQL storage [repo://cmd/flaggo/main.go, repo://README.md].
2. **Frontend Dashboard (`cmd/flaggo-web`)**: Serves the management UI and acts as an HTTP reverse proxying `/api/*` requests to the backend [repo://cmd/flaggo-web/main.go, repo://README.md].
3. **Data Plane Client (`examples/client`)**: Simulates consuming applications that poll the control plane, evaluate flags locally in memory, and print real-time state changes [repo://README.md, repo://examples/client/main.go].

---

## Running Locally

No external database is required for local development because the backend supports an in-memory storage mode (`STORE=memory`) [repo://README.md].

### Option 1: Using the Non-Docker Script

Build and start the backend, dashboard, and client in the background using the helper script:

```sh
./start-non-docker.sh          # builds + starts backend, dashboard, client in the background
./start-non-docker.sh stop     # stops all three
```

Logs are stored under `/tmp/opencode/`. Open the dashboard at **http://localhost:8090** [repo://start-non-docker.sh, repo://README.md].

### Option 2: Running in Three Terminals

You can run each component in a separate terminal:

**Terminal 1 — Backend API (port 8080):**
```sh
STORE=memory go run ./cmd/flaggo
```

**Terminal 2 — Frontend Dashboard (port 8090):**
```sh
PORT=8090 BACKEND_URL=http://127.0.0.1:8080 go run ./cmd/flaggo-web
```

**Terminal 3 — Data-Plane Client:**
```sh
CONTROL_PLANE_URL=http://127.0.0.1:8080 go run ./examples/client
```

---

## Running with Docker Compose

To run the complete containerized stack (PostgreSQL, backend, frontend dashboard, and client simulation):

```sh
docker compose up --build
```

The frontend dashboard is exposed on port `8080` of the host machine [repo://compose.yaml].

---

## Testing & Compilation

To build binaries, run code vetting, and execute tests across the module:

```sh
go build ./...
go vet ./...
STORE=memory go test -v ./...
```
