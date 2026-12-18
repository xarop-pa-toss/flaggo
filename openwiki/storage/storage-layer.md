---
type: storage-layer
title: Storage Layer
description: Storage interface and its in-memory and Postgres implementations, migrations, pooling, and degraded-mode behavior.
tags: [storage, postgres, memory, persistence, store]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-f628907702addc1ee81ddcb3
    resource: repo://internal/store/memory.go
  - id: openwiki-source-3998dcb9b7abce50f21ad523
    resource: repo://internal/store/postgres.go
  - id: openwiki-source-4a81fcd95533ed8ba5a77739
    resource: repo://internal/store/store.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Storage Layer

## Overview & Architecture

The persistence and data layer of Flaggo is defined in `internal/store` [repo://internal/store/store.go](repo://internal/store/store.go). It abstracts flag data access behind a common interface (`Store`), allowing handlers to operate independently of whether state is ephemeral (for local development, testing, and CI) or persistent (backed by PostgreSQL in production).

```mermaid
classDiagram
    class Store {
        <<interface>>
        +Migrate(ctx context.Context) error
        +Create(ctx context.Context, f model.Flag) error
        +Get(ctx context.Context, name string) (model.Flag, error)
        +List(ctx context.Context) ([]model.Flag, error)
        +Update(ctx context.Context, f model.Flag) error
        +Delete(ctx context.Context, name string) error
        +Close() error
    }

    class MemoryStore {
        -mu sync.RWMutex
        -flags map[string]model.Flag
        +Migrate(ctx context.Context) error
        +Create(ctx context.Context, f model.Flag) error
        +Get(ctx context.Context, name string) (model.Flag, error)
        +List(ctx context.Context) ([]model.Flag, error)
        +Update(ctx context.Context, f model.Flag) error
        +Delete(ctx context.Context, name string) error
        +Close() error
    }

    class PostgresStore {
        -pool *pgxpool.Pool
        +Migrate(ctx context.Context) error
        +Create(ctx context.Context, f model.Flag) error
        +Get(ctx context.Context, name string) (model.Flag, error)
        +List(ctx context.Context) ([]model.Flag, error)
        +Update(ctx context.Context, f model.Flag) error
        +Delete(ctx context.Context, name string) error
        +Close() error
    }

    Store <|.. MemoryStore
    Store <|.. PostgresStore
```

## The `Store` Interface

The `Store` interface defines standard CRUD operations and schema initialization:

- **`Migrate(ctx)`**: Applies schema migrations or ensures the data store is initialized.
- **`Create(ctx, f)`**: Inserts a new flag, returning `model.ErrAlreadyExists` on collision.
- **`Get(ctx, name)`**: Retrieves a flag by its unique name, returning `model.ErrNotFound` if missing.
- **`List(ctx)`**: Returns all flags in the store.
- **`Update(ctx, f)`**: Updates an existing flag, returning `model.ErrNotFound` if the flag does not exist.
- **`Delete(ctx, name)`**: Removes a flag by name, returning `model.ErrNotFound` if missing.
- **`Close()`**: Releases underlying database connections or resources.

Errors returned by store methods map to sentinel domain errors in `internal/model` (`model.ErrNotFound`, `model.ErrAlreadyExists`) [repo://internal/store/store.go](repo://internal/store/store.go).

## Implementations

### 1. `MemoryStore` (`internal/store/memory.go`)
- **Purpose**: Designed for fast unit tests, integration tests, and local development (`STORE=memory`) [repo://internal/store/memory.go](repo://internal/store/memory.go).
- **Concurrency Control**: Guards an underlying `map[string]model.Flag` with a `sync.RWMutex` [repo://internal/store/memory.go](repo://internal/store/memory.go).
- **Ordering**: `List` returns flags sorted alphabetically by name [repo://internal/store/memory.go](repo://internal/store/memory.go).
- **No-Ops**: `Migrate` and `Close` are safe no-ops [repo://internal/store/memory.go](repo://internal/store/memory.go).

### 2. `PostgresStore` (`internal/store/postgres.go`)
- **Purpose**: Production persistence layer [repo://internal/store/postgres.go](repo://internal/store/postgres.go).
- **Driver**: Uses `github.com/jackc/pgx/v5/pgxpool` for connection pooling and concurrent queries [repo://internal/store/postgres.go](repo://internal/store/postgres.go).
- **Initialization**: `NewPostgres` establishes the connection pool and performs a `pool.Ping` check [repo://internal/store/postgres.go](repo://internal/store/postgres.go).
- **Schema Migration**: `Migrate` executes a DDL statement creating the `flags` table with primary key `name`, along with columns for `description`, `enabled`, `rollout_percent`, `kill_switch`, `created_at`, and `updated_at` [repo://internal/store/postgres.go](repo://internal/store/postgres.go).
- **Error Mapping**:
  - PostgreSQL unique violation error code (`23505`) is intercepted and translated to `model.ErrAlreadyExists` [repo://internal/store/postgres.go](repo://internal/store/postgres.go).
  - `pgx.ErrNoRows` from `QueryRow.Scan` is mapped to `model.ErrNotFound` [repo://internal/store/postgres.go](repo://internal/store/postgres.go).
  - `UPDATE` and `DELETE` check affected rows (`RowsAffected() == 0`) to return `model.ErrNotFound` when target records do not exist [repo://internal/store/postgres.go](repo://internal/store/postgres.go).

## Degraded Mode & Startup Behavior

During startup in `cmd/flaggo/main.go`, the application inspects the `STORE` configuration [repo://cmd/flaggo/main.go](repo://cmd/flaggo/main.go):
- When `STORE=postgres`, if establishing the connection pool or running `Migrate` fails, the application logs the error, sets readiness (`health.SetReady(false)`), and runs in **degraded mode** (omitting flag routes while continuing to serve liveness health checks and Prometheus metrics) [repo://cmd/flaggo/main.go](repo://cmd/flaggo/main.go).

## Related Pages

- [Control Plane API](../api/control-plane-api.md)
- [Health and Readiness](../operations/health-and-readiness.md)
- [Runtime Lifecycle](../runtime/lifecycle.md)
- [Test Strategy](../testing/test-strategy.md)
