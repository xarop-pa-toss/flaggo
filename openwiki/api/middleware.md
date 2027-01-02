---
type: api-reference
title: HTTP Middleware
description: The cross-cutting HTTP middleware chain (request ID, panic recovery, structured access logging, and Prometheus metrics) applied across backend and frontend servers.
tags: [middleware, http, observability, request-id, panic-recovery]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-e689a4a46f2ebef989178800
    resource: repo://internal/http/router.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# HTTP Middleware

## Responsibility

`internal/http/middleware/middleware.go` provides four cross-cutting HTTP middleware concerns applied uniformly to every request in both the control plane backend (`internal/http/router.go`) and the frontend gateway (`internal/web/server.go`):

1. **Request Identity (`RequestID`)**: Assigns or propagates the `X-Request-ID` correlation header.
2. **Panic Recovery (`Recovery`)**: Catches handler panics, logs them with request context, and returns a 500 Internal Server Error.
3. **Structured Access Logging (`Logging`)**: Emits one structured `slog` access log line per request.
4. **Prometheus Metrics (`Metrics`)**: Records request counts and duration histograms.

---

## Middleware Chain Order

Both servers construct their HTTP handler chain in **outermost-to-innermost** order. When an HTTP request arrives, it passes through the chain in sequence, reaches the `net/http` mux, and then unwinds back through response writers and loggers.

```mermaid
sequenceDiagram
    participant Client
    participant RequestID as RequestID Middleware
    participant Recovery as Recovery Middleware
    participant Logging as Logging Middleware
    participant Metrics as Metrics Middleware
    participant Mux as HTTP Mux / Handlers

    Client->>RequestID: HTTP Request (Optional X-Request-ID)
    Note over RequestID: Ensures request_id in context & response header
    RequestID->>Recovery: Passes request with context
    Note over Recovery: Defers recover()
    Recovery->>Logging: Invokes next handler
    Note over Logging: Records start time & wraps ResponseWriter
    Logging->>Metrics: Invokes next handler
    Note over Metrics: Records start time & wraps ResponseWriter
    Metrics->>Mux: Dispatches to route handler
    Mux-->>Metrics: Response (Status & Body)
    Note over Metrics: Observes duration & increments request counter
    Metrics-->>Logging: Unwinds
    Note over Logging: Emits slog.Info("request") with duration, status, method, path
    Logging-->>Recovery: Unwinds
    Recovery-->>RequestID: Unwinds
    RequestID-->>Client: HTTP Response with X-Request-ID
```

In Go code (`internal/http/router.go` and `internal/web/server.go`), the wiring reads as follows:

```go
var h http.Handler = mux
h = middleware.Metrics(d.Metrics)(h)
h = middleware.Logging(d.Logger)(h)
h = middleware.Recovery(d.Logger)(h)
h = middleware.RequestID(h)
```

This means execution flows:
1. `RequestID` (outermost)
2. `Recovery`
3. `Logging`
4. `Metrics` (innermost before mux)

---

## Middleware Components

### 1. Request ID (`RequestID`)

- **Behavior**: Inspects incoming requests for the `X-Request-ID` header. If absent or empty, it generates a cryptographically secure 16-hex-byte identifier (`newRequestID()` using `crypto/rand`).
- **Propagation**: Stores the request ID in the request context under an unexported context key (`requestIDKey`) and sets the `X-Request-ID` response header.
- **Context Access**: Handlers and downstream components retrieve the ID via `middleware.RequestIDFromContext(ctx)`.
- **Frontend / Backend Correlation**: The frontend gateway extracts the request ID from context and explicitly sets `r.Header.Set("X-Request-ID", id)` when proxying API requests to the backend (`internal/web/server.go`). The backend's echoed header is stripped on the response via `ModifyResponse` to prevent duplicate headers.

### 2. Panic Recovery (`Recovery`)

- **Behavior**: Wraps downstream handlers in a deferred `recover()` block.
- **Error Handling**: If a handler or middleware panics, `Recovery` catches the panic value, logs it at `ERROR` level using the provided `slog.Logger` (including the request path and request ID), and responds with `500 Internal Server Error` (`http.Error(w, "internal server error", http.StatusInternalServerError)`).
- **Safety**: Prevents unhandled panics from crashing the entire server process.

### 3. Structured Access Logging (`Logging`)

- **Behavior**: Wraps the `http.ResponseWriter` via an internal `responseWriter` helper to capture the resulting HTTP status code.
- **Timing**: Measures request duration using `time.Since(start)`.
- **Output**: After the handler returns, emits a single structured log line via `log.Info("request", ...)` containing:
  - `method`: HTTP method (`GET`, `POST`, etc.)
  - `path`: Request URL path (`r.URL.Path`)
  - `status`: HTTP status code
  - `duration_ms`: Execution duration in milliseconds
  - `request_id`: Associated request correlation ID from context
  - `remote`: Remote client address (`r.RemoteAddr`)

### 4. Metrics (`Metrics`)

- **Behavior**: Integrates with `observability.Metrics` to record standard Prometheus metrics for every HTTP request.
- **Recorded Instruments**:
  - `flaggo_http_requests_total`: Counter incremented per request, labeled by `method`, `path`, and status text (`http.StatusText(rw.status)`).
  - `flaggo_http_request_duration_seconds`: Histogram observing request latency (`time.Since(start).Seconds()`), labeled by `method` and `path`.

---

## ResponseWriter Wrapper & Interface Support

To capture HTTP status codes without modifying underlying Go standard library behavior prematurely, `Logging` and `Metrics` utilize an internal `responseWriter` struct:

- **Status Tracking**: Intercepts `WriteHeader(code)` to record the status code (defaulting to `200 OK` if `WriteHeader` is never explicitly called).
- **Optional Interfaces**: Implements `http.Hijacker` (delegating to `http.Hijacker` if supported by the underlying response writer, returning `http.ErrNotSupported` otherwise) and `http.Flusher` (delegating to `http.Flusher`) to ensure WebSocket or streaming endpoints function correctly through the middleware stack.

---

## Configuration & Integration

- **Configuration**: The middleware functions require no dedicated configuration files. They take functional arguments such as `*slog.Logger` or `*observability.Metrics`.
- **Usage**: Applied unconditionally during server bootstrapping in `internal/http/router.go` and `internal/web/server.go`.

---

## Representative Tests

- Middleware behavior is exercised across HTTP router and server integration tests, such as `internal/web/server_test.go` (verifying health probes, proxying, and gateway response headers) and backend handler tests.
- See also [Request Flow](../architecture/request-flow.md) and [Control Plane API](control-plane-api.md).
