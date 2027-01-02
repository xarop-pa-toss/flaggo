---
type: runtime-lifecycle
title: Runtime Lifecycle
description: Startup, degraded mode, graceful shutdown on SIGTERM, and resource cleanup for Flaggo services.
tags: [runtime, lifecycle, shutdown, graceful]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Runtime Lifecycle

## Responsibility

`cmd/flaggo/main.go` (`runServer`) and `cmd/flaggo-web/main.go` own process startup, command-line mode routing (`serve`, `healthcheck`, `version`), signal handling, graceful shutdown, and resource cleanup for both the Flaggo backend and web frontend services.

```mermaid
sequenceDiagram
    participant OS as Operating System
    participant Main as Main / runServer
    participant Store as Store (Postgres/Memory)
    participant Server as HTTP Server

    OS->>Main: Start process ([serve|healthcheck|version])
    Main->>Main: Load Config & JSON Logger
    alt Backend (flaggo)
        Main->>Store: Initialize Store (Memory or Postgres)
        alt Postgres Failure / Missing URL
            Main->>Main: Log error, set readiness = false (Degraded Mode)
        else Store OK
            Main->>Store: Run Migrations
            Main->>Main: Set readiness = true, mount FlagsHandler
        end
    else Frontend (flaggo-web)
        Main->>Main: Initialize Web Handler & Backend Proxy
    end
    Main->>Server: ListenAndServe() in goroutine
    OS->>Main: SIGINT / SIGTERM
    Main->>Main: Set readiness = false (backend)
    Main->>Server: Shutdown(ctx with ShutdownTimeout)
    Main->>Store: Close Store (if applicable)
    Main->>OS: Exit 0
```

## Command-Line Modes

Both `flaggo` and `flaggo-web` support three execution modes via `os.Args[1]`:
1. `serve` (or default when no argument is given): Launches the HTTP server and enters the full server lifecycle.
2. `healthcheck`: Executes an internal HTTP health probe against the local service endpoint (implemented in `healthcheck.go`).
3. `version`: Prints the build version (overridable via `-ldflags "-X main.version=..."`) and exits.

## Backend Startup (`cmd/flaggo/main.go`)

1. **Configuration & Logging**: Loads configuration via `config.Load()` and initializes a structured JSON slog logger with configured log levels (`debug`, `info`, `warn`, `error`).
2. **Observability & Health**: Initializes metrics via `observability.NewDefaultMetrics()` and a health handler via `httpx.NewHealthHandler()`.
3. **Storage & Degraded Mode**:
   - `memory`: Instantiates an in-memory store, marks readiness `true`, and mounts `FlagsHandler`.
   - `postgres`: Connects to PostgreSQL using `cfg.DatabaseURL` and executes schema migrations via `st.Migrate()`. If connection or migration fails (or `DATABASE_URL` is empty), logs the error, sets readiness `false`, and continues running in degraded mode.
4. **Router & Server**: Builds the HTTP router and spawns `srv.ListenAndServe()` inside a background goroutine.

## Frontend Startup (`cmd/flaggo-web/main.go`)

1. Loads configuration and initializes JSON logging.
2. Resolves `BACKEND_URL` (defaulting to `http://api:8080`).
3. Initializes metrics and creates the web application handler via `web.NewHandler()`. If initialization fails, exits with code 1.
4. Spawns `srv.ListenAndServe()` in a background goroutine.

## Graceful Shutdown & Signal Handling

Both services listen for `syscall.SIGINT` and `syscall.SIGTERM` signals via a signal channel:
1. **Signal Received**: Logs shutdown signal receipt.
2. **Readiness Withdrawal**: The backend immediately sets readiness to `false` via `health.SetReady(false)`, signaling load balancers and orchestrators that the instance is no longer accepting traffic.
3. **HTTP Server Shutdown**: Invokes `srv.Shutdown(ctx)` using a context with `cfg.ShutdownTimeout` (default 10s) to allow active in-flight requests to complete.
4. **Resource Cleanup**: Closes the database store connection if open.
5. **Exit**: Process terminates cleanly.

## Related

- [Environment Configuration](../configuration/environment.md)
- [Health and Readiness](../operations/health-and-readiness.md)
- [Storage Layer](../storage/storage-layer.md)
