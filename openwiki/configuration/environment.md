---
type: "Reference"
title: "Configuration and Environment"
description: "Reference for environment variables, configuration loading, and default settings across backend, client, and frontend components."
tags: ["configuration", "environment", "12-factor", "settings"]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-4cae579004db10634e547e3a
    resource: repo://cmd/flaggo-web/main.go
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-a8910515ddd14810ad43f5c1
    resource: repo://internal/config/config.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Configuration and Environment

## Responsibility

`internal/config/config.go` loads all backend runtime configuration from environment variables following 12-factor principles. Separate client and frontend components read their own environment variables directly or through dedicated loading routines. No configuration files are used at runtime for core services, though `.env.example` provides a template for local development.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Parse error on line 2: ...les] ->|config.Load()| Server[Backend S Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS' -->
```text
graph TD
    Env[Environment Variables] -->|config.Load()| Server[Backend Server / cmd/flaggo]
    Env -->|envOr / durOr| Client[Example Client / examples/client]
    Env -->|envOr| Web[Frontend Web / cmd/flaggo-web]
    
    subgraph Backend Config
        Server --> Port[PORT: 8080]
        Server --> LogLevel[LOG_LEVEL: info]
        Server --> Store[STORE: postgres / memory]
        Server --> DB[DATABASE_URL]
        Server --> Timeouts[Timeouts: Shutdown, Read, Write]
    end
```

## Backend Environment Variables

The backend configuration is defined in `internal/config/config.go` and loaded during server startup (`cmd/flaggo/main.go`).

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8080` | Port on which the HTTP server listens. Must be non-empty. |
| `LOG_LEVEL` | `info` | Minimum log severity level (`debug`, `info`, `warn`, `error`). Case-insensitive. |
| `STORE` | `postgres` | Persistence backing store implementation (`postgres` or `memory`). Case-insensitive. |
| `DATABASE_URL` | *(empty)* | PostgreSQL connection string (required when `STORE=postgres`). |
| `SHUTDOWN_TIMEOUT` | `10s` | Graceful shutdown timeout budget for active HTTP connections. |
| `READ_TIMEOUT` | `15s` | Maximum duration for reading the entire request, including the body. |
| `WRITE_TIMEOUT` | `15s` | Maximum duration before timing out writes of the response. |

### Validation and Duration Parsing

- **Port validation**: `PORT` must not be empty.
- **Store validation**: `STORE` must be either `postgres` or `memory`.
- **Database URL**: Required when `STORE=postgres`. If empty or connection/migration fails during backend startup, the backend enters a degraded mode where health checks pass (`/healthz`) but readiness returns 503 (`/readyz`) and feature flag routes are disabled.
- **Duration parsing**: Timeout variables (`SHUTDOWN_TIMEOUT`, `READ_TIMEOUT`, `WRITE_TIMEOUT`, and client poll intervals) are parsed using `time.ParseDuration`. If parsing fails (such as providing a bare integer), they fall back to interpreting the value as whole seconds.

## Client and Frontend Environment Variables

Standalone components and companion applications configure their connection parameters and runtime behaviors through separate environment variables:

### Example Client (`examples/client`)

| Variable | Default | Meaning |
|---|---|---|
| `CONTROL_PLANE_URL` | `http://localhost:8080` | Base URL of the backend API for polling flag evaluations. |
| `POLL_INTERVAL` | `2s` | Cadence at which the client polls the control plane for flag updates. |
| `USER_KEY` | `demo-user` | User identifier used for consistent percentage rollout hashing during local evaluation. |
| `FLAG_NAME` | *(empty)* | Optional single-flag name filter to restrict output to a specific feature flag. |

### Frontend Web Dashboard (`cmd/flaggo-web`)

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `8080` | Port on which the dashboard HTTP server listens. |
| `BACKEND_URL` | `http://api:8080` | Upstream backend API URL invoked by the frontend proxy/handler. |
| `LOG_LEVEL` | `info` | Logging level for the frontend service. |

## Local Development Template

Developers can copy the provided `.env.example` file to `.env` in the repository root for local execution. `.env` is gitignored to prevent leaking credentials or environment-specific configurations.

```dotenv
PORT=8080
LOG_LEVEL=info
DATABASE_URL=postgres://flaggo:flaggo@localhost:5432/flaggo?sslmode=disable
SHUTDOWN_TIMEOUT=10s
READ_TIMEOUT=15s
WRITE_TIMEOUT=15s
```

## Related

- [Containerization](../build/containerization.md)
- [Health and Readiness](../operations/health-and-readiness.md)
- [Lifecycle](../runtime/lifecycle.md)
- [Architecture Overview](../architecture/overview.md)
