---
type: observability
title: Metrics and Logging
description: Prometheus metrics, structured JSON logging via slog, and request correlation across backend and frontend services.
tags: [observability, prometheus, slog, logging, metrics, tracing]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-162f50532496def982cf3987
    resource: repo://internal/observability/metrics.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Metrics and Logging

Observability across Flaggo services (`flaggo` control plane backend and `flaggo-web` control plane frontend / API gateway) is built on standard Prometheus metrics and structured JSON logging using Go's `log/slog`. Request correlation ties requests from the gateway through to the backend using distributed request IDs (`X-Request-ID`).

## Architecture and Components

```mermaid
graph TD
    Client[Client / Browser] -->|HTTP Request + X-Request-ID| Frontend[flaggo-web / API Gateway]
    Frontend -->|Propagates X-Request-ID| Backend[flaggo / Control Plane Backend]
    
    subgraph Observability Layers
        Frontend -->|Middleware| MW[RequestID, Recovery, Logging, Metrics]
        Backend -->|Middleware| MWB[RequestID, Recovery, Logging, Metrics]
        MW --> Slog[Structured slog JSON to stdout]
        MW --> Prom[Prometheus /metrics scrape endpoint]
    end
```

- **`internal/observability/metrics.go`**: Defines the `observability.Metrics` struct and Prometheus registration helpers (`NewMetrics`, `NewDefaultMetrics`, `Handler`).
- **`internal/http/middleware/middleware.go`**: Provides HTTP middleware for request ID generation/propagation (`RequestID`), structured access logging (`Logging`), panic recovery (`Recovery`), and Prometheus metrics recording (`Metrics`).

---

## Prometheus Metrics

The `observability.Metrics` structure holds two primary metric vectors:

1. **`flaggo_http_requests_total`** (`*prometheus.CounterVec`)
   - **Type:** Counter
   - **Labels:** `method`, `path`, `status`
   - **Help:** Total HTTP requests by method, path, and status.

2. **`flaggo_http_request_duration_seconds`** (`*prometheus.HistogramVec`)
   - **Type:** Histogram (using default Prometheus buckets `prometheus.DefBuckets`)
   - **Labels:** `method`, `path`
   - **Help:** HTTP request duration in seconds.

### Registration and Scrape Endpoints

- **Production:** `observability.NewDefaultMetrics()` registers metrics on `prometheus.DefaultRegisterer`.
- **Tests:** `observability.NewMetrics(reg)` accepts a custom `prometheus.Registerer` to avoid global registry collisions in parallel test suites.
- **Scrape Handler:** Exposed on `GET /metrics` via `observability.Handler()` (`promhttp.Handler()`) on both backend (`flaggo`) and frontend (`flaggo-web`) servers.

---

## Structured JSON Logging

Both backend and frontend configure `log/slog` with `slog.NewJSONHandler` outputting to standard output (`stdout`). The log level is dynamically configured via the `LOG_LEVEL` environment variable (`debug`, `info`, `warn`, `error`).

### Request Access Logs

Every HTTP request processed through the `Logging` middleware produces a structured `slog.Info("request", ...)` log entry containing:
- `method`: HTTP request method (e.g., `GET`, `POST`)
- `path`: Request URL path (`r.URL.Path`)
- `status`: HTTP response status code (captured via custom `responseWriter`)
- `duration_ms`: Request execution duration in milliseconds (`time.Since(start).Milliseconds()`)
- `request_id`: The correlation ID associated with the request
- `remote`: Remote client address (`r.RemoteAddr`)

### Panic Recovery

The `Recovery` middleware catches any panics during request handling, logs an error entry (`slog.Error("panic recovered", ...)`) with the panic value, request path, and `request_id`, and responds with HTTP 500 Internal Server Error.

---

## Request Correlation (`X-Request-ID`)

Request tracing and correlation are handled by the `RequestID` middleware:

1. **Generation:** If an incoming request does not include an `X-Request-ID` HTTP header, the middleware generates a secure random 8-byte hex string (or falls back to a timestamp if `crypto/rand` fails).
2. **Propagation:** The request ID is injected into the request context (`RequestIDFromContext(ctx)`) and set as an `X-Request-ID` response header.
3. **Gateway Forwarding:** When `flaggo-web` (the API gateway) proxies requests to the backend (`flaggo`) via `/api/`, the HTTP reverse proxy preserves and forwards request headers, ensuring that a single user action or API call shares the same `request_id` across both gateway access logs, backend access logs, and error logs.

---

## Related Pages

- [Architecture Overview](../architecture/overview.md)
- [Health and Readiness](../operations/health-and-readiness.md)
