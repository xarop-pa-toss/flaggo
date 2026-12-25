---
type: observability
title: Metrics and Logging
description: Prometheus metrics definition, structured JSON logging via slog, panic recovery, and request correlation across services.
tags: [observability, prometheus, slog, logging, metrics, tracing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-162f50532496def982cf3987
    resource: repo://internal/observability/metrics.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Metrics and Logging

## Overview

Observability in the application is built around standard Prometheus metrics and structured JSON logging using Go's standard `log/slog` library. As defined in `repo://internal/observability/metrics.go` and integrated via HTTP middleware in `repo://internal/http/middleware/middleware.go`, the system provides real-time instrumentation, request tracing, and structured logs for monitoring and debugging.

## Prometheus Metrics

The `observability.Metrics` struct (defined in [repo://internal/observability/metrics.go](repo://internal/observability/metrics.go)) exposes two primary Prometheus metrics:

- `flaggo_http_requests_total` (`CounterVec`): Tracks total HTTP requests, labeled by `method`, `path`, and `status`.
- `flaggo_http_request_duration_seconds` (`HistogramVec`): Measures HTTP request duration in seconds using standard Prometheus default buckets, labeled by `method` and `path`.

### Registration and Scrape Endpoint

- **Production Registration**: `NewDefaultMetrics()` registers metrics on `prometheus.DefaultRegisterer`.
- **Test Registration**: `NewMetrics(reg prometheus.Registerer)` allows tests to supply a fresh, isolated registry to avoid metric collisions between test cases.
- **Scrape Handler**: `observability.Handler()` returns `promhttp.Handler()` exposed on the HTTP server (typically at `GET /metrics`).

The `Metrics` HTTP middleware automatically increments request counters and records durations for every incoming request handled by the server.

## Structured Logging

Structured logging is implemented using Go's `log/slog` package configured with JSON handlers writing to standard output. 

- **Log Level**: Controlled via configuration (such as `LOG_LEVEL` environment variable: debug, info, warn, error).
- **Access Logs**: The `Logging` middleware produces an `info`-level log entry for every completed HTTP request containing:
  - `method`: HTTP method
  - `path`: Request URL path
  - `status`: Response status code
  - `duration_ms`: Request processing time in milliseconds
  - `request_id`: Correlation ID (`X-Request-ID`)
  - `remote`: Remote client address (`r.RemoteAddr`)
- **Panic Recovery**: The `Recovery` middleware catches unhandled panics, logs an `error`-level entry with the panic value, request path, and request correlation ID, and returns a `500 Internal Server Error` response.

## Request Correlation

To trace requests across services and logs:
- The `RequestID` middleware checks incoming requests for an `X-Request-ID` header. If absent, it generates a cryptographically secure random hexadecimal ID (or fallback timestamp if random generation fails).
- The ID is injected into the request context, echoed back on response headers as `X-Request-ID`, and included in structured access logs and panic logs.

## Related Pages

- [Health and Readiness](../operations/health-and-readiness.md)
- [Middleware](../api/middleware.md)
- [Request Flow](../architecture/request-flow.md)
