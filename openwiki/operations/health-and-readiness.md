---
type: operations-health
title: Health and Readiness
description: Liveness and readiness endpoints, container healthcheck CLI commands, degraded mode, and gateway backend probing for Flaggo services.
tags: [health, readiness, liveness, operations, probes, healthcheck]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-e3cb3b23134555f93bb85e79
    resource: repo://internal/http/health.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Health and Readiness

## Responsibility

Flaggo separates **liveness** (`/healthz`, confirming the process is up and able to respond to HTTP requests) from **readiness** (`/readyz`, confirming the service is fully initialized, connected to required storage, and capable of serving traffic).

These endpoints are used by orchestrators (Kubernetes liveness and readiness probes, Docker / Compose healthchecks), embedded CLI healthchecks for minimal container images, and the frontend gateway when gating traffic to the backend API service.

## Endpoints and Handlers

Both backend (`flaggo`) and frontend (`flaggo-web`) services expose standard endpoints via `httpx.HealthHandler` (`repo://internal/http/health.go`):

- **`/healthz` (Liveness)**: Always returns HTTP 200 OK with `{"status":"ok"}`. It indicates that the web server is running and processing HTTP requests. It intentionally does not depend on downstream storage availability so that wedged or partitioned database connections do not trigger unnecessary container restarts by orchestrator liveness probes.
- **`/readyz` (Readiness)**: Returns HTTP 200 OK with `{"status":"ready"}` when the service is fully operational. If the service is unready, it returns HTTP 503 Service Unavailable with `{"status":"not ready"}`.

### State and Toggling (`HealthHandler`)

`HealthHandler` (`repo://internal/http/health.go`) maintains an atomic boolean (`atomic.Bool`) readiness state initialized to `true`:
- `NewHealthHandler()` initializes the handler with readiness set to `true`.
- `SetReady(bool)` allows startup sequences, connection initializers, and shutdown hooks to dynamically toggle readiness.
- `IsReady()` reports the current readiness state.

```mermaid
sequenceDiagram
    participant Orchestrator as Orchestrator / Gateway
    participant Handler as HealthHandler
    participant DB as Postgres Storage

    Orchestrator->>Handler: GET /healthz
    Handler-->>Orchestrator: 200 OK {"status":"ok"}

    Orchestrator->>Handler: GET /readyz
    alt Storage Connected & Initialized
        Handler-->>Orchestrator: 200 OK {"status":"ready"}
    else Unready / Shutting Down
        Handler-->>Orchestrator: 503 Service Unavailable {"status":"not ready"}
    end
```

## Container Healthcheck CLI (`cmd/flaggo/healthcheck.go`)

To support minimal or distroless container bases (such as `scratch` or stripped-down images) where traditional shell utilities (`curl`, `wget`, `/bin/sh`) are absent, both `flaggo` and `flaggo-web` include built-in healthcheck command handlers (`repo://cmd/flaggo/healthcheck.go` and `repo://cmd/flaggo-web/healthcheck.go`):

```go
HEALTHCHECK CMD ["/flaggo", "healthcheck"]
```

### Execution Flow

1. The subcommand reads the target URL from the `HEALTHCHECK_URL` environment variable. If unset, it defaults to:
   `http://127.0.0.1:$PORT/healthz` (where `$PORT` defaults to `8080`).
2. It constructs an HTTP GET client with a fixed 2-second timeout (`healthcheckTimeout`) to ensure wedged containers fail fast instead of hanging orchestrator checks.
3. If the request succeeds and returns `200 OK`, it exits with `0` (healthy). Otherwise, it prints an error to `stderr` and exits with `1` (unhealthy).

## Degraded Mode

When critical backend dependencies such as PostgreSQL are unavailable or schema migrations fail during startup:
- The backend process remains running rather than terminating immediately.
- `/healthz` continues to return HTTP 200 OK (liveness).
- `/readyz` returns HTTP 503 Service Unavailable, preventing traffic routing.
- Flag administration and evaluation routes are omitted from the router.

This degraded lifecycle state enables operators to inspect logs, run diagnostics, or debug connectivity issues without the container entering a rapid crash-loop restart cycle.

## Frontend Gateway Integration

The frontend gateway (`flaggo-web`) acts as a reverse proxy while managing its own health semantics (`repo://internal/web/server_test.go`):

- **Gateway `/healthz`**: Returns HTTP 200 OK independently.
- **Gateway `/readyz`**: Probes the backend service's `/readyz` endpoint with a bounded timeout (`ReadyTimeout`, default 2s). If the backend is unreachable or returns non-200, the gateway returns HTTP 503.
- **Proxy Failures**: If backend requests fail during normal proxy operations, the gateway returns HTTP 502 Bad Gateway.

## Lifecycle and Drain Integration

During graceful shutdown (triggered by OS signals in `main.go`):
1. `health.SetReady(false)` is invoked immediately.
2. In-flight readiness probes from orchestrators and gateways immediately receive HTTP 503, draining incoming connections before the HTTP listener is closed.
3. The server then drains active connections and exits cleanly.

## Related

- [Lifecycle](../runtime/lifecycle.md)
- [Gateway](../frontend/gateway.md)
- [Storage Layer](../storage/storage-layer.md)
