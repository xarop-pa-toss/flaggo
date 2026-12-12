---
type: "Reference"
title: "Environment Configuration"
description: "Comprehensive reference for environment variables and configuration settings across backend, frontend, and client components in Flaggo."
tags: ["configuration", "environment", "12-factor", "backend", "frontend", "client"]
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
  - id: openwiki-source-a8910515ddd14810ad43f5c1
    resource: repo://internal/config/config.go
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:07:23.791Z" }
---

# Environment Configuration

## Responsibility

`internal/config/config.go` loads all backend runtime configuration from
environment variables following 12-factor principles with sensible defaults [repo://internal/config/config.go#L1-L24]. The frontend service (`cmd/flaggo-web`) and example client (`examples/client`) read their own respective environment variables. No configuration files are used at runtime.

## Backend and Frontend Variables (`flaggo`, `flaggo-web`)

| Variable | Default | Meaning / Description |
|---|---|---|
| `PORT` | `8080` | Listen port for HTTP requests (backend API or frontend web server) [repo://internal/config/config.go#L30] |
| `LOG_LEVEL` | `info` | Logging verbosity level (`debug`, `info`, `warn`, `error`) [repo://internal/config/config.go#L31] |
| `STORE` | `postgres` | Backend storage engine (`postgres` or `memory`) [repo://internal/config/config.go#L32] |
| `DATABASE_URL` | *(empty)* | PostgreSQL connection string (required when `STORE=postgres`) [repo://internal/config/config.go#L33, repo://internal/config/config.go#L44-L48] |
| `SHUTDOWN_TIMEOUT` | `10s` | Graceful HTTP server shutdown budget [repo://internal/config/config.go#L34] |
| `READ_TIMEOUT` | `15s` | HTTP server read timeout [repo://internal/config/config.go#L35] |
| `WRITE_TIMEOUT` | `15s` | HTTP server write timeout [repo://internal/config/config.go#L36] |
| `BACKEND_URL` | `http://api:8080` | Backend API base URL used by the frontend web service (`cmd/flaggo-web`) [repo://cmd/flaggo-web/main.go#L55] |

Validation rules implemented in `config.Load()`:
- `PORT` must be non-empty [repo://internal/config/config.go#L39-L41].
- `STORE` must be either `postgres` or `memory` (case-insensitive) [repo://internal/config/config.go#L42-L47].
- `DATABASE_URL` is required when `STORE=postgres`.

## Client Variables (`examples/client`)

| Variable | Default | Meaning / Description |
|---|---|---|
| `CONTROL_PLANE_URL` | `http://localhost:8080` | Control plane backend base URL for polling flag definitions [repo://examples/client/main.go#L23] |
| `POLL_INTERVAL` | `2s` | Polling cadence interval [repo://examples/client/main.go#L24] |
| `USER_KEY` | `demo-user` | User key used for deterministic rollout hashing [repo://examples/client/main.go#L25] |
| `FLAG_NAME` | *(empty)* | Optional single-flag name filter for targeted polling [repo://examples/client/main.go#L26] |

## Lifecycle and Flow

`config.Load()` is called once during startup in `runServer()` (`cmd/flaggo/main.go` and `cmd/flaggo-web/main.go`). The resulting `Config` struct drives store selection, logger verbosity, HTTP server timeouts, and socket binding.

## Degraded Mode

If `STORE=postgres` but `DATABASE_URL` is empty, or if database connection and migration initialization fails during startup, the backend logs the error, sets readiness status to false, and starts in a degraded state without flag routes. Under this degraded condition:
- `/healthz` returns OK status.
- `/readyz` returns HTTP 503 Service Unavailable.

## Local Template

`.env.example` provides a template of environment variables for local development; copy it to `.env` (which is gitignored) before running local instances [repo://.env.example#L1-L7].

## Related

- [Lifecycle](../runtime/lifecycle.md)
- [Architecture Overview](../architecture/overview.md)
