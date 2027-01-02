---
type: frontend-gateway
title: Frontend Gateway
description: Embedded dashboard and reverse proxy that fronts the control plane backend, with readiness probing and single-binary shipping.
tags: [frontend, gateway, proxy, dashboard]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Frontend Gateway

## Overview and Responsibilities

`internal/web` implements the Flaggo Control Plane Frontend (command entrypoint `cmd/flaggo-web`, see repo://cmd/flaggo-web/main.go). It serves as:
1. **Management Dashboard**: Delivers the static single-page dashboard shell and assets.
2. **API Gateway**: Reverse-proxies `/api/*` requests to the control plane backend API.
3. **Observability and Health Hub**: Exposes liveness (`/healthz`), readiness (`/readyz`), Prometheus metrics (`/metrics`), and standard middleware logging and request correlation.

It is the sole Flaggo component required to publish a host port. By placing the frontend gateway in front of the backend, all backend traffic (including internal `/api` paths) remains confined to the private container network.

```mermaid
sequenceDiagram
    participant Browser as Browser / Client
    participant Gateway as Frontend Gateway (:port)
    participant Backend as Control Plane Backend (:8080)

    Browser->>Gateway: GET /api/flags
    Note over Gateway: Director strips /api prefix<br/>Propagates X-Request-ID
    Gateway->>Backend: GET /flags
    Backend-->>Gateway: Response
    Note over Gateway: Drops backend X-Request-ID<br/>Returns to client
    Gateway-->>Browser: Response /api/flags
```

## Handler Construction and Routing

`NewHandler(Deps)` constructs the HTTP handler mux and wraps it in the shared middleware chain (repo://internal/web/server.go#L36-L77):

- **`/api/`**: Forwarded via reverse proxy to the configured backend URL with path rewriting.
- **`GET /static/`**: Serves embedded static dashboard assets from the `ui/` directory.
- **`GET /healthz`**: Liveness probe returning `{"status": "ok"}` with HTTP 200.
- **`GET /readyz`**: Readiness probe that actively queries the backend readiness endpoint.
- **`GET /metrics`**: Prometheus metrics scrape handler.
- **`/`**: Serves the dashboard HTML shell (`index.html`) with `Cache-Control: no-store`.

### Middleware Chain

The routing handler is wrapped by standard middleware in order (repo://internal/web/server.go#L70-L76):
1. **Request ID**: Ensures every incoming request receives an `X-Request-ID` correlation identifier.
2. **Recovery**: Catches panics, logs them with stack context, and returns a 500 error.
3. **Logging**: Structured request/response logging via `slog`.
4. **Metrics**: Records HTTP request duration and status codes in Prometheus metrics.

## Reverse Proxy Mechanisms

`newProxy` uses `httputil.NewSingleHostReverseProxy` to route `/api/*` traffic to the backend (repo://internal/web/server.go#L80-L113):
- **Director**: Strips the `/api` prefix from both `URL.Path` and `URL.RawPath`, and injects the request context's correlation ID into the `X-Request-ID` header so backend logs and metrics correlate directly with dashboard user actions.
- **Error Handler**: Logs backend unreachable errors and returns HTTP 502 (`Bad Gateway`) with a JSON error payload (`{"error": "control plane backend unreachable"}`).
- **Response Modification**: Deletes the backend's echoed `X-Request-ID` response header to prevent duplicate header emissions since the gateway already sets the request ID on the response.

## Readiness Probing

The gateway's `/readyz` endpoint performs an active health check against the backend service (repo://internal/web/server.go#L50-L65, repo://internal/web/server.go#L143-L159):
- **Probe execution**: Issues an HTTP GET request to `<BackendURL>/readyz` using a bounded timeout (defaulting to 2 seconds if unset).
- **Status evaluation**: Returns HTTP 200 with `{"status": "ready"}` only when the backend responds with HTTP 200. Otherwise, responds with HTTP 503 (`Service Unavailable`) and details the failure reason.

## Single-Binary Distribution

The management dashboard UI assets are embedded into the Go binary at compile time via `//go:embed ui` (repo://internal/web/server.go#L29-L30). This allows the frontend service to ship as a single static binary requiring no external `node_modules`, asset compilation pipelines, or container base image patching for frontend assets.

## Related

- [Overview](../architecture/overview.md)
- [Health and Readiness](../operations/health-and-readiness.md)
