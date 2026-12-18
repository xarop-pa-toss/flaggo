---
type: frontend-gateway
title: Frontend Gateway
description: Embedded dashboard and reverse proxy that fronts the control plane backend, with readiness probing and single-binary shipping.
tags: [frontend, gateway, proxy, dashboard]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Frontend Gateway

The frontend gateway (`internal/web`) serves as the single externally exposed entrypoint for the control plane. It combines an embedded management dashboard web interface with an API reverse proxy that fronts the control plane backend service.

## Architectural Responsibility & Network Isolation

By routing all dashboard traffic and management API calls through the frontend gateway:
- **Single Host-Published Port**: Only the frontend gateway binds to a host port or public interface; backend API services remain confined to the private container network.
- **Single Binary Distribution**: Dashboard assets (`ui/`) are embedded at compile time via `//go:embed ui`, allowing the service to ship as a standalone static binary without requiring `node_modules` or an external asset build pipeline at runtime.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Parse error on line 3: ...] FG ->|/api/* (Reverse Proxy)| BE[ Expecting 'SQE', 'DOUBLECIRCLEEND', 'PE', '-)', 'STADIUMEND', 'SUBROUTINEEND', 'PIPE', 'CYLINDEREND', 'DIAMOND_STOP', 'TAGEND', 'TRAPEND', 'INVTRAPEND', 'UNICODE_TEXT', 'TEXT', 'TAGSTART', got 'PS' -->
```text
graph TD
    Client[Browser / Admin Client] -->|HTTP / HTTPS| FG[Frontend Gateway internal/web]
    FG -->|/api/* (Reverse Proxy)| BE[Control Plane Backend API]
    FG -->|/static/*| Static[Embedded uiFS Assets]
    FG -->|/| Index[Embedded index.html]
    FG -->|/readyz (Probe)| BE
```

## Handler Construction & Routing

`NewHandler(Deps)` constructs the HTTP multiplexer and wraps it with the standard middleware chain. It requires a non-empty `BackendURL` and configures a default readiness timeout if none is supplied.

```go
type Deps struct {
	BackendURL   string
	Logger       *slog.Logger
	Metrics      *observability.Metrics
	ReadyTimeout time.Duration
}
```

### Route Table

| Route Pattern | Handler Behavior |
| :--- | :--- |
| `/api/` | Reverse-proxies incoming requests to the backend, rewriting paths and propagating tracing headers. |
| `GET /static/` | Serves embedded static assets from `uiFS` using `http.FileServer` stripped of the `/static/` prefix. |
| `GET /healthz` | Liveness probe returning `200 OK` with a JSON status payload. |
| `GET /readyz` | Readiness probe executing an HTTP GET against the backend's `/readyz` endpoint with a bounded timeout (`ReadyTimeout`). |
| `GET /metrics` | Prometheus metrics scrape endpoint. |
| `/` | Serves the dashboard HTML shell index (`ui/index.html`) supporting `GET` and `HEAD` methods with `no-store` cache headers. |

### Middleware Chain

The gateway applies the identical middleware sequence as the backend service to maintain consistent observability and request tracking:
1. **Request ID**: Assigns or propagates `X-Request-ID`.
2. **Recovery**: Catches panics, logs stack traces, and returns `500 Internal Server Error`.
3. **Logging**: Structured request logging via `slog`.
4. **Metrics**: Prometheus request duration and count instrumentation.

## Reverse Proxy Implementation

`newProxy` wraps `httputil.NewSingleHostReverseProxy` with customized director, error handling, and response modification logic:

- **Path Rewriting**: The director strips the `/api` prefix from incoming request paths (`/api/foo` becomes `/foo` on the backend).
- **Request ID Propagation**: Extracts the request ID from the request context and sets the `X-Request-ID` HTTP header before forwarding to the backend, ensuring end-to-end trace correlation between dashboard interactions and backend logs.
- **Error Handling**: If the backend is unreachable or fails to respond, `ErrorHandler` logs the error and returns HTTP `502 Bad Gateway` with a JSON error payload (`control plane backend unreachable`).
- **Header Cleanup**: Strips duplicate `X-Request-ID` headers echoed by the backend since the gateway already stamped the response.

## Readiness Probing

The `/readyz` endpoint executes `probe(target, "/readyz", d.ReadyTimeout)`:
- Issues an HTTP GET request to the backend backend URL with the configured timeout.
- Returns `200 OK` when the backend responds with HTTP `200 OK`.
- Returns `503 Service Unavailable` with diagnostic reason details if the backend check fails or times out.

## Related Pages

- [Control Plane API](../api/control-plane-api.md)
- [Architecture Overview](../architecture/overview.md)
- [Request Flow](../architecture/request-flow.md)
- [Health and Readiness](../operations/health-and-readiness.md)
