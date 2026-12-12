---
type: "Guide"
title: "Quickstart Guide"
description: "Central onboarding guide and task-routing map for developers exploring Flaggo, covering local development, Docker Compose, and documentation navigation."
tags: ["quickstart", "onboarding", "navigation", "development", "docker"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:07:23.791Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:07:23.791Z" }
---

# Quickstart Guide

## What is Flaggo?

Flaggo is a small, self-hosted feature flag platform that decouples **deployment** from **release**. A Control Plane exposes an API to create flags, configure rollout percentages, and trigger instant kill switches. Client applications (the Data Plane) poll the API and evaluate flags in memory—allowing you to change runtime behavior instantly without restarting or redeploying services.

The repository is organized around three core components and an in-memory/PostgreSQL storage layer:
- **Backend API (`cmd/flaggo`)**: Provides feature flag CRUD operations, rollout percentages, kill switches, and health probes (`/healthz`, `/readyz`, `/metrics`).
- **Frontend Dashboard (`cmd/flaggo-web`)**: Serves the user interface and acts as an `/api` proxy to the backend API.
- **Client (`examples/client`)**: A reference Data Plane client that polls flag definitions, evaluates them locally, and logs runtime changes.

---

## Documentation Navigation Map

Explore the Flaggo knowledge base across major architectural and operational domains:

| Domain / Topic | Wiki Page | Description |
|----------------|-----------|-------------|
| **Architecture** | [Architecture Overview](architecture/overview.md) | High-level architectural overview of the system, components, and data flows. |
| **Request Flow** | [Request and Data Flow](architecture/request-flow.md) | Trace representative end-to-end control and data flows across callers, state persistence, and client interaction. |
| **Configuration** | [Environment Configuration](configuration/environment.md) | Comprehensive reference for environment variables and configuration settings. |
| **Build & CI** | [CI Pipeline](build/ci-pipeline.md) | Document the automated build, test, and CI workflow. |
| **Testing** | [Test Strategy](testing/test-strategy.md) | Detail testing patterns, test execution scripts, and verification strategies. |

---

## Local Development Workflows

No external database is required for local development because the backend supports an in-memory store (`STORE=memory`).

### Option 1: Using the Non-Docker Script (`start-non-docker.sh`)

The helper script builds and starts the backend, dashboard, and client processes in the background:

```sh
./start-non-docker.sh          # builds + starts backend, dashboard, client in the background
./start-non-docker.sh stop     # stops all background processes gracefully
```

Logs are saved under `/tmp/opencode/`. Open the dashboard at **http://localhost:8090**.

### Option 2: Running in Three Terminals

You can run each component individually in separate terminals:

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

## Docker Compose Setup

To run the complete containerized stack (PostgreSQL persistence, backend API, frontend dashboard, and client simulation):

```sh
docker compose up --build
```

The frontend dashboard is accessible on port `8080` of the host machine (with the backend and database securely isolated on the internal Docker network).

---

## Building, Vetting, and Testing

Run standard Go commands to build binaries, vet code, and execute tests across the module:

```sh
go build ./...
go vet ./...
go test ./...
```
