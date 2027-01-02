---
type: architecture-overview
title: Architecture Overview
description: High-level system architecture of Flaggo, detailing its control plane backend, frontend API gateway, data-plane polling client, and pluggable persistence.
tags: [architecture, overview, components, monorepo, control-plane, data-plane]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-4cae579004db10634e547e3a
    resource: repo://cmd/flaggo-web/main.go
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
  - id: openwiki-source-e3cb3b23134555f93bb85e79
    resource: repo://internal/http/health.go
  - id: openwiki-source-e689a4a46f2ebef989178800
    resource: repo://internal/http/router.go
  - id: openwiki-source-4a81fcd95533ed8ba5a77739
    resource: repo://internal/store/store.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Architecture Overview

Flaggo is a lightweight, self-hosted feature flag platform designed to decouple software deployment from feature release. The system separates centralized management from client-side evaluation, enabling rapid rollout adjustments, percentage-based targeting, and instant kill switches without requiring client restarts or redeployments.

## System Components

Flaggo is organized around three primary binaries within a single Go module (`github.com/xarop-pa-toss/flaggo`), supported by optional relational persistence [repo://go.mod#L1-L3, repo://README.md]:

```mermaid
graph TD
    User([Browser User]) -->|Port 8090| Frontend[Control Plane Frontend<br/>`cmd/flaggo-web`]
    Frontend -->|Reverse Proxy `/api/*`| Backend[Control Plane Backend<br/>`cmd/flaggo`]
    Backend -->|Postgres / In-Memory| Store[(Persistence Store)]
    Client[Data Plane Client<br/>`examples/client`] -->|Polls Flags| Backend
```

- **Control Plane Backend** (`cmd/flaggo`): Exposes the core REST API for feature flag CRUD operations, kill switches, and rollout percentage configurations. It handles health and readiness checks (`/healthz`, `/readyz`), emits Prometheus metrics (`/metrics`), supports graceful shutdown, and abstracts persistence behind a pluggable storage interface [repo://cmd/flaggo/main.go, repo://README.md, repo://internal/http/router.go].
- **Control Plane Frontend** (`cmd/flaggo-web`): Serves the management dashboard UI and acts as an API gateway that reverse-proxies `/api/*` requests to the backend. In containerized deployments, it is the primary service that publishes a host port [repo://cmd/flaggo-web/main.go].
- **Data Plane Client** (`examples/client`): Represents consuming applications. It periodically polls the backend API for flag definitions and evaluates feature states locally in memory per user key, printing real-time state transitions [repo://README.md, repo://examples/client/main.go].
- **Postgres Store** (Optional): Provides durable relational storage. When configured via `STORE=memory`, the backend runs entirely in-memory, eliminating database dependencies for local development and testing [repo://cmd/flaggo/main.go, repo://README.md].

## Monorepo & Internal Package Layout

The repository is structured as a single Go module with shared packages under `internal/`:

- `internal/config`: Environment variable loading and validation using 12-factor configuration principles.
- `internal/http`: Backend REST API routers, flag handlers, and health probe endpoints (`internal/http/router.go`, `internal/http/flags.go`, `internal/http/health.go`).
- `internal/web`: Frontend dashboard templates/assets and HTTP reverse proxy logic (`internal/web/server.go`).
- `internal/store`: Pluggable storage abstraction (`store.Store` interface) supporting both in-memory maps (`internal/store/memory.go`) and Postgres database backends (`internal/store/postgres.go`) with automatic schema migration [repo://cmd/flaggo/main.go].
- `internal/model`: Core domain entities (feature flags, rollout settings, audit structures) (`internal/model/flag.go`).
- `internal/eval`: Deterministic client-side flag evaluation rules (kill switches, boolean states, and hash-based rollout percentages) (`internal/eval/eval.go`) [repo://README.md].
- `internal/observability`: Prometheus metrics and structured logging (`log/slog`) (`internal/observability/metrics.go`).

## Runtime Topology & Isolation

Services communicate over structured HTTP contracts and internal network routing:
- **`backend`**: Processes REST API requests, maintains flag states via storage backends, and listens internally on port 8080 [repo://cmd/flaggo/main.go].
- **`frontend`**: Exposes management ports to the host machine, proxying browser traffic (`/api/*`) to the backend [repo://cmd/flaggo-web/main.go, repo://README.md].
- **`client`**: Polls the backend API endpoint to synchronize flag states for local evaluation [repo://README.md, repo://examples/client/main.go].

## Key Architectural Principles

1. **Client-Side Evaluation**: Flag evaluation happens within client applications rather than on every server request. Clients cache flags in memory and poll for updates at configured intervals (e.g., every 2 seconds), minimizing control plane load and ensuring low-latency flag decisions [repo://README.md].
2. **Deterministic Rollouts**: Rollout percentages use a deterministic hash combining the flag name and user key (`internal/eval/eval.go`). This ensures consistent user experience across requests without requiring centralized session tracking [repo://README.md].
3. **Graceful Degradation**: Storage is accessed via the `store.Store` interface (`internal/store/store.go`). If Postgres is unavailable or unconfigured in memory mode, the backend can start in a degraded readiness state (`readyz` reports unready) while still servicing liveness probes [repo://cmd/flaggo/main.go, repo://internal/http/health.go].
4. **Command Submodels**: Binaries support robust configuration and startup lifecycle methods [repo://README.md, repo://cmd/flaggo/main.go].

## Related Pages

- [Request Flow](request-flow.md)
- [Quickstart](../quickstart.md)
