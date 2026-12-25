---
type: "Guide"
title: "Quickstart Guide"
description: "Onboarding quickstart guide and navigation entrypoint for Flaggo developers and operators."
tags: ["quickstart", "onboarding", "navigation", "development", "docker"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Quickstart Guide

## What is Flaggo?

Flaggo is a lightweight, self-hosted feature flag platform designed to decouple **deployment** from **release**. The platform consists of a **Control Plane** (backend API for managing flags, rollout percentages, and kill switches), a **Frontend Dashboard** (web UI with a reverse-proxy gateway), and a **Data Plane Client** (polling client that evaluates flags locally in memory).

---

## Workspace Navigation

Explore the complete OpenWiki knowledge base across architecture, APIs, data models, operations, and testing:

| Domain / Category | Wiki Pages | Description |
|-------------------|------------|-------------|
| **Architecture** | [Architecture Overview](architecture/overview.md)<br>[Request Flow](architecture/request-flow.md) | High-level system topology, components, and request sequence flows across control and data planes. |
| **Control Plane API** | [Control Plane API](api/control-plane-api.md)<br>[Middleware](api/middleware.md) | REST endpoints for flag CRUD, rollout, kill switches, and cross-cutting HTTP middleware. |
| **Domain & Evaluation** | [Flag Model](domain/flag-model.md)<br>[Flag Evaluation](evaluation/flag-evaluation.md) | Core feature flag domain structures and local evaluation algorithms. |
| **Storage & Runtime** | [Storage Layer](storage/storage-layer.md)<br>[Lifecycle](runtime/lifecycle.md)<br>[Health and Readiness](operations/health-and-readiness.md) | In-memory and PostgreSQL persistence, application lifecycle, and health probes. |
| **Clients & Gateway** | [Data Plane Client](client/data-plane-client.md)<br>[Frontend Gateway](frontend/gateway.md) | Polling data-plane client and web dashboard UI gateway proxy. |
| **Observability & Build** | [Metrics and Logging](observability/metrics-and-logging.md)<br>[CI Pipeline](build/ci-pipeline.md)<br>[Containerization](build/containerization.md)<br>[Test Strategy](testing/test-strategy.md)<br>[Environment Configuration](configuration/environment.md) | Prometheus metrics, logging, CI/CD pipelines, Docker setup, test suite, and environment variables. |

---

## Local Development & Setup Scripts

No external database is required for initial local development because the backend defaults to an in-memory store.

### Option 1: Using the Background Helper Script (`start-non-docker.sh`)

The repository provides [start-non-docker.sh](repo://start-non-docker.sh) to compile binaries and run the backend API, frontend dashboard, and data-plane client in the background:

```sh
# Start backend, frontend, and client in the background
./start-non-docker.sh

# Stop all background processes
./start-non-docker.sh stop
```

Logs are written to `/tmp/opencode/`, and PIDs are tracked in `/tmp/opencode/flaggo.pids`. Access the dashboard at **http://localhost:8090**.

### Option 2: Running in Separate Terminals

For interactive development and live log output, run each component manually:

**Terminal 1 — Backend API (port 8080):**
```sh
STORE=memory go run ./cmd/flaggo serve
```

**Terminal 2 — Frontend Dashboard (port 8090):**
```sh
PORT=8090 BACKEND_URL=http://127.0.0.1:8080 go run ./cmd/flaggo-web serve
```

**Terminal 3 — Data-Plane Client Example:**
```sh
CONTROL_PLANE_URL=http://127.0.0.1:8080 go run ./examples/client
```

---

## Docker Compose Setup

To run the complete containerized stack (including PostgreSQL persistence, backend, frontend, and client simulation):

```sh
docker compose up --build
```

---

## Building and Testing

Verify your environment by building binaries, vetting code, and running tests:

```sh
go build ./...
go vet ./...
go test ./...
```
