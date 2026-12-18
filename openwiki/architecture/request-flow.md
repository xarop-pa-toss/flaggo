---
type: architecture-flow
title: Request Flow
description: How an HTTP request travels from the browser through the frontend gateway reverse proxy into the backend, with middleware correlation.
tags: [architecture, http, proxy, request-flow]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-e689a4a46f2ebef989178800
    resource: repo://internal/http/router.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Request Flow

## Responsibility

Describe the end-to-end path of a management request (e.g., creating a feature flag via the dashboard) from the browser through the web gateway reverse proxy into the control plane backend, including middleware correlation, error handling, and health probes.

## End-to-End Request Flow Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Browser / Client
    participant Frontend as Frontend Gateway (flaggo-web)
    participant Backend as Control Plane Backend (flaggo)
    participant Store as Storage (Postgres / Memory)

    Browser->>Frontend: POST /api/flags
    Note over Frontend: Gateway Middleware:<br/>RequestID -> Recovery -> Logging -> Metrics
    Frontend->>Frontend: newProxy director matches /api/<br/>strips /api -> /flags<br/>injects X-Request-ID
    Frontend->>Backend: POST /flags (with X-Request-ID)
    Note over Backend: Backend Middleware:<br/>RequestID -> Recovery -> Logging -> Metrics
    Backend->>Store: Store.Create(flag)
    Store-->>Backend: Saved Flag
    Backend-->>Frontend: 201 Created (JSON)
    Note over Frontend: ModifyResponse drops backend X-Request-ID<br/>Gateway's own X-Request-ID remains on response
    Frontend-->>Browser: 201 Created (JSON)
```

## Path Breakdown

1. **Browser Request**: The browser or dashboard client sends an HTTP request, such as `POST /api/flags`, targeting the frontend gateway host port (typically port 8080 as configured in `cmd/flaggo-web/main.go`).
2. **Frontend Gateway Middleware Chain**: The frontend request handler processes the request through its middleware stack (`internal/web/server.go`):
   - `RequestID`: Ensures `X-Request-ID` exists on the request header and response, storing it in the request context.
   - `Recovery`: Catches any panics in subsequent handlers or proxies, returning an `500 Internal Server Error`.
   - `Logging`: Records structured access logs via `slog` with method, path, status, duration, remote address, and `request_id`.
   - `Metrics`: Observes request count and duration histograms grouped by method and path.
3. **Gateway Reverse Proxy (`newProxy`)**: 
   - The request multiplexer matches `/api/` prefix and routes it to `newProxy` (`internal/web/server.go`).
   - The proxy director function (`proxy.Director`) strips the `/api` prefix (transforming `/api/flags` into `/flags`) and propagates the gateway request ID via the `X-Request-ID` header.
4. **Backend Control Plane Processing**:
   - The request reaches the backend API (`cmd/flaggo/main.go` and `internal/http/router.go`), which runs its own identical middleware chain (`RequestID`, `Recovery`, `Logging`, `Metrics`).
   - The handler (`FlagsHandler`) decodes and validates the request, invokes the store (`Store.Create`), and returns the created resource as JSON.
5. **Response Propagation & Header Cleanup**:
   - The response flows back through the backend middleware (recording metrics and emitting backend access logs).
   - In the frontend proxy, `ModifyResponse` deletes the backend's copy of `X-Request-ID` to avoid duplicate header emission, as the gateway's response writer already sets the request ID.
6. **Browser Receipt**: The client receives the final JSON response containing the correlated request ID header.

## Health Probes and Readiness

- **`GET /healthz`**: Evaluated directly by the frontend gateway (`internal/web/server.go`) returning `{"status": "ok"}`.
- **`GET /readyz`**: The frontend gateway probes the backend's `/readyz` endpoint with a configured timeout (`ReadyTimeout`). If the backend is unreachable or not ready, the frontend responds with `503 Service Unavailable` (`internal/web/server.go`).

## Failure Behavior

- **Backend Unreachable**: The proxy `ErrorHandler` intercepts transmission errors, logs an error (`backend unreachable`), and returns `502 Bad Gateway` with `{"error":"control plane backend unreachable"}` (`internal/web/server.go`).
- **Handler Panic**: The `Recovery` middleware catches panics in either frontend or backend layers, logs the stack/panic details, and returns a `500 Internal Server Error` response rather than crashing the server.

## Related

- [Gateway](../frontend/gateway.md)
- [Control Plane API](../api/control-plane-api.md)
- [Middleware](../api/middleware.md)
