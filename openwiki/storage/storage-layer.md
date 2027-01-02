---
type: storage-layer
title: Storage Layer
description: Store interface and its in-memory and Postgres implementations, migrations, pooling, and degraded-mode behavior.
tags: [storage, postgres, memory, persistence, store]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-f628907702addc1ee81ddcb3
    resource: repo://internal/store/memory.go
  - id: openwiki-source-3998dcb9b7abce50f21ad523
    resource: repo://internal/store/postgres.go
  - id: openwiki-source-4a81fcd95533ed8ba5a77739
    resource: repo://internal/store/store.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Storage Layer

The storage layer (`internal/store`) defines the persistence abstraction for flag definitions in OpenWiki/Flaggo. It abstracts database operations behind a unified `Store` interface, enabling interchangeable backends for local development, unit testing, and production deployments.

## Responsibility

- **Abstraction**: Provides the `Store` interface hiding database specifics from HTTP handlers and runtime evaluation logic.
- **Backends**: Implements both an in-memory thread-safe store (`MemoryStore`) and a robust PostgreSQL pool-backed store (`PostgresStore`).
- **Error Mapping**: Standardizes persistence errors into domain-level sentinels (`model.ErrNotFound`, `model.ErrAlreadyExists`) defined in `internal/model`.
- **Schema Management**: Manages schema initialization via idempotent migration methods.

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

    Store <|.. MemoryStore : implements
    Store <|.. PostgresStore : implements
```
*Figure 1: Storage Layer Class Diagram showing the Store interface and its two concrete implementations.*

## Store Interface

Defined in `repo://internal/store/store.go`, the `Store` interface specifies standard CRUD and schema lifecycle operations:

- `Migrate(ctx)`: Initializes or updates database schemas.
- `Create(ctx, f)`: Inserts a new flag, failing with `model.ErrAlreadyExists` on collision.
- `Get(ctx, name)`: Retrieves a flag by unique name, returning `model.ErrNotFound` if absent.
- `List(ctx)`: Returns all flags ordered by name.
- `Update(ctx, f)`: Modifies an existing flag, returning `model.ErrNotFound` if it does not exist.
- `Delete(ctx, name)`: Removes a flag by name, returning `model.ErrNotFound` if absent.
- `Close()`: Releases underlying connections or resources.

## Implementations

### MemoryStore

`MemoryStore` (`repo://internal/store/memory.go`) stores flags in an in-memory Go map protected by a `sync.RWMutex`.
- **Use Cases**: Unit/integration tests and local development (`STORE=memory`) when PostgreSQL is not running.
- **Lifespan**: Non-persistent; state is lost on process restart.
- **Operations**: `Migrate` and `Close` are safe no-ops. `Create` and `Update` validate flag payloads via `f.Validate()` before writing.

### PostgresStore

`PostgresStore` (`repo://internal/store/postgres.go`) uses `github.com/jackc/pgx/v5/pgxpool` for production-grade connection pooling against PostgreSQL.
- **Initialization**: `NewPostgres` instantiates the pool and executes a connection `Ping` to verify connectivity.
- **Schema Migration**: `Migrate` runs an idempotent `CREATE TABLE IF NOT EXISTS flags` DDL statement defining the `flags` table with columns for `name` (primary key), `description`, `enabled`, `rollout_percent`, `kill_switch`, `created_at`, and `updated_at`.
- **Error Translation**:
  - Unique constraint violations (PostgreSQL error code `23505` inspected via `pgconn.PgError`) are translated to `model.ErrAlreadyExists`.
  - Missing rows (`pgx.ErrNoRows`) are translated to `model.ErrNotFound`.
  - Update and delete check `tag.RowsAffected() == 0` to return `model.ErrNotFound`.

## Degraded Mode and Operations

If database connection establishment or initial migration fails at startup, OpenWiki handles the failure gracefully:
- The application leaves the store instance `nil`, logs the error, sets the readiness check to false, and omits flag-dependent HTTP routes.
- The process continues running to serve basic operational health and metrics endpoints.

## Related

- [Control Plane API](../api/control-plane-api.md)
- [Health and Readiness](../operations/health-and-readiness.md)
- [Runtime Lifecycle](../runtime/lifecycle.md)
- [Test Strategy](../testing/test-strategy.md)
