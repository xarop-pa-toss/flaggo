---
type: frontend-gateway
title: Frontend Gateway
description: Documentation of the web dashboard and API gateway proxy.
tags: [frontend, gateway, proxy, dashboard]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Frontend Gateway

## Responsibility and Architecture

`internal/web` implements the Flaggo Control Plane Frontend, combining:
1. An embedded management dashboard (`ui/` static assets).
2. An API gateway proxy that reverse-proxies `/api/*` requests to the Control Plane Backend.

As documented in repo://internal/web/server.go, Flaggo maintains a clean 4-application architecture (frontend, api, client, database). Only the frontend service publishes a host-published port (configured via `PORT` or default settings in repo://cmd/flaggo-web/main.go). All internal backend traffic—including proxied API calls—stays confined within the private container network.

```mermaid
graph TD
    Browser[Web Browser / User] -->|HTTP /: port 8080| Gateway[Frontend Gateway / internal/web]
    Gateway -->|Embedded uiFS| Static[Static Assets /static/*]
    Gateway -->|Reverse Proxy /api/*| Backend[Control Plane Backend API]
    Gateway -->|Probe /readyz| Backend
    Gateway -->|Metrics /metrics| Prometheus[Prometheus Scraper]
```

## Handler Routing and Middleware Stack

`web.NewHandler(Deps)` constructs an HTTP handler mux with the following route registrations and middleware chain (repo://internal/web/server.go):

| Route / Pattern | Handler Target | Description |
| :--- | :--- | :--- |
| `GET /api/` | Reverse Proxy | Forwards requests to the backend API with path rewriting and correlation headers. |
| `GET /static/` | Embedded FileServer | Serves static assets (`ui/index.html`, `ui/app.js`, `ui/style.css`) embedded via `//go:embed ui`. |
| `GET /healthz` | Liveness check | Always returns HTTP 200 OK with `{"status": "ok"}`. |
| `GET /readyz` | Readiness probe | Probes the backend `/readyz` endpoint with a bounded timeout (`ReadyTimeout`, default 2s). Returns 200 OK if ready or 503 Service Unavailable if the backend is unreachable or not ready. |
| `GET /metrics` | Prometheus metrics | Exposes standard Prometheus metrics via `observability.Handler()`. |
| `/` | Dashboard index | Serves `ui/index.html` with no-store caching headers for the single-page management dashboard. |

### Middleware Execution Order

Requests passing through the frontend gateway traverse a standard observability and safety middleware stack (repo://internal/web/server.go):
1. **Request ID (`middleware.RequestID`)**: Injects or extracts an `X-Request-ID` header to correlate client requests across frontend logs and backend traces.
2. **Recovery (`middleware.Recovery`)**: Recovers from panics, logs the stack trace, and returns a 500 error.
3. **Logging (`middleware.Logging`)**: Structured logging via `slog` recording HTTP method, path, status, latency, and request ID.
4. **Metrics (`middleware.Metrics`)**: Records Prometheus request duration and status code counters.

## API Gateway Reverse Proxy

The reverse proxy (`newProxy` in repo://internal/web/server.go) uses `httputil.NewSingleHostReverseProxy` configured with custom Director, ErrorHandler, and ModifyResponse hooks:

- **Director**: Strips the `/api` prefix from the request path and raw path so that `/api/flags` on the gateway becomes `/flags` on the backend API. It also injects the request ID retrieved from context into the `X-Request-ID` header.
- **ErrorHandler**: Catches connectivity failures to the backend, logging an error and returning HTTP 502 Bad Gateway (`{"error": "control plane backend unreachable"}`).
- **ModifyResponse**: Removes the backend's echoed `X-Request-ID` header from the response to prevent duplicate headers since the gateway already sets it.

## Single-Binary Embedding and Shipping

The entire dashboard (`ui/index.html`, `ui/app.js`, `ui/style.css`) is embedded into the Go binary at compile time using Go's `//go:embed ui` directive (`internal/web/server.go`). This eliminates runtime dependency on external static asset directories, `node_modules`, or complex asset build pipelines, allowing `flaggo-web` to ship as a single static binary.

## Related Pages

- [Control Plane API](../api/control-plane-api.md)
- [Architecture Overview](../architecture/overview.md)
