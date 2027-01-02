---
type: "Reference"
title: "Environment Configuration"
description: "Reference guide for backend and client environment variables, default values, parsing rules, and 12-factor configuration handling."
tags: ["configuration", "environment", "12-factor", "backend", "client"]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-a8910515ddd14810ad43f5c1
    resource: repo://internal/config/config.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Environment Configuration

## Responsibility

`internal/config/config.go` loads all backend runtime configuration from environment variables following 12-factor app principles [repo://internal/config/config.go#L1-L7]. The client (`examples/client`) and other distributed components read their respective subset of environment variables directly. No configuration files are required for core runtime operation.

## Backend Variables

The backend configuration loader parses the following environment variables upon server start [repo://internal/config/config.go#L23-L36]:

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `PORT` | `8080` | HTTP listen port for the backend server [repo://internal/config/config.go#L25] |
| `LOG_LEVEL` | `info` | Logging level (`debug`, `info`, `warn`, `error`) [repo://internal/config/config.go#L26] |
| `STORE` | `postgres` | Storage backend selection (`postgres` or `memory`) [repo://internal/config/config.go#L27] |
| `DATABASE_URL` | *(empty)* | PostgreSQL connection string (required when `STORE=postgres`) [repo://internal/config/config.go#L28] |
| `SHUTDOWN_TIMEOUT` | `10s` | Graceful shutdown budget for HTTP servers [repo://internal/config/config.go#L29] |
| `READ_TIMEOUT` | `15s` | HTTP server read timeout [repo://internal/config/config.go#L30] |
| `WRITE_TIMEOUT` | `15s` | HTTP server write timeout [repo://internal/config/config.go#L31] |

### Validation Rules

`config.Load()` enforces the following validation checks [repo://internal/config/config.go#L37-L46]:
- `PORT` must not be empty.
- `STORE` must be either `postgres` or `memory` (case-insensitive).
- Duration variables (`SHUTDOWN_TIMEOUT`, `READ_TIMEOUT`, `WRITE_TIMEOUT`, and client `POLL_INTERVAL`) support standard Go duration syntax (e.g., `10s`, `1m`) as well as bare integer numbers interpreted as seconds.

## Client Variables

The example client (`examples/client/main.go`) and data plane components read a separate set of configuration environment variables:

| Variable | Default | Meaning |
| :--- | :--- | :--- |
| `CONTROL_PLANE_URL` | `http://localhost:8080` | Base URL of the backend control plane API [repo://examples/client/main.go#L23] |
| `POLL_INTERVAL` | `2s` | Cadence for polling flag definitions [repo://examples/client/main.go#L24] |
| `USER_KEY` | `demo-user` | User identifier used for deterministic rollout hash evaluation [repo://examples/client/main.go#L25] |
| `FLAG_NAME` | *(empty)* | Optional single-flag filter restricting client evaluation [repo://examples/client/main.go#L26] |

## Lifecycle Flow

1. `config.Load()` is invoked exactly once during server startup in `runServer()` (`cmd/flaggo/main.go`).
2. The returned `Config` struct governs storage provider instantiation, structured logger verbosity, HTTP server timeouts, and router setup.
3. For containerized deployments, `.env.example` provides a template that can be copied to `.env` locally or injected via orchestrators (such as Docker Compose) [repo://compose.yaml#L46].

## Degraded Mode & Health Semantics

If `STORE=postgres` but `DATABASE_URL` is omitted or connection/migration fails during startup:
- The backend logs the initialization error.
- Readiness status is set to `false`.
- The server starts successfully without flag routes mounted.
- `/healthz` remains operational (`200 OK`), while `/readyz` returns `503 Service Unavailable`.

## Related

- [Runtime Lifecycle](../runtime/lifecycle.md)
- [Storage Layer](../storage/storage-layer.md)
- [Architecture Overview](../architecture/overview.md)
