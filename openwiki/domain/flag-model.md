---
type: domain-model
title: Flag Domain Model
description: The Flag entity, its validation invariants, and domain error definitions shared across the API, storage layer, and evaluation engine.
tags: [domain, model, flag, validation]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-5839211a1058172e61dce73f
    resource: repo://internal/http/flags.go
  - id: openwiki-source-66c38061448b4ba09326772c
    resource: repo://internal/model/errors.go
  - id: openwiki-source-93bd1d711c8f52a4c0f6dca3
    resource: repo://internal/model/flag.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Flag Domain Model

## Responsibility

The flag domain model defines the core feature flag entity (`model.Flag`) and validation rules in [`internal/model/flag.go`](repo://internal/model/flag.go), along with shared domain sentinel errors in [`internal/model/errors.go`](repo://internal/model/errors.go). It establishes the canonical data structures and invariants used by the control plane API, storage backends, and the evaluation engine.

## Flag Entity Structure

The `model.Flag` struct represents a feature flag with the following JSON-tagged fields:

- `name` (`string`): Unique identifier/name of the flag.
- `description` (`string`): Human-readable summary or purpose of the flag.
- `enabled` (`bool`): Global activation toggle for the flag.
- `rollout_percent` (`int`): Percentage rollout value between `0` and `100` inclusive.
- `kill_switch` (`bool`): Emergency override toggle that forces immediate disablement or fallback.
- `created_at` (`time.Time`): Timestamp when the flag was created (managed by the storage layer/store).
- `updated_at` (`time.Time`): Timestamp when the flag was last modified (managed by the storage layer/store).

See [`internal/model/flag.go`](repo://internal/model/flag.go#L8-L16).

## Invariants and Validation (`Validate`)

The `Flag.Validate()` method enforces structural and domain invariants before persistence or evaluation:

1. **Non-empty Name**: `Name` must not be empty (`model.ErrInvalidName`).
2. **Rollout Bounds**: `RolloutPercent` must be strictly within the inclusive range `[0, 100]` (`model.ErrInvalidRollout`).
3. **Timestamps**: Timestamp lifecycle fields (`created_at`, `updated_at`) are assigned by the storage layer or business logic upon creation and modification rather than being trusted directly from client payloads.

See [`internal/model/flag.go`](repo://internal/model/flag.go#L19-L26).

## Sentinel Errors

Domain errors defined in [`internal/model/errors.go`](repo://internal/model/errors.go) decouple business logic from transport and storage specifics:

- `ErrInvalidName`: Returned when a flag name is missing or empty.
- `ErrInvalidRollout`: Returned when `rollout_percent` falls outside `[0, 100]`.
- `ErrNotFound`: Returned when a requested flag does not exist in the store.
- `ErrAlreadyExists`: Returned when attempting to create a flag with a name that already exists.

## Usage Across Layers

- **Control Plane API**: HTTP handlers in [`internal/http/flags.go`](repo://internal/http/flags.go) unmarshal client requests into `model.Flag`, invoke `Validate()`, and map domain sentinel errors to appropriate HTTP status codes (`400 Bad Request`, `404 Not Found`, `409 Conflict`).
- **Storage Layer**: Stores perform defensive validation using `Validate()` before executing database operations.
- **Evaluation Engine**: The evaluation package (`internal/eval`) reads flag fields (`enabled`, `rollout_percent`, `kill_switch`) to compute evaluation outcomes but does not mutate the flag entity.

## Related Pages

- [Control Plane API](../api/control-plane-api.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
