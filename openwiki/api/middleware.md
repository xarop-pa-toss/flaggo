---
type: api-reference
title: HTTP Middleware
description: The middleware chain (request ID, recovery, logging, metrics) applied to every request in both backend and frontend, including ordering and correlation.
tags: [middleware, http, observability, request-id]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-e689a4a46f2ebef989178800
    resource: repo://internal/http/router.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# HTTP Middleware

## Responsibility

`internal/http/middleware/middleware.go` provides cross-cutting HTTP middleware applied to every request in both the control plane backend (`internal/http/router.go`) and the frontend gateway (`internal/web/server.go`). The middleware stack handles request identity propagation, panic recovery, structured access logging, and Prometheus performance metrics.

```mermaid
graph TD
    Client[Client / Browser] -->|HTTP Request| ReqID[RequestID Middleware]
    ReqID -->|Enriches Context & Headers| Rec[Recovery Middleware]
    Rec -->|Defers Panic Recovery| Log[Logging Middleware]
    Log -->|Wraps ResponseWriter| Met[Metrics Middleware]
    Met -->|Records Prometheus Counters/Histograms| Mux[HTTP Mux / Handlers]
```

## Chain Order (Outer to Inner)

The middleware chain is applied from outermost to innermost in `NewRouter` and `NewServer`:

1. **`RequestID`** (`middleware.RequestID`) — Assigns or propagates the `X-Request-ID` header and injects it into the request context.
2. **`Recovery`** (`middleware.Recovery`) — Catches unhandled panics inside downstream handlers, logs stack information with request context, and responds with `500 Internal Server Error`.
3. **`Logging`** (`middleware.Logging`) — Wraps the response writer to capture status codes, measures execution duration, and emits structured access logs via `slog`.
4. **`Metrics`** (`middleware.Metrics`) — Increments Prometheus counters (`flaggo_http_requests_total`) and observes request duration histograms (`flaggo_http_request_duration_seconds`) labeled by method, path, and status.
5. **Mux / Handlers** — Dispatches requests to specific application handlers.

## Component Details

### Request Identity and Propagation

- **Detection and Generation**: `RequestID` inspects incoming HTTP headers for `X-Request-ID`. If absent, it generates a cryptographically secure 16-hex-character identifier (or falls back to a timestamp if `crypto/rand` fails).
- **Context & Headers**: The identifier is set on `w.Header().Set("X-Request-ID", id)` and stored in the request context using an unexported context key (`requestIDKey`). Downstream handlers and logging middleware retrieve it via `middleware.RequestIDFromContext(ctx)`.
- **Gateway Proxy Correlation**: The frontend gateway (`internal/web/server.go`) extracts the request ID from context and forwards it to the control plane backend via `X-Request-ID`. The reverse proxy's `ModifyResponse` strips the backend's echoed `X-Request-ID` header to prevent duplication on the client response.

### Panic Recovery

`Recovery` wraps the request execution in a deferred function (`defer func() { if rec := recover(); rec != nil { ... } }`). If a handler panics, it logs an error level entry containing the panic value, request path, and request ID, ensuring the server process stays alive and returns an HTTP 500 error to the client.

### Structured Access Logging

`Logging` utilizes a custom `responseWriter` wrapper around `http.ResponseWriter` to intercept HTTP status codes. After downstream handling completes, it emits a single `slog.Info("request", ...)` log record containing:
- `method`: HTTP method
- `path`: Request URL path
- `status`: HTTP status code
- `duration_ms`: Request execution duration in milliseconds
- `request_id`: Correlated request ID
- `remote`: Client remote address (`r.RemoteAddr`)

### Prometheus Metrics

`Metrics` records per-request instrumentation using the `observability.Metrics` struct:
- **`RequestsTotal`**: Counter vector (`flaggo_http_requests_total`) labeled by HTTP method, path, and status text.
- **`RequestDur`**: Histogram vector (`flaggo_http_request_duration_seconds`) labeled by method and path.
Scraping is exposed separately at `/metrics` via `observability.Handler()`.

## Configuration & Integration

Middleware components require no external configuration files. The logging and recovery layers accept a shared `*slog.Logger`, and the metrics layer accepts a non-nil `*observability.Metrics` instance. They are unconditionally executed for all incoming HTTP traffic across both server binaries.
