---
type: api-reference
title: Control Plane HTTP API
description: REST endpoints of the Flaggo control plane for creating, reading, updating, deleting, and toggling feature flags, plus kill switch and rollout controls.
tags: [api, http, flags, control-plane]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
  - id: openwiki-source-5839211a1058172e61dce73f
    resource: repo://internal/http/flags.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Control Plane HTTP API

## Responsibility

The control plane exposes a REST API for feature flag lifecycle management and administrative controls. It serves as the primary write path for flag state, consumed by the dashboard frontend gateway and external automation. Handlers reside in `internal/http/flags.go` (`FlagsHandler`) and are registered into Go's standard mux via `Register` in `internal/http/router.go`.

## Entrypoints & Initialization

- `cmd/flaggo/main.go` initializes storage (`memory` or `postgres`) and constructs `FlagsHandler` when the database migration or memory store succeeds.
- If storage is unconfigured or fails to initialize, the control plane runs in a degraded mode where flag routes are unassigned (`d.Flags` is `nil`), `/healthz` reports healthy, but `/readyz` reports not ready.
- Routes are registered in `internal/http/router.go` under `NewRouter` when `d.Flags != nil`.

## Endpoints Reference

| Method | Path | Request Body / Params | Response | Purpose |
|---|---|---|---|---|
| `POST` | `/flags` | `model.Flag` (JSON) | `201 Created` with created `model.Flag` | Create a new feature flag |
| `GET` | `/flags` | None | `200 OK` with `[]model.Flag` | List all flags (sorted by name) |
| `GET` | `/flags/{name}` | Path param `{name}` | `200 OK` with `model.Flag` | Get a specific flag by name |
| `PUT` | `/flags/{name}` | `model.Flag` (JSON) | `200 OK` with updated `model.Flag` | Replace or update an existing flag |
| `DELETE` | `/flags/{name}` | Path param `{name}` | `204 No Content` | Delete a flag |
| `POST` | `/flags/{name}/kill-switch` | Optional `{"kill_switch": bool}` | `200 OK` with updated `model.Flag` | Force or toggle flag kill switch |
| `PUT` | `/flags/{name}/rollout` | `{"rollout_percent": int}` | `200 OK` with updated `model.Flag` | Set flag rollout percentage |

Health and readiness probes (`/healthz`, `/readyz`, `/metrics`) are served separately; see [Health and Readiness](../operations/health-and-readiness.md).

## Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant Mux as HTTP Router / Mux
    participant MW as Middleware Chain
    participant Handler as FlagsHandler
    participant Store as Store (Memory / Postgres)

    Client->>Mux: HTTP Request (e.g. POST /flags)
    Mux->>MW: RequestID -> Recovery -> Logging -> Metrics
    MW->>Handler: Decodes JSON (DisallowUnknownFields)
    Handler->>Handler: Validates Flag Model (Validate())
    Handler->>Store: Create / Update / Get / List / Delete
    Store-->>Handler: Result / Error
    Handler-->>Client: JSON Response / Status Code
```

1. **Routing & Middleware**: Incoming requests pass through `RequestID` → `Recovery` → `Logging` → `Metrics` middleware before reaching the `http.ServeMux`. See [Middleware API](../api/middleware.md).
2. **Decoding & Validation**: Handlers decode JSON payloads using `json.NewDecoder` with `DisallowUnknownFields` enabled to reject malformed or unrecognized keys. The resulting `model.Flag` is validated via `f.Validate()` (requiring a non-empty `Name` and `RolloutPercent` in `[0, 100]`).
3. **Persistence & Response**: Handlers interact with the underlying `store.Store` implementation. Successful mutations re-read or return the persisted entity representation.

## Contracts and Invariants

- **Validation Rules**: `model.Flag` requires a non-empty `Name` and a rollout percentage strictly between `0` and `100` inclusive (`internal/model/flag.go`).
- **Duplicate Prevention**: Creating an already existing flag name returns `409 Conflict` (`model.ErrAlreadyExists`).
- **Not Found Semantics**: Getting, updating, deleting, or targeting missing flags returns `404 Not Found` (`model.ErrNotFound`).
- **URL Authority**: On `PUT /flags/{name}`, the path parameter `{name}` overrides any name provided in the request body (`f.Name = name`).
- **Kill Switch Toggle**: The kill switch endpoint (`POST /flags/{name}/kill-switch`) accepts an optional JSON body `{"kill_switch": bool}`. If omitted (`nil`), it inverts the current `KillSwitch` boolean state.

## Failure Behavior

- **Bad Request (`400`)**: Returned when JSON decoding fails, unknown fields are encountered, or `f.Validate()` fails.
- **Conflict (`409`)**: Returned when creating a flag whose name already exists.
- **Not Found (`404`)**: Returned when operating on a non-existent flag.
- **Internal Error (`500`)**: Returned on unexpected storage failures. Detailed error strings are logged internally via structured logging (`slog`) along with the request ID, while a generic `"internal error"` JSON response is returned to the client.
- **Degraded Mode**: When the store fails to initialize or is missing, flag routes are absent. Requests to `/flags` fall through to the default mux behavior and return `404 Not Found`.

## Representative Tests

- `internal/http/flags_test.go` exercises end-to-end CRUD operations, kill-switch toggling, and rollout updates against the in-memory store. See [Test Strategy](../testing/test-strategy.md).
