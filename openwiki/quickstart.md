---
type: guide
title: Quickstart Guide
description: Quickstart routing and onboarding guide for Flaggo, featuring local and containerized development workflows.
tags: [quickstart, onboarding, navigation, architecture, development]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Quickstart Guide

Flaggo is a small, self-hosted Feature Flag platform. It decouples **deployment** from **release**: a Control Plane exposes an API to create flags, set rollout percentages, and trigger instant kill switches. Client applications (the Data Plane) poll the API and evaluate flags in memory — so you can change behaviour without restarting or redeploying anything [repo://README.md].

The repository contains three primary components:
- **Backend API (`cmd/flaggo`)**: Flag CRUD, rollout percentages, and kill switches [repo://README.md].
- **Frontend (`cmd/flaggo-web`)**: Dashboard UI plus an `/api` proxy to the backend [repo://README.md].
- **Client (`examples/client`)**: Data Plane example that polls flags, evaluates them, and prints changes [repo://README.md].

---

## Quickstart Task Routing Map

Use the following navigation map to explore Flaggo domains, APIs, architecture, and operational subsystems:

| Domain / Subsystem | Wiki Page | Description |
|----------------|-----------|-------------|
| **Architecture** | [Architecture Overview](architecture/overview.md) | High-level system architecture of Flaggo, control plane, frontend gateway, and persistence [repo://README.md]. |
| **Request Flow** | [Request Flow](architecture/request-flow.md) | Lifecycle of HTTP requests passing through routers, middleware, and handlers. |
| **Control Plane API** | [Control Plane API](api/control-plane-api.md) | REST API endpoints for flag management, rollouts, and kill switches [repo://README.md]. |
| **Middleware** | [API Middleware](api/middleware.md) | HTTP middleware providing request logging, panic recovery, and security headers. |
| **Flag Domain** | [Flag Model](domain/flag-model.md) | Core domain entities, feature flag fields, and schema invariants [repo://internal/model/flag.go]. |
| **Flag Evaluation** | [Flag Evaluation](evaluation/flag-evaluation.md) | Evaluation algorithm handling rollouts, user targeting, and kill switches [repo://README.md, repo://internal/eval/eval.go]. |
| **Data Plane Client** | [Data Plane Client](client/data-plane-client.md) | Data plane client polling behavior and local memory evaluation [repo://README.md, repo://examples/client/main.go]. |
| **Frontend Gateway** | [Frontend Gateway](frontend/gateway.md) | Frontend gateway service, dashboard serving, and reverse proxy [repo://README.md, repo://cmd/flaggo-web/main.go]. |
| **Storage Layer** | [Storage Layer](storage/storage-layer.md) | Storage interface supporting in-memory maps and PostgreSQL backends [repo://cmd/flaggo/main.go, repo://internal/store/store.go]. |
| **Runtime Lifecycle** | [Runtime Lifecycle](runtime/lifecycle.md) | Service initialization, startup, configuration validation, and graceful shutdown. |
| **Configuration** | [Environment Configuration](configuration/environment.md) | Comprehensive reference for environment variables and 12-factor configuration. |
| **Observability** | [Metrics and Logging](observability/metrics-and-logging.md) | Prometheus metrics endpoint (`/metrics`) and structured logging (`slog`) [repo://README.md]. |
| **Health & Readiness** | [Health and Readiness](operations/health-and-readiness.md) | Liveness (`/healthz`) and readiness (`/readyz`) probes [repo://README.md]. |
| **Containerization** | [Containerization](build/containerization.md) | Multi-stage Dockerfiles for backend, frontend, and client components. |
| **CI Pipeline** | [CI Pipeline](build/ci-pipeline.md) | CI pipeline workflows, test suites, and quality checks. |
| **Testing Strategy** | [Testing Strategy](testing/test-strategy.md) | Unit testing, integration testing, and test coverage execution. |

---

## Core Architecture & Runtime Components

Flaggo operates via a decoupled control plane and data plane architecture:

```mermaid
graph TD
    User([Dashboard User]) -->|Port 8090| Frontend[Control Plane Frontend<br/>`cmd/flaggo-web`]
    Frontend -->|Reverse Proxy `/api/*`| Backend[Control Plane Backend<br/>`cmd/flaggo`]
    Backend -->|Pluggable Storage| Store[(In-Memory / Postgres)]
    Client[Data Plane Client<br/>`examples/client`] -->|Polls Flags| Backend
```

1. **Control Plane Backend (`cmd/flaggo`)**: Serves the REST API on port `8080` (by default) for flag management, rollouts, and kill switches. It manages storage via `store.Store` (supporting both in-memory maps and PostgreSQL) [repo://README.md, repo://cmd/flaggo/main.go].
2. **Frontend Dashboard (`cmd/flaggo-web`)**: Serves the web UI on port `8090` and proxies `/api/*` requests directly to the backend API [repo://README.md, repo://cmd/flaggo-web/main.go].
3. **Data Plane Client (`examples/client`)**: Polls the backend API at regular intervals, caching feature flags locally in memory and evaluating them deterministically per user key [repo://README.md, repo://examples/client/main.go].

---

## Local Development & Running

No external database is required for local development because the backend supports an in-memory store (`STORE=memory`) [repo://README.md].

### Option 1: Using the Startup Script

Build and start the backend, dashboard, and client in the background using the helper script:

```sh
./start-non-docker.sh          # builds + starts backend, dashboard, client in the background
./start-non-docker.sh stop     # stops all three
```
Logs are stored under `/tmp/opencode/`. Open the dashboard at **http://localhost:8090** [repo://README.md].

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

## Containerized Stack via Docker Compose

To run the complete containerized stack (including PostgreSQL persistence, backend, frontend dashboard, and client simulation):

```sh
docker compose up --build
```

The frontend dashboard is accessible on port `8080` of the host machine [repo://README.md].

---

## Building and Testing

To build binaries, run code vetting, and execute tests across the module:

```sh
go build ./...
go vet ./...
go test ./...
```
