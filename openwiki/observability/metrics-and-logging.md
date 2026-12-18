---
type: observability
title: Metrics and Logging
description: Prometheus metrics, structured JSON logging via slog, request correlation, and monitoring integration.
tags: [observability, prometheus, slog, logging, metrics, tracing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-162f50532496def982cf3987
    resource: repo://internal/observability/metrics.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Metrics and Logging

## Responsibility

Observability in the backend service spans structured JSON logging, Prometheus metrics, request tracing/correlation via request identifiers, panic recovery, and monitoring probe endpoints (`/healthz`, `/readyz`, `/metrics`).
- `internal/observability/metrics.go` defines Prometheus counter and histogram metrics.
- `internal/http/middleware/middleware.go` provides middleware for request ID correlation, structured logging (`slog`), panic recovery, and metric recording.
- `cmd/flaggo/main.go` wires configuration (`LOG_LEVEL`, `PORT`), logger initialization, metrics registration, and graceful shutdown handling.

```mermaid
sequenceDiagram
    participant Client
    participant Middleware as HTTP Middleware Chain
    participant Handler as HTTP Router / Handlers
    participant Metrics as Prometheus Registry
    participant Logger as slog JSON Handler

    Client->>Middleware: HTTP Request (+ optional X-Request-ID)
    Middleware->>Middleware: 1. RequestID (Inject/Echo X-Request-ID)
    Middleware->>Middleware: 2. Recovery (Catch Panics)
    Middleware->>Middleware: 3. Logging (Start timer, defer log)
    Middleware->>Middleware: 4. Metrics (Start timer)
    Middleware->>Handler: ServeHTTP
    Handler-->>Middleware: Response (Status + Body)
    Middleware->>Metrics: Observe duration & increment counter
    Middleware->>Logger: Emit slog JSON request log
    Middleware-->>Client: HTTP Response (+ X-Request-ID)
```

## Metrics

`observability.Metrics` defines standard HTTP service performance counters and histograms:
- `flaggo_http_requests_total` (`CounterVec`): Counts total HTTP requests labeled by `method`, `path`, and `status` (text status).
- `flaggo_http_request_duration_seconds` (`HistogramVec`): Measures request duration in seconds using default Prometheus buckets, labeled by `method` and `path`.

### Registry & Scrape Endpoint
- **Production Mode (`NewDefaultMetrics`)**: Registers metrics on `prometheus.DefaultRegisterer`.
- **Test Mode**: Uses fresh registries to prevent duplicate registration collisions in concurrent or repeated test runs.
- **Scrape Endpoint**: `GET /metrics` serves the Prometheus metrics exposition format via `promhttp.Handler()`.

## Logging

- **Engine**: Go's standard library `log/slog` structured logger configured with `slog.NewJSONHandler` writing JSON objects to stdout.
- **Log Level Configuration**: Controlled via the `LOG_LEVEL` environment variable (parsed as `debug`, `info`, `warn`, or `error`, defaulting to `info`).
- **Access Logs**: Each HTTP request produces an `slog.Info("request", ...)` log record emitted by the logging middleware containing:
  - `method`: HTTP method (e.g., `GET`, `POST`)
  - `path`: Request URL path
  - `status`: HTTP response status code
  - `duration_ms`: Request processing time in milliseconds
  - `request_id`: Request correlation ID
  - `remote`: Remote client network address (`r.RemoteAddr`)
- **Panic Recovery**: The `Recovery` middleware catches unhandled panics, logs them via `log.Error("panic recovered", ...)` with the panic value, request path, and request ID, and returns an HTTP 500 Internal Server Error response.

## Request Correlation

- **`X-Request-ID`**: The outermost `RequestID` middleware inspects incoming requests for an `X-Request-ID` header. If absent or empty, it generates a cryptographically secure 8-byte hex string (falling back to a timestamp if `crypto/rand` fails).
- **Propagation**: The ID is injected into the request context (retrievable via `RequestIDFromContext`), echoed back in the response header `X-Request-ID`, and included in structured access logs and panic logs. This enables end-to-end tracing across gateway proxies, backend access logs, and error reporting.

## Related

- [Middleware](../api/middleware.md)
- [Health and Readiness](../operations/health-and-readiness.md)
