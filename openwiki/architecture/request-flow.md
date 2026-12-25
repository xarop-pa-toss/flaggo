---
type: architecture-flow
title: Request Flow
description: How an HTTP request travels from the browser through the frontend gateway reverse proxy into the backend, with middleware correlation.
tags: [architecture, http, proxy, request-flow]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-e689a4a46f2ebef989178800
    resource: repo://internal/http/router.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Request Flow

## Responsibility

Describe the end-to-end path of a management request (e.g. a dashboard click that
creates a flag) from the browser to the database and back, so a reader can
correlate logs and metrics across the frontend and backend services.

## Architecture and Gateway Routing

Flaggo separates the user-facing management dashboard and API gateway frontend (`repo://internal/web/server.go`) from the control plane backend API (`repo://internal/http/router.go` and `repo://internal/http/flags.go`). Only the frontend binds to an external host port (default 8080), confining internal API calls to the private network between frontend and backend containers.

When a client browser or management UI performs an API request, it targets `/api/...` on the frontend gateway. The frontend request multiplexer routes `/api/` requests to a reverse proxy created by `newProxy` (`repo://internal/web/server.go#L60-L105`).

## Request Lifecycle Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Browser / Dashboard
    participant FE as Frontend Gateway (web.NewHandler)
    participant BE as Backend Router (httpx.NewRouter)
    participant Store as Store / Database

    Browser->>FE: POST /api/flags (with X-Request-ID or generated)
    Note over FE: Frontend middleware assigns Request-ID if missing
    FE->>BE: POST /flags (X-Request-ID propagated)
    Note over BE: Backend middleware (RequestID -> Recovery -> Logging -> Metrics)
    BE->>Store: Store.Create(ctx, flag)
    Store-->>BE: Success / Conflict / Error
    BE-->>FE: HTTP 201 Created (JSON Flag) + X-Request-ID
    Note over FE: Proxy strips backend X-Request-ID copy
    FE-->>Browser: HTTP 201 Created (JSON Flag)
```

## Step-by-Step Request Flow

1. **Client Initiation**: The browser sends an HTTP request (e.g., `POST /api/flags`) to the frontend gateway at port 8080.
2. **Frontend Middleware Chain**: The frontend request passes through its middleware stack (`repo://internal/web/server.go#L62-L66`):
   - **`RequestID`**: Ensures an `X-Request-ID` header exists (generating a hex-encoded random ID via `crypto/rand` if absent) and injects it into request context (`repo://internal/http/middleware/middleware.go#L18-L30`).
   - **`Recovery`**: Recovers from panics, logs them with request ID, and returns HTTP 500 (`repo://internal/http/middleware/middleware.go#L63-L80`).
   - **`Logging`**: Records access logs via `slog` with method, path, status, duration, remote address, and request ID (`repo://internal/web/server.go#L44-L61`).
   - **`Metrics`**: Records Prometheus request counts and duration histograms labeled by method, path, and status (`repo://internal/http/middleware/middleware.go#L82-L98`).
3. **Gateway Reverse Proxy (`newProxy`)**:
   - The mux matches `/api/` and passes the request to `newProxy` (`repo://internal/web/server.go#L60`).
   - The proxy director strips the `/api` prefix from `r.URL.Path` and `r.URL.RawPath` so that `/api/flags` becomes `/flags` at the backend target (`repo://internal/web/server.go#L72-L78`).
   - The director injects `X-Request-ID` from the request context into the outgoing backend request header (`repo://internal/web/server.go#L79-L81`).
4. **Backend Middleware Chain**: The backend router (`repo://internal/http/router.go#L19-L35`) receives the request at `/flags` and applies its own identical middleware chain (`RequestID`, `Recovery`, `Logging`, `Metrics`).
5. **Backend Handler & Storage**:
   - `FlagsHandler.Create` decodes and validates incoming JSON (`repo://internal/http/flags.go#L37-L45`).
   - Calls `Store.Create(r.Context(), f)`, handling duplicate conflicts (`model.ErrAlreadyExists` → HTTP 409) or internal storage errors (`repo://internal/http/flags.go#L46-L55`).
   - Re-reads the created row via `Store.Get` and returns HTTP 201 with the created flag representation (`repo://internal/http/flags.go#L56-L57`).
6. **Response Transmission & Correlation**:
   - The response flows back through backend middleware (recording Prometheus metrics and emitting access logs).
   - The frontend proxy's `ModifyResponse` hook deletes the backend's duplicate `X-Request-ID` header, ensuring the gateway's response header is uniquely emitted without duplication (`repo://internal/web/server.go#L91-L96`).
   - The browser receives the JSON response with the correlated `X-Request-ID`.

## Observability & Correlation

A single `X-Request-ID` appears consistently across:
- Gateway access logs and error logs.
- Backend access logs and error logs (on handler failure).
- Prometheus metrics labeled by path, method, and status.

This enables end-to-end tracing of any management action across frontend and backend services.

## Failure Semantics & Probing

- **Backend Unreachable**: The proxy `ErrorHandler` logs the error and returns HTTP 502 Bad Gateway with `{"error":"control plane backend unreachable"}` (`repo://internal/web/server.go#L83-L89`).
- **Backend Readiness**: The frontend exposes `/readyz`, which probes the backend's `/readyz` endpoint with a timeout (default 2s). If unreachable or non-200, it returns HTTP 503 Service Unavailable with the failure reason (`repo://internal/web/server.go#L53-L58`, `L126-L144`).
- **Handler Panic**: Caught by the `Recovery` middleware, logging the panic stack context and returning HTTP 500 (`repo://internal/http/middleware/middleware.go#L63-L80`).

## Related

- [Control Plane API](../api/control-plane-api.md)
- [Overview](overview.md)
