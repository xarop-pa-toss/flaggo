---
type: api-reference
title: HTTP Middleware
description: The cross-cutting middleware chain (request ID, recovery, structured logging, Prometheus metrics) applied to every request across both backend and frontend gateway.
tags: [middleware, http, observability, request-id, error-recovery]
sources:
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-e689a4a46f2ebef989178800
    resource: repo://internal/http/router.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# HTTP Middleware

## Responsibility

`repo://internal/http/middleware/middleware.go` implements four cross-cutting HTTP middleware concerns applied uniformly to every request in both the control plane backend (`repo://internal/http/router.go`) and the frontend gateway (`repo://web/server.go`):
1. **Request Identity (`RequestID`)**: Ensures incoming requests have an traceable correlation ID (`X-Request-ID`).
2. **Panic Recovery (`Recovery`)**: Catches runtime panics, logs them with stack/error context, and returns a graceful `500 Internal Server Error`.
3. **Structured Access Logging (`Logging`)**: Emits structured access logs (`slog`) capturing method, path, status code, duration, request ID, and client address.
4. **Prometheus Metrics (`Metrics`)**: Records request counts (`flaggo_http_requests_total`) and latency histograms (`flaggo_http_request_duration_seconds`).

## Middleware Chain Order (Outer to Inner)

Both backend and frontend gateway wrap their HTTP multiplexers in the exact same middleware order. Viewed from outermost (first to execute on request ingress, last on response egress) to innermost:

```mermaid
graph TD
    Client[HTTP Client / Frontend Browser] -->|Ingress Request| RI[RequestID Middleware]
    RI -->|Recovers / Catches| REC[Recovery Middleware]
    REC -->|Measures Duration / Logs| LOG[Logging Middleware]
    LOG -->|Observes Metrics| MET[Metrics Middleware]
    MET -->|ServeMux / Handlers| Mux[HTTP Handlers / Reverse Proxy]
    Mux -->|Response Egress| MET
    MET --> LOG
    LOG --> REC
    REC --> RI
    RI --> Client
```

1. **`RequestID`** (`repo://internal/http/middleware/middleware.go#L18-L29`)
2. **`Recovery`** (`repo://internal/http/middleware/middleware.go#L53-L69`)
3. **`Logging`** (`repo://internal/http/middleware/middleware.go#L36-L50`)
4. **`Metrics`** (`repo://internal/http/middleware/middleware.go#L72-L82`)
5. **Mux / Handlers**

## Component Details

### 1. Request Identity (`RequestID`)
- **Behavior**: Inspects the incoming request header for `X-Request-ID`. If absent or empty, generates 16 random hex bytes (`repo://internal/http/middleware/middleware.go#L107-L113`) as a unique correlation identifier.
- **Propagation**: Injects the ID into the request context under `requestIDKey` and echoes it back in the response header `X-Request-ID`.
- **Context Access**: Handlers and downstream components can retrieve the identifier via `RequestIDFromContext(ctx)` (`repo://internal/http/middleware/middleware.go#L31-L37`).
- **Frontend-Backend Integration**: The frontend gateway propagates the client-facing `X-Request-ID` to the backend when reverse-proxying `/api/*` requests (`repo://web/server.go#L102-L110`), enabling end-to-end tracing across dashboard clicks and backend logs.

### 2. Panic Recovery (`Recovery`)
- **Behavior**: Defers a recovery function wrapping downstream handlers. If a panic occurs during request processing, it captures the panic value, current request path, and request ID.
- **Logging & Response**: Logs a structured error message (`"panic recovered"`) via `slog` and writes an HTTP `500 Internal Server Error` response (`repo://internal/http/middleware/middleware.go#L59-L65`). This prevents unhandled handler panics from crashing the entire server process.

### 3. Structured Access Logging (`Logging`)
- **Behavior**: Wraps the underlying `http.ResponseWriter` in a custom `responseWriter` to intercept status codes (`repo://internal/http/middleware/middleware.go#L84-L115`).
- **Log Emission**: After the handler returns, measures request duration and emits a single structured `slog.Info("request", ...)` entry containing:
  - `method` (HTTP method)
  - `path` (URL path)
  - `status` (HTTP status code)
  - `duration_ms` (latency in milliseconds)
  - `request_id` (correlation ID from context)
  - `remote` (client IP / address)

### 4. Prometheus Metrics (`Metrics`)
- **Behavior**: Integrates with `repo://internal/observability/metrics.go` to collect telemetry for every HTTP request.
- **Metrics Recorded**:
  - `flaggo_http_requests_total`: Counter incremented per request, labeled by `method`, `path`, and status text (`http.StatusText(rw.status)`).
  - `flaggo_http_request_duration_seconds`: Histogram observing request latency in seconds, labeled by `method` and `path`.
- **Scrape Endpoint**: Prometheus scrapes these metrics via the `/metrics` endpoint registered directly on the ServeMux (`repo://internal/http/router.go#L23`, `repo://web/server.go#L64`).

## Configuration and Initialization

- **No Configuration Files**: Middleware components require no external configuration files or environment variables.
- **Dependencies**: 
  - `Logging` and `Recovery` require a valid `*slog.Logger`.
  - `Metrics` requires a non-nil `*observability.Metrics` instance.
  - `RequestID` operates statelessly using cryptographically secure random bytes (`crypto/rand`).

## Representative Tests

- **Backend Routing & Middleware**: Handlers and middleware integration are tested via backend routing tests in `repo://internal/http/flags_test.go` and server integration tests in `repo://web/server_test.go`.
