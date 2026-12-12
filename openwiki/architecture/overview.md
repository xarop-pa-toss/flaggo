---
type: architecture-overview
title: Architecture Overview
description: High-level system architecture of the Flaggo feature flag platform, detailing the relationship between control plane backend, frontend API gateway, data plane clients, and storage backends.
tags: [architecture, overview, control-plane, data-plane, backend, frontend, storage, mermaid]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:07:23.791Z
sources:
  - id: openwiki-source-4cae579004db10634e547e3a
    resource: repo://cmd/flaggo-web/main.go
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-7bd911fdd3026b7b031a01e3
    resource: repo://go.mod
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:07:23.791Z" }
---

# Architecture Overview

Flaggo is a lightweight, self-hosted feature flag platform designed to decouple software deployment from feature release. The system separates centralized management (Control Plane) from client-side evaluation (Data Plane), enabling rapid rollout adjustments, percentage-based targeting, and instant kill switches without requiring client restarts or redeployments [repo://README.md].

## System Architecture Diagram

The Flaggo platform is organized around a Control Plane (Backend API and Frontend Dashboard), a Data Plane (Client applications), and pluggable storage backends [repo://README.md, repo://go.mod]:

```mermaid
graph TD
    Browser([Browser User]) -->|Port 8090| Frontend[Control Plane Frontend<br/>`cmd/flaggo-web`]
    Frontend -->|Reverse Proxy `/api/*`<br/>Port 8080| Backend[Control Plane Backend<br/>`cmd/flaggo`]
    Backend -->|Postgres / In-Memory| Store[(Persistence Store)]
    Client[Data Plane Client<br/>`examples/client`] -->|Polls Flags & Evaluates in Memory| Backend
```

## Core Components & Responsibilities

1. **Control Plane Backend (`cmd/flaggo`)**
   - Exposes the core REST API for feature flag CRUD operations, rollout percentage configuration, and kill switch toggles [repo://README.md].
   - Manages health probes (`/healthz` liveness, `/readyz` readiness) and Prometheus metrics (`/metrics`) [repo://README.md, repo://internal/http/health.go].
   - Abstracts persistence behind the `store.Store` interface, supporting both in-memory maps for local development and Postgres databases with automatic schema migrations [repo://README.md, repo://cmd/flaggo/main.go, repo://internal/store/store.go].

2. **Control Plane Frontend (`cmd/flaggo-web`)**
   - Serves the management dashboard UI for operators [repo://README.md, repo://cmd/flaggo-web/main.go].
   - Acts as an API gateway that reverse-proxies `/api/*` traffic to the Control Plane Backend (`BACKEND_URL`) [repo://README.md, repo://cmd/flaggo-web/main.go].
   - Serves as the primary ingress component that binds to host ports in containerized deployments.

3. **Data Plane Client (`examples/client`)**
   - Represents consuming microservices or client applications.
   - Periodically polls the Control Plane Backend API to synchronize feature flag definitions [repo://README.md, repo://examples/client/main.go].
   - Evaluates flags locally in memory using deterministic hashing (combining flag name and user key) for rollouts, as well as immediate boolean checks and kill switches, ensuring ultra-low latency without centralized lookup overhead per request [repo://README.md, repo://internal/eval/eval.go].

4. **Storage Backends (`internal/store`)**
   - **In-Memory Store (`store.NewMemory`)**: Zero-dependency store ideal for local development, testing, and ephemeral environments (`STORE=memory`) [repo://README.md, repo://cmd/flaggo/main.go].
   - **Postgres Store (`store.NewPostgres`)**: Relational durable persistence with automatic table migration (`STORE=postgres`) [repo://README.md, repo://cmd/flaggo/main.go]. If unavailable at startup, the backend gracefully starts in a degraded readiness state (`readyz` unready) while maintaining liveness [repo://cmd/flaggo/main.go].

## Data & Control Flows

- **Management Flow**: Operators interact with the Frontend UI (`cmd/flaggo-web`), which proxies requests to the Backend API (`cmd/flaggo`), which in turn persists state changes to the underlying storage store (`store.Store`) [repo://README.md, repo://cmd/flaggo-web/main.go, repo://cmd/flaggo/main.go].
- **Evaluation Flow**: Client applications poll the Backend API at regular intervals. The client caches flag states locally and evaluates feature access in-memory against user identifiers using deterministic percentage rollout rules and kill switches [repo://README.md, repo://examples/client/main.go].

## Related Pages

- [Request Flow](request-flow.md)
- [Flag Model](../domain/flag-model.md)
- [Quickstart](../quickstart.md)
