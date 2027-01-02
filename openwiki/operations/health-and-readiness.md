---
type: operations-health
title: Health and Readiness
description: Liveness and readiness endpoints, degraded mode, container healthchecks, and gateway backend probing for Flaggo services.
tags: [health, readiness, liveness, operations, probes, gateway]
sources:
  - id: openwiki-source-f248dec226b60c5e990c20b1
    resource: repo://cmd/flaggo-web/healthcheck.go
  - id: openwiki-source-c8e2d7c958c5c83920da6a43
    resource: repo://cmd/flaggo/healthcheck.go
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-e3cb3b23134555f93bb85e79
    resource: repo://internal/http/health.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Health and Readiness

## Responsibility

Flaggo services distinguish liveness (`/healthz`, confirming the process is up and responsive) from readiness (`/readyz`, confirming the service can successfully handle traffic and dependencies are connected). These endpoints serve orchestrators (Kubernetes probes, Docker/Compose healthchecks), internal tooling (`flaggo healthcheck`), and the frontend gateway when gating traffic to the control plane backend.

```mermaid
sequenceDiagram
    participant Orchestrator / Gateway
    participant Server (/healthz /readyz)
    participant HealthHandler (atomic.Bool ready)

    Orchestrator->>Server: GET /healthz
    Server-->>Orchestrator: 200 OK {"status":"ok"}

    Orchestrator->>Server: GET /readyz
    Server->>HealthHandler: IsReady()
    alt Ready
        HealthHandler-->>Server: true
        Server-->>Orchestrator: 200 OK {"status":"ready"}
    else Degraded / Unready / Shutting Down
        HealthHandler-->>Server: false
        Server-->>Orchestrator: 503 Service Unavailable {"status":"not ready"}
    end
```

## Control Plane Backend (`internal/http/health.go`)

The backend exposes health and readiness via `httpx.HealthHandler`:

- **`/healthz`**: Always responds with `200 OK` and `{"status": "ok"}` as long as the HTTP listener is running.
- **`/readyz`**: Checks an atomic boolean state (`atomic.Bool`). When true, returns `200 OK` with `{"status": "ready"}`. When false, returns `503 Service Unavailable` with `{"status": "not ready"}`.

Management of the readiness state occurs in `cmd/flaggo/main.go`:
- Upon startup, if the store is configured as `postgres` but `DATABASE_URL` is missing or connection/migration fails, the backend enters **degraded mode**.
- In degraded mode, `health.SetReady(false)` is invoked so readiness probes fail (`503`), while the HTTP server remains up (`/healthz` returns `200`) and operational logs record the failure. This permits operators and automated diagnostics to inspect the container without dropping unhandled traffic into half-initialized handlers.
- For in-memory storage (`memory`), readiness is set to true immediately.

## Frontend Gateway & Dashboard (`internal/web/server.go`)

The frontend gateway (`flaggo-web`) fronts the control plane backend and exposes its own health and readiness probes:

- **`/healthz`**: Always returns `200 OK` (`{"status": "ok"}`).
- **`/readyz`**: Probes the backend control plane URL (`/readyz`) using a bounded timeout (`ReadyTimeout`, defaulting to `2s`). If the backend returns non-200 or is unreachable, the gateway returns `503 Service Unavailable` along with diagnostic details.

## Container Healthchecks & CLI (`cmd/flaggo/healthcheck.go`)

Both `flaggo` and `flaggo-web` include a built-in `healthcheck` subcommand designed for container environments (such as Docker or distroless images without `curl` or `wget`):

```go
HEALTHCHECK CMD ["/flaggo", "healthcheck"]
```

The CLI command sends an HTTP GET request to `http://127.0.0.1:$PORT/healthz` (overridable via `HEALTHCHECK_URL`), bounded by a `2s` timeout (`healthcheckTimeout`), returning exit code `0` on success (`200 OK`) and `1` on failure or timeout.

## Lifecycle Integration & Shutdown

During graceful shutdown triggered by `SIGINT` or `SIGTERM` signals in `cmd/flaggo/main.go`:
1. `health.SetReady(false)` is invoked first.
2. In-flight readiness probes immediately fail (`503`), signaling orchestrators and load balancers to drain traffic away from the terminating instance.
3. `srv.Shutdown(ctx)` is called with a configurable shutdown timeout (`ShutdownTimeout`), allowing active requests to complete before closing the database store and exiting.

## Related

- [Gateway](../frontend/gateway.md)
- [Architecture Overview](../architecture/overview.md)
