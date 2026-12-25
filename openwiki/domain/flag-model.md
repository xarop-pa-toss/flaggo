---
type: domain-model
title: Flag Domain Model
description: Core Go domain model definition for feature flags, validation rules, rollout percentages, and domain errors shared across API, storage, and evaluation.
tags: [domain, model, flag, validation, errors]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-5839211a1058172e61dce73f
    resource: repo://internal/http/flags.go
  - id: openwiki-source-66c38061448b4ba09326772c
    resource: repo://internal/model/errors.go
  - id: openwiki-source-93bd1d711c8f52a4c0f6dca3
    resource: repo://internal/model/flag.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Flag Domain Model

## Responsibility

The flag domain model (`repo://internal/model/flag.go` and `repo://internal/model/errors.go`) defines the core `Flag` entity, its structural invariants, validation logic, and sentinel errors shared across the control plane API, storage backends, and evaluation engine.

## Data Structures

### `model.Flag`

The `Flag` struct represents a feature flag with its state, targeting metadata, and lifecycle timestamps.

```go
type Flag struct {
	Name           string    `json:"name"`
	Description    string    `json:"description"`
	Enabled        bool      `json:"enabled"`
	RolloutPercent int       `json:"rollout_percent"`
	KillSwitch     bool      `json:"kill_switch"`
	CreatedAt      time.Time `json:"created_at"`
	UpdatedAt      time.Time `json:"updated_at"`
}
```

- **`Name`**: Unique string identifier for the flag (e.g., `new-ui`). Mapped to JSON `name`.
- **`Description`**: Human-readable explanation of the flag's purpose. Mapped to JSON `description`.
- **`Enabled`**: Boolean toggle indicating whether the flag is active globally. Mapped to JSON `enabled`.
- **`RolloutPercent`**: Integer percentage between `0` and `100` representing gradual rollout participation. Mapped to JSON `rollout_percent`.
- **`KillSwitch`**: Boolean emergency override to immediately disable evaluation regardless of rules or rollout. Mapped to JSON `kill_switch`.
- **`CreatedAt`**: Timestamp recording when the flag was created. Mapped to JSON `created_at`.
- **`UpdatedAt`**: Timestamp recording when the flag was last updated. Mapped to JSON `updated_at`.

---

## Validation Invariants

Flags implement the `Validate() error` method on `repo://internal/model/flag.go` to enforce domain integrity before persistence or evaluation:

1. **Non-Empty Name**: `Name` must not be empty (`repo://internal/model/errors.go#L6`).
2. **Valid Rollout Percentage**: `RolloutPercent` must fall strictly within the inclusive range `[0, 100]` (`repo://internal/model/errors.go#L7`).

```go
func (f Flag) Validate() error {
	if f.Name == "" {
		return ErrInvalidName
	}
	if f.RolloutPercent < 0 || f.RolloutPercent > 100 {
		return ErrInvalidRollout
	}
	return nil
}
```

---

## Sentinel Errors

Domain errors are defined in `repo://internal/model/errors.go` to provide decoupled, sentinel error checking across HTTP handlers, storage drivers, and evaluation:

- **`ErrInvalidName`**: Returned when a flag lacks a name (`flag name is required`).
- **`ErrInvalidRollout`**: Returned when `RolloutPercent` is out of bounds (`rollout_percent must be between 0 and 100`).
- **`ErrNotFound`**: Returned when a requested flag does not exist in storage (`flag not found`).
- **`ErrAlreadyExists`**: Returned when attempting to create a flag with a name that already exists (`flag already exists`).

---

## Lifecycle & Architecture Relationships

```mermaid
graph TD
    API[Control Plane API / Handlers] -->|Calls Validate| Model[model.Flag]
    Store[Storage Layer] -->|Validates Defensively| Model
    Eval[Evaluation Engine] -->|Reads Fields| Model
    Model -->|Returns Sentinel Errors| API
    Model -->|Returns Sentinel Errors| Store
```

- **Control Plane API**: Handlers inspect incoming JSON payloads, map them to `model.Flag`, invoke `Validate()`, and translate domain sentinel errors (`ErrNotFound`, `ErrAlreadyExists`, `ErrInvalidName`, `ErrInvalidRollout`) into appropriate HTTP status codes (`404 Not Found`, `409 Conflict`, `400 Bad Request`).
- **Storage Layer**: Repositories persist `model.Flag` entities and may defensively invoke `Validate()` on writes. Timestamps (`CreatedAt`, `UpdatedAt`) are managed by stores or persistence logic.
- **Evaluation Engine**: Evaluators read flag fields (`Enabled`, `KillSwitch`, `RolloutPercent`) to compute evaluation decisions for user contexts without mutating flag state.

## Related Pages

- [Control Plane API](../api/control-plane-api.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
