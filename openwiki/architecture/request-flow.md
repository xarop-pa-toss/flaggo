---
type: architecture-flow
title: Request Flow
description: How an HTTP request travels from the browser through the frontend gateway reverse proxy into the backend, with middleware correlation.
tags: [architecture, http, proxy, request-flow]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Request Flow

## Responsibility

Describe the end-to-end path of a management request (e.g. a dashboard click or API call that interacts with feature flags) from the browser through the frontend gateway reverse proxy into the control plane backend and database, ensuring traceable logs, metrics, and correlation across services.

## Architecture Overview

Flaggo separates concerns between the **frontend gateway** (`internal/web/server.go`) and the **control plane backend** (`internal/http/router.go`). Only the frontend service is exposed on a host port (default 8080), isolating internal backend traffic onto a private network.

```mermaid
sequenceDiagram
    participant Browser
    participant Gateway as Frontend Gateway<br/>(internal/web/server.go)
    participant Backend as Control Plane Backend<br/>(internal/http/router.go)
    participant DB as Database

    Browser->>Gateway: POST /api/flags (with optional X-Request-ID)
    Note over Gateway: 1. RequestID middleware generates/extracts ID<br/>2. Recovery, Logging, Metrics middleware applied<br/>3. /api/ matched by reverse proxy
    Gateway->>Backend: POST /flags (strips /api, sets X-Request-ID)
    Note over Backend: 1. RequestID middleware<br/>2. Recovery, Logging, Metrics middleware<br/>3. FlagsHandler.Create executes
    Backend->>DB: Store.Create & re-read row
    DB-->>Backend: Result
    Backend-->>Gateway: JSON response (echoes X-Request-ID)
    Note over Gateway: ModifyResponse strips backend's duplicate X-Request-ID
    Gateway-->>Browser: JSON response (gateway's X-Request-ID on header)
```

## Request Lifecycle Path

1. **Browser Request**: The client sends an HTTP request (e.g., `POST /api/flags`) to the frontend gateway.
2. **Frontend Gateway Middleware Chain**:
<!-- openwiki: broken internal link [../internal/http/middleware/middleware.go] file "../internal/http/middleware/middleware.go" does not exist. Fix the href or restore the target, then delete this comment. -->
   - [`RequestID`](../internal/http/middleware/middleware.go): Checks for an incoming `X-Request-ID` header; if absent, generates a random hex request ID. Sets it on the response writer and embeds it in the request context.
<!-- openwiki: broken internal link [../internal/http/middleware/middleware.go] file "../internal/http/middleware/middleware.go" does not exist. Fix the href or restore the target, then delete this comment. -->
   - [`Recovery`](../internal/http/middleware/middleware.go): Defers panic recovery, logging any panic with the request ID and path, and returning `500 Internal Server Error`.
<!-- openwiki: broken internal link [../internal/http/middleware/middleware.go] file "../internal/http/middleware/middleware.go" does not exist. Fix the href or restore the target, then delete this comment. -->
   - [`Logging`](../internal/http/middleware/middleware.go): Records start time, delegates request execution via a custom `responseWriter` wrapper to capture status codes, and logs request completion via `slog` (including method, path, status, duration, request ID, and remote address).
<!-- openwiki: broken internal link [../internal/http/middleware/middleware.go] file "../internal/http/middleware/middleware.go" does not exist. Fix the href or restore the target, then delete this comment. -->
   - [`Metrics`](../internal/http/middleware/middleware.go): Observes request duration and increments Prometheus request counters with method, path, and status text labels.
3. **Reverse Proxy Direction (`/api/`)**:
   - The frontend ServeMux matches `/api/` to `newProxy` (`internal/web/server.go`), which uses `httputil.NewSingleHostReverseProxy`.
   - The proxy director strips the `/api` prefix (rewriting `/api/flags` to `/flags`), and propagates the context request ID via the `X-Request-ID` header to the backend.
4. **Control Plane Backend Middleware Chain**:
   - The request hits the backend router (`internal/http/router.go`), traversing its own identical middleware stack (`RequestID`, `Recovery`, `Logging`, `Metrics`).
   - The backend handler (`FlagsHandler.Create`) decodes and validates the payload, calls `Store.Create`, re-reads the row, and returns a JSON response.
5. **Response Return & Header Cleanup**:
   - The response flows back through the backend middleware (recording Prometheus metrics and emitting the backend access log).
   - The proxy's `ModifyResponse` callback deletes the backend's echoed `X-Request-ID` header to prevent duplicate headers, since the gateway's own response already carries the canonical request ID.
6. **Browser Completion**: The browser receives the JSON response alongside the `X-Request-ID` header.

## Correlation

A single `X-Request-ID` ties together:
- The gateway access log
- The backend access log
- Backend error logs (in case of failures)
- Prometheus scrape metrics labeled by path and method

This enables end-to-end traceability of dashboard clicks and control plane operations across service boundaries.

## Failure Behavior & Health Probes

- **Backend Unreachable**: If the backend is down, the proxy `ErrorHandler` logs the error and returns a `502 Bad Gateway` response with `{"error":"control plane backend unreachable"}` (`internal/web/server.go`).
- **Backend Readiness**: The frontend `/readyz` endpoint probes the backend `/readyz` endpoint with a bounded timeout (`ReadyTimeout`), returning `503 Service Unavailable` with diagnostic reason JSON if the backend is unready.
- **Panic Recovery**: Any unhandled panic in handlers triggers the `Recovery` middleware, emitting an error log with the request ID and returning `500 Internal Server Error`.

## Related

- [Control Plane API](../api/control-plane-api.md)
- [Overview](overview.md)
