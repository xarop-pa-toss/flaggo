---
type: operations-health
title: Health and Readiness
description: Operational probes, liveness and readiness endpoints, degraded mode, and gateway backend probing in Flaggo services.
tags: [health, readiness, liveness, operations, probes, monitoring]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-c8e2d7c958c5c83920da6a43
    resource: repo://cmd/flaggo/healthcheck.go
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-e3cb3b23134555f93bb85e79
    resource: repo://internal/http/health.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Health and Readiness

## Responsibility and Probes

Flaggo services distinguish **liveness** (`/healthz`) from **readiness** (`/readyz`) to support container orchestrators (such as Kubernetes probes or Docker Compose healthchecks), gateway routing decisions, and safe traffic draining during graceful shutdown.

- **`/healthz` (Liveness)**: Confirms that the HTTP server process is up and capable of handling local HTTP requests. It always returns `200 OK` (`{"status":"ok"}`) while the process runs.
- **`/readyz` (Readiness)**: Confirms that the service has established necessary dependencies (such as database connectivity and successful schema migrations) and is ready to accept client traffic. It returns `200 OK` (`{"status":"ready"}`) when ready, or `503 Service Unavailable` (`{"status":"not ready"}`) when unready.

## Backend Health Implementation (`internal/http/health.go`)

The control plane backend implements health handling via `HealthHandler`, which manages an atomic boolean (`atomic.Bool`) state for readiness:

```go
type HealthHandler struct {
	ready atomic.Bool
}
```

- **`NewHealthHandler()`**: Initializes a handler with readiness set to `true` by default [repo://internal/http/health.go#L11-L18].
- **`Healthz()`**: Responds immediately with HTTP 200 and a JSON payload `{"status":"ok"}` [repo://internal/http/health.go#L27-L29].
- **`Readyz()`**: Checks the atomic readiness flag. If false, returns HTTP 503 (`{"status":"not ready"}`); if true, returns HTTP 200 (`{"status":"ready"}`) [repo://internal/http/health.go#L31-L38].
- **`SetReady(v bool)` / `IsReady()`**: Allows updating or querying readiness state programmatically [repo://internal/http/health.go#L20-L24].

## Degraded Mode

When the backend starts up with `STORE=postgres` but cannot connect to PostgreSQL or execute schema migrations (`st.Migrate`), Flaggo runs in a **degraded mode**:
1. The server logs the database failure or missing `DATABASE_URL` [repo://cmd/flaggo/main.go#L68-L84].
2. `health.SetReady(false)` is invoked, marking `/readyz` as `503 Service Unavailable` [repo://cmd/flaggo/main.go#L68-L84].
3. `/healthz` remains `200 OK`, allowing the process to stay alive for diagnosis and log inspection without serving uninitialized traffic or registering flag management routes.

## Frontend Gateway Probing (`internal/web/server.go`)

The frontend gateway aggregates requests and proxies API traffic to the backend control plane. It exposes its own health and readiness endpoints:
- **`/healthz`**: Returns `200 OK` directly [repo://internal/web/server.go#L58-L60].
- **`/readyz`**: Probes the backend control plane API's `/readyz` endpoint with a bounded timeout (`ReadyTimeout`, defaulting to 2 seconds) [repo://internal/web/server.go#L61-L71, repo://internal/web/server.go#L49-L51]. If the backend returns a non-200 status or is unreachable via reverse proxy targets, the gateway returns HTTP 503 (`{"status":"not ready"}`) [repo://internal/web/server.go#L61-L71].

## Self-Containerized Healthcheck CLI Commands

Both `flaggo` and `flaggo-web` include a built-in `healthcheck` subcommand (`runHealthcheck`) [repo://cmd/flaggo/healthcheck.go#L20-L44, repo://cmd/flaggo-web/healthcheck.go#L20-L43]. This allows distroless or scratch container images (which lack shell binaries, `curl`, or `wget`) to perform container health checks directly:
```go
HEALTHCHECK CMD ["/flaggo", "healthcheck"]
```
The command queries `http://127.0.0.1:$PORT/healthz` (overridable via `HEALTHCHECK_URL`) with a 2-second timeout and exits with `0` on success or `1` on failure [repo://cmd/flaggo/healthcheck.go#L10-L44].

## Lifecycle Integration and Traffic Draining

During graceful shutdown (upon receiving `SIGINT` or `SIGTERM` signals):
1. `main.go` immediately invokes `health.SetReady(false)` [repo://cmd/flaggo/main.go#L119-L121].
2. Subsequent readiness probes from orchestrators or the gateway immediately fail with 503, removing the instance from load balancers before connections are severed.
3. The server shuts down gracefully within `ShutdownTimeout`, followed by closing underlying storage connections (`st.Close()`) [repo://cmd/flaggo/main.go#L122-L127].

## Related

- [Lifecycle](../runtime/lifecycle.md)
- [Gateway](../frontend/gateway.md)
- [Storage Layer](../storage/storage-layer.md)
