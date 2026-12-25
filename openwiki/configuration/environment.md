---
type: "Reference"
title: "Environment Configuration"
description: "Comprehensive reference for environment variables and runtime configuration settings across backend, frontend, and client components in Flaggo."
tags: ["configuration", "environment", "12-factor", "backend", "frontend", "client"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-4cae579004db10634e547e3a
    resource: repo://cmd/flaggo-web/main.go
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-a8910515ddd14810ad43f5c1
    resource: repo://internal/config/config.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Environment Configuration

## Responsibility

`internal/config/config.go` loads all runtime configuration for backend and frontend services from environment variables following 12-factor principles (repo://internal/config/config.go). No configuration files are used at runtime; `.env.example` provides local development templates (repo://.env.example). The client example (`examples/client`) reads its own independent subset of environment variables.

## Backend and Frontend Variables

Both the backend (`cmd/flaggo`) and the frontend dashboard gateway (`cmd/flaggo-web`) load common configuration settings via `config.Load()` (repo://cmd/flaggo/main.go, repo://cmd/flaggo-web/main.go):

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8080` | HTTP listen port for the server. Must not be empty. |
| `LOG_LEVEL` | `info` | Logging level (`debug`, `info`, `warn`, `error`). Normalized to lowercase. |
| `STORE` | `postgres` | Storage backend mode: either `postgres` or `memory`. |
| `DATABASE_URL` | (empty) | PostgreSQL connection string (required when `STORE=postgres`). |
| `SHUTDOWN_TIMEOUT` | `10s` | Graceful shutdown timeout budget for HTTP servers. Supports Go durations or bare integer seconds. |
| `READ_TIMEOUT` | `15s` | HTTP server read timeout. |
| `WRITE_TIMEOUT` | `15s` | HTTP server write timeout. |

Additionally, the frontend (`cmd/flaggo-web`) uses:

| Variable | Default | Meaning |
|---|---|---|
| `BACKEND_URL` | `http://api:8080` | Base URL of the Control Plane Backend service accessed by the frontend gateway. |

### Validation Rules

- `PORT` must be non-empty (repo://internal/config/config.go#L36-L38).
- `STORE` must be either `postgres` or `memory` (repo://internal/config/config.go#L39-L44).
- `DATABASE_URL` is required when `STORE=postgres`. If connection or database migration fails at startup, the backend enters a degraded mode rather than crashing immediately.

## Client Variables

The data plane client example (`examples/client`) reads its runtime configuration independently:

| Variable | Default | Meaning |
|---|---|---|
| `CONTROL_PLANE_URL` | `http://localhost:8080` | Control Plane Backend URL polled by the client (repo://examples/client/main.go). |
| `POLL_INTERVAL` | `2s` | Cadence at which the client polls the control plane for flag updates. |
| `USER_KEY` | `demo-user` | User identifier used for rollout hash evaluations. |
| `FLAG_NAME` | (empty) | Optional single-flag filter restricting client evaluation to a specific flag. |

## Lifecycle and Flow

1. **Loading**: `config.Load()` is invoked at the start of `runServer()` in `cmd/flaggo/main.go` and `cmd/flaggo-web/main.go`.
2. **Configuration Struct**: Returns a `Config` struct containing timeout durations, port, log level, store type, and database URL.
3. **Application Setup**: Drives logger creation, storage initialization, timeout configuration on `http.Server`, and router wiring.

## Degraded Mode

When `STORE=postgres` is configured but `DATABASE_URL` is empty, or when database connection/migration initialization fails:
- The backend logs the initialization error using structured logging.
- Readiness is marked false while liveness `/healthz` remains operational.
- The HTTP server starts without flag routes; `/readyz` returns status `503 Service Unavailable`.

## Local Development Template

`.env.example` provides reference environment settings for local orchestration (repo://.env.example):
```dotenv
PORT=8080
LOG_LEVEL=info
DATABASE_URL=postgres://flaggo:flaggo@localhost:5432/flaggo?sslmode=disable
SHUTDOWN_TIMEOUT=10s
READ_TIMEOUT=15s
WRITE_TIMEOUT=15s
```
Developers copy this file to `.env` for local execution (which is ignored by Git).
