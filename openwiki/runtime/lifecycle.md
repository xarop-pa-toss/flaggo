---
type: runtime-lifecycle
title: Runtime Lifecycle
description: Application initialization, degraded mode operation, graceful shutdown on SIGINT/SIGTERM, and resource cleanup across Flaggo services.
tags: [runtime, lifecycle, shutdown, graceful, signals]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Runtime Lifecycle

## Responsibility

The application runtime lifecycle across Flaggo services (`cmd/flaggo/main.go` for the backend and `cmd/cmd/flaggo-web/main.go` for the frontend) governs process startup, signal handling, degraded mode initialization, graceful shutdown, and resource cleanup.

```mermaid
sequenceDiagram
    participant OS as Operating System
    participant Main as Main / runServer
    participant Store as Store (Postgres/Memory)
    participant Server as HTTP Server (http.Server)

    OS->>Main: Process Start / Subcommand (serve, healthcheck, version)
    Main->>Main: Load Config & Initialize Logger
    alt Store: memory
        Main->>Store: store.NewMemory()
        Main->>Main: SetReady(true), Register FlagsHandler
    else Store: postgres
        Main->>Store: store.NewPostgres()
        alt Connection / Migration Failure
            Main->>Main: SetReady(false), Log Error (Degraded Mode)
        else Success
            Main->>Store: st.Migrate()
            Main->>Main: SetReady(true), Register FlagsHandler
        end
    end
    Main->>Server: httpx.NewRouter() & ListenAndServe() (goroutine)
    Note over Main,Server: Server accepts traffic

    OS->>Main: SIGINT / SIGTERM
    Main->>Main: Shutdown Signal Received
    Main->>Main: SetReady(false) (fail readiness probes)
    Main->>Server: srv.Shutdown(context.WithTimeout(ShutdownTimeout))
    Note over Server: Drain in-flight requests within timeout
    Main->>Store: st.Close() (if initialized)
    Main->>OS: Process Exit (0)
```

## Startup Sequence and Initialization

When `flaggo` starts (`repo://cmd/flaggo/main.go`), it processes CLI subcommands (`serve`, `healthcheck`, `version`) and defaults to `serve` when invoked without arguments or with `serve`.

1. **Configuration Loading**: Loads environment configuration via `config.Load()`. If configuration loading fails, the process panics (`repo://cmd/flaggo/main.go#L46-L49`).
2. **Structured Logging**: Initializes a JSON structured logger (`slog.Logger`) configured with the specified log level (`debug`, `info`, `warn`, `error`) and registers it as the default logger (`repo://cmd/flaggo/main.go#L51-L52`, `#L116-L131`).
3. **Observability & Health**: Initializes default Prometheus metrics and a health handler (`httpx.NewHealthHandler()`) (`repo://cmd/flaggo/main.go#L54-L55`).
4. **Storage & Degraded Mode Initialization**: Evaluates the configured store type (`cfg.Store`, typically `memory` or `postgres`):
   - **Memory Store**: Initializes an in-memory store (`store.NewMemory()`), marks readiness as true (`health.SetReady(true)`), and instantiates the `FlagsHandler` (`repo://cmd/flaggo/main.go#L64-L69`).
   - **Postgres Store**: Connects via `store.NewPostgres()`. If `DATABASE_URL` is unset or connection fails, the backend logs the error, marks readiness as false, and enters **degraded mode** (`repo://cmd/flaggo/main.go#L70-L79`). If connection succeeds, it runs migrations (`st.Migrate()`). If migration fails, it logs the error, closes the partial store handle, sets readiness false, and enters degraded mode (`repo://cmd/flaggo/main.go#L80-L88`). Otherwise, it sets readiness true and registers the flags handler (`repo://cmd/flaggo/main.go#L89-L92`).
5. **Router and HTTP Server Setup**: Builds the HTTP router via `httpx.NewRouter(httpx.Deps{...})` (`repo://internal/http/router.go`), which wires up `/healthz`, `/readyz`, `/metrics`, and conditional flag routes when the store is available, wrapped in middleware (request ID, recovery, logging, metrics). Configures an `http.Server` with configured `ReadTimeout` and `WriteTimeout` (`repo://cmd/flaggo/main.go#L94-L108`).
6. **Server Startup**: Spawns `srv.ListenAndServe()` in a background goroutine. Any error other than `http.ErrServerClosed` logs a fatal error and exits with status 1 (`repo://cmd/flaggo/main.go#L110-L116`).

## Degraded Mode

When the backend runs without a functioning Postgres database (due to missing connection parameters, connectivity failure, or migration error), it continues running rather than crashing. In this degraded state:
- The `/healthz` liveness probe remains OK.
- The `/readyz` readiness probe reports unready (`503 Service Unavailable`).
- Flag management endpoints are omitted from the router.
- Observability and metrics endpoints remain operational.

## Graceful Shutdown and Signal Handling

The main goroutine blocks waiting for termination signals (`syscall.SIGINT` or `syscall.SIGTERM`) on a buffered signal channel (`repo://cmd/flaggo/main.go#L118-L122`).

Upon receiving a shutdown signal:
1. Logs the received signal (`repo://cmd/flaggo/main.go#L123-L124`).
2. Immediately marks readiness as false (`health.SetReady(false)`) so load balancers and orchestrators stop routing new traffic to the instance (`repo://cmd/flaggo/main.go#L127`).
3. Creates a shutdown context with a timeout bounded by `cfg.ShutdownTimeout` (defaulting typically to 10s) (`repo://cmd/flaggo/main.go#L126`).
4. Invokes `srv.Shutdown(ctx)` to gracefully drain active HTTP connections within the timeout budget (`repo://cmd/flaggo/main.go#L128-L130`).
5. Closes the storage backend (`st.Close()`) if initialized (`repo://cmd/flaggo/main.go#L131-L133`).
6. Logs successful shutdown completion (`repo://cmd/flaggo/main.go#L134`).

## Frontend Lifecycle

The frontend (`cmd/flaggo-web/main.go`) follows an analogous lifecycle pattern:
- Loads configuration, sets up JSON structured logging, metrics, and builds the frontend web handler pointing to `BACKEND_URL` (`repo://cmd/flaggo-web/main.go#L49-L74`).
- Starts the `http.Server` in a background goroutine (`repo://cmd/flaggo-web/main.go#L76-L89`).
- Blocks on `SIGINT` / `SIGTERM`, performs graceful shutdown via `srv.Shutdown(ctx)` with `ShutdownTimeout`, and exits (`repo://cmd/flaggo-web/main.go#L91-L105`).

## Related

- [Architecture Overview](../architecture/overview.md)
- [Health and Readiness](../operations/health-and-readiness.md)
