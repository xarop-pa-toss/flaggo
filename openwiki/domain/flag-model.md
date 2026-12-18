---
type: domain-model
title: Flag Domain Model
description: The Flag entity, its validation rules, invariants, and domain errors shared across API handlers, storage layers, and evaluation.
tags: [domain, model, flag, validation, errors]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-5839211a1058172e61dce73f
    resource: repo://internal/http/flags.go
  - id: openwiki-source-66c38061448b4ba09326772c
    resource: repo://internal/model/errors.go
  - id: openwiki-source-93bd1d711c8f52a4c0f6dca3
    resource: repo://internal/model/flag.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Flag Domain Model

## Responsibility

The flag domain model (`internal/model/flag.go`) defines the core `Flag` entity, its fields, JSON representations, and structural validation invariants. Sentinel domain errors (`internal/model/errors.go`) establish uniform error semantics shared across control-plane HTTP handlers, persistence stores, and evaluation engines.

## Entity Structure

A feature flag represents a togglable configuration rule containing targeting rollout rules, kill switches, and metadata.

```erDiagram
Flag {
    string name PK
    string description
    bool enabled
    int rollout_percent
    bool kill_switch
    timestamp created_at
    timestamp updated_at
}
```
*Figure 1: Flag entity attributes defined in `internal/model/flag.go`.*

### Fields and JSON Mapping

| Field | Go Type | JSON Tag | Description |
| :--- | :--- | :--- | :--- |
| `Name` | `string` | `name` | Unique identifier key for the flag. |
| `Description` | `string` | `description` | Human-readable explanation of the flag's purpose. |
| `Enabled` | `bool` | `enabled` | Master boolean switch determining if evaluation is active. |
| `RolloutPercent` | `int` | `rollout_percent` | Percentage of traffic (0–100) targeted for gradual rollout. |
| `KillSwitch` | `bool` | `kill_switch` | Emergency override switch to instantly disable or bypass evaluation. |
| `CreatedAt` | `time.Time` | `created_at` | Timestamp recording when the flag was created. |
| `UpdatedAt` | `time.Time` | `updated_at` | Timestamp recording when the flag was last updated. |

## Invariants and Validation

The `Flag.Validate()` method enforces strict structural invariants before a flag is accepted by storage layers or modified through the API:

- **Non-Empty Name**: `Name` must not be empty (`ErrInvalidName`). Flag names serve as primary keys and lookup identifiers.
- **Rollout Range**: `RolloutPercent` must be an integer between `0` and `100` inclusive (`ErrInvalidRollout`).
- **Timestamp Ownership**: Creation and update timestamps (`CreatedAt`, `UpdatedAt`) are managed and populated by the persistence layer upon creation and modification rather than trusted from untrusted client payloads.

```go
// Validate checks invariants.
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

## Sentinel Domain Errors

`internal/model/errors.go` defines standardized sentinel errors returned by domain logic, stores, and HTTP handlers:

- `ErrInvalidName`: Returned when a flag name is empty or missing.
- `ErrInvalidRollout`: Returned when `rollout_percent` is outside the `[0, 100]` range.
- `ErrNotFound`: Returned when an operation references a flag name that does not exist in the store.
- `ErrAlreadyExists`: Returned when attempting to create a flag with a name that is already taken.

## Component Interactions & Control Flow

The validation rules and domain errors govern the request and storage lifecycle:

1. **API Control Plane (`internal/http/flags.go`)**: HTTP handlers decode incoming JSON requests into `Flag` structs and invoke `f.Validate()` before calling store persistence methods. Domain errors are mapped directly to HTTP status codes (`ErrInvalidName` / `ErrInvalidRollout` → `400 Bad Request`, `ErrNotFound` → `404 Not Found`, `ErrAlreadyExists` → `409 Conflict`).
2. **Storage Layer (`internal/store/memory.go`, `internal/store/postgres.go`)**: Stores defensively re-validate flags using `f.Validate()` upon create and update operations to ensure internal consistency regardless of upstream callers.
3. **Evaluation Engine (`internal/eval`)**: Evaluation logic reads flag attributes (`Enabled`, `RolloutPercent`, `KillSwitch`) to compute targeting decisions without mutating domain models.

## Related

- [Flag Evaluation](../evaluation/flag-evaluation.md)
- [Storage Layer](../storage/storage-layer.md)
