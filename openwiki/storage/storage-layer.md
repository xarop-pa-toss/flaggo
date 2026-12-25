---
type: storage-layer
title: Storage Layer
description: Store interface and its in-memory and Postgres implementations, migrations, pooling, and degraded-mode behavior.
tags: [storage, postgres, memory, persistence, store]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-f628907702addc1ee81ddcb3
    resource: repo://internal/store/memory.go
  - id: openwiki-source-3998dcb9b7abce50f21ad523
    resource: repo://internal/store/postgres.go
  - id: openwiki-source-4a81fcd95533ed8ba5a77739
    resource: repo://internal/store/store.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Storage Layer

## Responsibility

`internal/store` defines the persistence layer for feature flags, decoupling business logic and HTTP handlers from underlying storage mechanisms. It provides the `Store` interface ([repo://internal/store/store.go](repo://internal/store/store.go)) and two concrete implementations:
1. `MemoryStore` ([repo://internal/store/memory.go](repo://internal/store/memory.go)) for testing and local development.
2. `PostgresStore` ([repo://internal/store/postgres.go](repo://internal/store/postgres.go)) for production deployments using PostgreSQL.

```mermaid
classDiagram
    class Store {
        <<interface>>
        +Migrate(ctx) error
        +Create(ctx, f) error
        +Get(ctx, name) (Flag, error)
        +List(ctx) ([]Flag, error)
        +Update(ctx, f) error
        +Delete(ctx, name) error
        +Close() error
    }
    class MemoryStore {
        -mu sync.RWMutex
        -flags map[string]Flag
        +Migrate(ctx) error
        +Create(ctx, f) error
        +Get(ctx, name) (Flag, error)
        +List(ctx) ([]Flag, error)
        +Update(ctx, f) error
        +Delete(ctx, name) error
        +Close() error
    }
    class PostgresStore {
        -pool pgxpool.Pool
        +Migrate(ctx) error
        +Create(ctx, f) error
        +Get(ctx, name) (Flag, error)
        +List(ctx) ([]Flag, error)
        +Update(ctx, f) error
        +Delete(ctx, name) error
        +Close() error
    }
    Store <|.. MemoryStore : implements
    Store <|.. PostgresStore : implements
```

## Store Interface

The `Store` interface abstracts all CRUD and lifecycle operations for feature flags:

- **`Migrate(ctx context.Context) error`**: Prepares the storage backend schema (creates tables or runs initial setup if applicable).
- **`Create(ctx context.Context, f model.Flag) error`**: Validates and inserts a new flag. Returns `model.ErrAlreadyExists` if a flag with the same name already exists.
- **`Get(ctx context.Context, name string) (model.Flag, error)`**: Retrieves a single flag by its unique name. Returns `model.ErrNotFound` if no such flag exists.
- **`List(ctx context.Context) ([]model.Flag, error)`**: Returns all stored flags.
- **`Update(ctx context.Context, f model.Flag) error`**: Updates an existing flag. Returns `model.ErrNotFound` if the flag does not exist.
- **`Delete(ctx context.Context, name string) error`**: Deletes a flag by name. Returns `model.ErrNotFound` if the flag does not exist.
- **`Close() error`**: Releases underlying database connections or resources.

Errors returned conform to sentinel values defined in `internal/model` (`model.ErrNotFound`, `model.ErrAlreadyExists`), ensuring uniform error handling across different storage backends.

## MemoryStore (`STORE=memory`)

`MemoryStore` maintains an in-memory `map[string]model.Flag` protected by a `sync.RWMutex` for concurrent safety. 

- **Lifecycle**: `Migrate` and `Close` are no-ops.
- **Ordering**: `List` returns flags sorted alphabetically by name.
- **Use Cases**: Enables fast unit/integration tests without external dependencies, and local development when `STORE=memory` is configured. Data is transient and does not persist across restarts.

## PostgresStore (`STORE=postgres`)

`PostgresStore` uses `github.com/jackc/pgx/v5/pgxpool` to interact with PostgreSQL via connection pooling.

- **Initialization & Ping**: `NewPostgres` initializes a connection pool from a database URL and immediately validates connectivity via `pool.Ping(ctx)`.
- **Schema Migration**: `Migrate` executes idempotently via `CREATE TABLE IF NOT EXISTS flags (...)` defining columns for `name` (primary key), `description`, `enabled`, `rollout_percent`, `kill_switch`, `created_at`, and `updated_at`.
- **Error Mapping**: 
  - Unique constraint violations (Postgres error code `23505`) are translated to `model.ErrAlreadyExists`.
  - `pgx.ErrNoRows` on query scans is translated to `model.ErrNotFound`.
- **Resource Cleanup**: `Close` gracefully shuts down the connection pool.

## Degraded Mode and Fault Tolerance

When configured for PostgreSQL (`STORE=postgres`), if connecting to the database or running migrations fails during startup, the application handles the failure resiliently:
- The server logs the error, leaves the store handle `st` as `nil`, sets application readiness to `false`, and omits flag-dependent HTTP routes.
- The process continues running, successfully serving health and metrics endpoints for operational observation.

## Related

- [Control Plane API](../api/control-plane-api.md)
- [Health and Readiness](../operations/health-and-readiness.md)
- [Lifecycle](../runtime/lifecycle.md)
- [Test Strategy](../testing/test-strategy.md)
