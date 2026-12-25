---
type: api-reference
title: Control Plane HTTP API
description: REST endpoints of the Flaggo control plane for creating, reading, updating, deleting, and toggling feature flags, plus kill switch and rollout controls.
tags: [api, http, flags, control-plane]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-5839211a1058172e61dce73f
    resource: repo://internal/http/flags.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Control Plane HTTP API

## Responsibility

The control plane exposes a REST API for feature flag management (`repo://internal/http/flags.go`). It serves as the primary write and management path for feature flags, handling creation, updates, deletion, kill switch toggles, and rollout adjustments. The frontend gateway and external automation interact with these endpoints, while data-plane clients poll flag state.

## Entrypoints

- `internal/http/flags.go` defines `FlagsHandler`, which implements `NewFlagsHandler` and route registration (`Register`).
- `cmd/flaggo/main.go` constructs a `FlagsHandler` when storage is initialized successfully; otherwise, the application runs in degraded mode without flag routes.
- Routes are registered in Go's `net/http` ServeMux via `Flags.Register(mux)` (`repo://internal/http/flags.go#L24-L33`).

## Endpoints

| Method | Path | Request Body | Response | Purpose |
|---|---|---|---|---|
| `POST` | `/flags` | `model.Flag` | `201 Created` (`model.Flag`) | Create a new feature flag |
| `GET` | `/flags` | None | `200 OK` (`[]model.Flag`) | List all feature flags sorted by name |
| `GET` | `/flags/{name}` | None | `200 OK` (`model.Flag`) | Retrieve a specific feature flag by name |
| `PUT` | `/flags/{name}` | `model.Flag` | `200 OK` (`model.Flag`) | Replace or update an existing feature flag |
| `DELETE` | `/flags/{name}` | None | `204 No Content` | Delete a feature flag |
| `POST` | `/flags/{name}/kill-switch` | Optional `{"kill_switch": bool}` | `200 OK` (`model.Flag`) | Toggle or force the flag kill switch |
| `PUT` | `/flags/{name}/rollout` | `{"rollout_percent": int}` | `200 OK` (`model.Flag`) | Update the flag rollout percentage |

Health and readiness probes (`/healthz`, `/readyz`, `/metrics`) are served separately; see operational documentation.

## Request Flow and Lifecycle

```mermaid
sequenceDiagram
    participant Client
    participant Router as Mux / Middleware
    participant Handler as FlagsHandler
    participant Store as Store

    Client->>Router: HTTP Request (e.g., POST /flags)
    Router->>Handler: RequestID -> Recovery -> Logging -> Metrics -> Handler
    Handler->>Handler: Decode JSON (DisallowUnknownFields) & Validate
    Handler->>Store: Create/Get/Update/Delete operation
    Store-->>Handler: Result / Error
    Handler-->>Client: JSON Response (200, 201, 204, or Error)
```

1. **Routing & Middleware**: Requests enter via `net/http` ServeMux through the middleware chain (`RequestID` → `Recovery` → `Logging` → `Metrics`).
2. **Decoding & Validation**: JSON payloads are decoded using `json.NewDecoder` with `DisallowUnknownFields()` enabled (`repo://internal/http/flags.go#L187-L192`), ensuring strict contract enforcement.
3. **Domain Validation**: Flag models are checked against domain invariants (`repo://internal/model/flag.go#L15-L25`), requiring a non-empty `Name` and a `RolloutPercent` between 0 and 100 inclusive.
4. **Persistence**: Validated operations are delegated to the underlying `store.Store` implementation (in-memory or Postgres). State changes re-read the persisted row to return the authoritative model state.

## Contracts, Invariants, and Error Handling

- **Duplicate Creation**: Attempting to create a flag with an existing name returns `409 Conflict` (`model.ErrAlreadyExists`).
- **Not Found**: Operations (`GET`, `PUT`, `DELETE`, `KillSwitch`, `Rollout`) on a non-existent flag return `404 Not Found` (`model.ErrNotFound`).
- **URL Authority**: For `PUT /flags/{name}`, the name from the URL path overrides any name field provided in the JSON body (`f.Name = name`).
- **Kill Switch Behavior**: The `POST /flags/{name}/kill-switch` endpoint accepts an optional JSON payload `{"kill_switch": bool}`. If omitted (`nil`), it inverts the current `KillSwitch` boolean value (`repo://internal/http/flags.go#L125-L135`).
- **Rollout Percentage**: The `PUT /flags/{name}/rollout` endpoint validates that `rollout_percent` is within `[0, 100]` before updating persistence (`repo://internal/model/flag.go#L20-L23`).
- **Error Responses**: Validation errors and malformed JSON return `400 Bad Request` with an `{"error": "..."}` JSON payload. Internal storage errors return `500 Internal Server Error` while logging details via `slog`.

## Representative Tests

- `internal/http/flags_test.go` exercises control plane endpoints (create, list, get, update, delete, kill switch, and rollout) against the in-memory store.
