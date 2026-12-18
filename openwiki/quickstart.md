---
type: "Guide"
title: "Quickstart"
description: "Task-routing and quickstart entrypoint for the Flaggo feature-flag repository wiki."
tags: ["quickstart", "onboarding", "navigation", "development"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Quickstart Guide

Welcome to the **Flaggo** feature flag platform repository wiki! Flaggo is a small, self-hosted feature flag platform designed to decouple deployment from release.

## What is Flaggo?

Flaggo consists of three primary components:
- **Backend API (`cmd/flaggo`)**: The control plane API providing flag CRUD, rollout percentages, and kill switches.
- **Frontend (`cmd/flaggo-web`)**: The dashboard UI combined with an `/api` proxy gateway to the backend.
- **Client (`examples/client`)**: The data-plane client that polls flags, evaluates them in memory, and prints changes.

---

## Navigation Map

Explore the Flaggo documentation hierarchy across domains:

| Domain / Topic | Wiki Page | Description |
|----------------|-----------|-------------|
| **Architecture** | [Architecture Overview](architecture/overview.md) | High-level architectural overview of Flaggo components, control plane, and data plane. |
| **Architecture** | [Request Flow](architecture/request-flow.md) | End-to-end request lifecycle for flag creation, updates, and evaluation polling. |
| **API** | [Control Plane API](api/control-plane-api.md) | REST API reference for flag management, health probes, and metrics. |
| **API** | [API Middleware](api/middleware.md) | HTTP middleware implementation details. |
| **Client** | [Data Plane Client](api/control-plane-api.md) *(or client/data-plane-client.md)* | Data-plane client usage and evaluation patterns. |
| **Configuration** | [Configuration and Environment](configuration/environment.md) | Configuration management and environment variables across backend, frontend, and client. |
| **Domain** | [Flag Model](domain/flag-model.md) | Feature flag domain model specification. |
| **Evaluation** | [Flag Evaluation](evaluation/flag-evaluation.md) | Flag evaluation logic and runtime algorithm. |
| **Frontend** | [Frontend Gateway](frontend/gateway.md) | Frontend web gateway architecture. |
| **Observability** | [Metrics and Logging](observability/metrics-and-logging.md) | Observability, Prometheus metrics, and structured logging. |
| **Operations** | [Health and Readiness](operations/health-and-readiness.md) | Operational health and readiness probes (`/healthz`, `/readyz`). |
| **Runtime** | [Runtime Lifecycle](runtime/lifecycle.md) | Application runtime lifecycle and graceful shutdown coordination. |
| **Storage** | [Storage Layer](storage/storage-layer.md) | Storage and data persistence layer supporting PostgreSQL and in-memory stores. |
| **Testing** | [Test Strategy](testing/test-strategy.md) | Repository testing strategy and test suites. |
| **Build & CI** | [CI Pipeline](build/ci-pipeline.md) | CI/CD pipeline and GitHub Actions automation. |
| **Build & CI** | [Containerization](build/containerization.md) | Docker build configurations and container images. |

---

## Local Development

No external database is required for local development because the backend supports an in-memory store (`STORE=memory`).

### Option 1: Using the Non-Docker Script

Build and start the backend, dashboard, and client in the background using the helper script:

```sh
./start-non-docker.sh          # builds + starts backend, dashboard, client in the background
./start-non-docker.sh stop     # stops all three
```

Logs are stored under `/tmp/opencode/`. Open the dashboard at **http://localhost:8090**.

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

## Docker Compose Setup

To run the complete containerized stack (including PostgreSQL persistence, backend, frontend dashboard, and client simulation):

```sh
docker compose up --build
```

---

## Building and Testing

To build binaries, run code vetting, and execute tests across the module:

```sh
go build ./...
go vet ./...
go test ./...
```
