---
type: architecture-flow
title: Request and Data Flow
description: Trace representative end-to-end control and data flows across callers, state persistence, and client interaction, including Mermaid sequence diagrams for flag evaluation and control plane updates.
tags: [architecture, request-flow, data-flow, proxy, middleware, client, polling, mermaid]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-12T01:07:23.791Z
sources:
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
  - id: openwiki-source-5839211a1058172e61dce73f
    resource: repo://internal/http/flags.go
  - id: openwiki-source-993789787071e9ec6a9b9ca6
    resource: repo://internal/http/middleware/middleware.go
  - id: openwiki-source-3ae86643bd52d54c1a51eeef
    resource: repo://internal/web/server.go
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-12T01:07:23.791Z" }
---

# Request and Data Flow

## Responsibility

Describe the end-to-end control and data flows across the frontend dashboard, backend API, storage layer, and client polling mechanism [repo://README.md, repo://internal/web/server.go, repo://internal/http/flags.go]. This page tracks how user actions in the management dashboard propagate through the API gateway and backend into persistence, and how data plane clients synchronize and evaluate flag configurations.

## Control Plane Request & Update Flow

When an operator interacts with the frontend dashboard (e.g. creating or updating a feature flag), the request passes through the API gateway proxy and backend middleware stack before hitting persistence [repo://internal/web/server.go, repo://internal/http/middleware/middleware.go, repo://internal/http/flags.go].

### End-to-End Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Browser Dashboard
    participant Gateway as Frontend Gateway (`cmd/flaggo-web`)
    participant Backend as Control Plane Backend (`cmd/flaggo`)
    participant Store as Storage Layer (Postgres / Memory)

    Browser->>Gateway: POST /api/flags (JSON Body)
    Note over Gateway: Gateway Middleware:<br/>1. RequestID assigned (`X-Request-ID`)<br/>2. Recovery & Logging<br/>3. Metrics recorded
    Gateway->>Backend: POST /flags (`X-Request-ID` propagated)
    Note over Backend: Backend Middleware:<br/>1. RequestID extracted/reused<br/>2. Recovery & Logging<br/>3. Metrics recorded
    Backend->>Backend: Decode JSON (`DisallowUnknownFields`) & Validate (`f.Validate()`)
    Backend->>Store: store.Create(ctx, flag)
    Store-->>Backend: Success / ErrAlreadyExists
    Backend->>Store: store.Get(ctx, name) [re-read persisted row]
    Store-->>Backend: Flag Record
    Backend-->>Gateway: 201 Created (JSON Response)
    Note over Gateway: ModifyResponse drops backend's X-Request-ID copy
    Gateway-->>Browser: 201 Created (JSON Response)
```

## Data Plane Polling & Evaluation Flow

Data plane clients decouple deployment from release by periodically polling the Control Plane Backend API and evaluating feature flags locally in memory without per-request RPC overhead [repo://README.md, repo://examples/client/main.go, repo://internal/eval/eval.go].

```mermaid
sequenceDiagram
    autonumber
    participant Client as Data Plane Client (`examples/client`)
    participant Backend as Control Plane Backend (`cmd/flaggo`)

    loop Every `POLL_INTERVAL` (default 2s)
        Client->>Backend: GET /flags
        Backend-->>Client: 200 OK (Array of `model.Flag` records)
        Client->>Client: Sort flags by name & iterate
        Client->>Client: eval.Evaluate(flag, userKey)
        Note over Client: In-memory evaluation:<br/>1. Check KillSwitch (if true, return false)<br/>2. Check Enabled state<br/>3. Hash (flag name + userKey) vs RolloutPercent
        Client->>Client: Compare with previous evaluation state<br/>Log `[CHANGE]` if effective value flipped
    end
```

## Middleware & Correlation

A single distributed trace or investigation is enabled by propagating the `X-Request-ID` header [repo://internal/web/server.go, repo://internal/http/middleware/middleware.go]:
- **Gateway**: Injects or reads `X-Request-ID` on incoming browser requests, forwarding it to the backend via `proxy.Director`.
- **Backend**: Captures `X-Request-ID` in request context via `middleware.RequestID`, attaching it to structured logs (`slog`) and metrics labels.
- **Cleanup**: The gateway `ModifyResponse` strips the backend's duplicate `X-Request-ID` response header to ensure clean header presentation to browsers.

## Failure Modes & Recovery

- **Backend Unreachable**: The frontend gateway proxy catches transport failures in `proxy.ErrorHandler`, returning `502 Bad Gateway` with `{"error":"control plane backend unreachable"}` and emitting an error log [repo://internal/web/server.go].
- **Backend Not Ready / Storage Degraded**: The `/readyz` probe in both frontend and backend validates storage connectivity; if Postgres is unreachable at startup, the backend starts in degraded readiness (`503 Service Unavailable`) while maintaining liveness (`/healthz`) [repo://internal/web/server.go, repo://cmd/flaggo/main.go].
- **Handler Panics**: The `Recovery` middleware catches goroutine panics, logs the stack trace with request ID context, and returns `500 Internal Server Error` [repo://internal/http/middleware/middleware.go].

## Related Pages

- [Control Plane API](../api/control-plane-api.md)
- [Architecture Overview](overview.md)
- [Data Plane Client](../client/data-plane-client.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
