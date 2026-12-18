---
type: runtime-lifecycle
title: Runtime Lifecycle
description: Application startup, degraded mode, graceful shutdown on SIGINT and SIGTERM, and resource cleanup for Flaggo services.
tags: [runtime, lifecycle, shutdown, graceful, startup, signals]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-4cae579004db10634e547e3a
    resource: repo://cmd/flaggo-web/main.go
  - id: openwiki-source-693bc5f0b4443bd18cfa76b4
    resource: repo://cmd/flaggo/main.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Runtime Lifecycle

## Responsibility

The `cmd/flaggo/main.go` (`runServer`) and `cmd/flaggo-web/main.go` entrypoints own the complete process lifecycle for Flaggo services, managing configuration loading, logger initialization, HTTP server startup, signal handling, graceful shutdown, and resource cleanup.

```mermaid
stateDiagram-v2
    [*] --> LoadingConfig: Process Start
    LoadingConfig --> StoreInit: Config Loaded
    StoreInit --> DegradedMode: Store Init Failed / Missing URL
    StoreInit --> Ready: Store Initialized & Migrated
    DegradedMode --> ListenHTTP: Start HTTP Server
    Ready --> ListenHTTP: Start HTTP Server
    ListenHTTP --> Running: Server Listening
    Running --> GracefulShutdown: SIGINT / SIGTERM Received
    GracefulShutdown --> Closed: server.Shutdown & Store Closed
    Closed --> [*]
```
Figure 1: Service lifecycle state machine from configuration loading through HTTP serving to graceful shutdown and resource cleanup.

## Backend Startup & Initialization (`cmd/flaggo`)

The backend control plane (`cmd/flaggo`) executes the following initialization sequence in `runServer`:

1. **Configuration & Logging**: Loads application configuration via `config.Load()` (panicking if configuration is invalid) [repo://cmd/flaggo/main.go#L51-L54] and initializes a structured JSON logger (`slog`) with the configured log level [repo://cmd/flaggo/main.go#L56-L57].
2. **Metrics & Health Handler**: Instantiates default Prometheus metrics and a health handler (`httpx.NewHealthHandler()`) [repo://cmd/flaggo/main.go#L59-L60].
3. **Storage Selection & Degraded Mode**: Evaluates the configured store type (`memory` or `postgres`):
   - **`memory`**: Initializes an in-memory store, marks health readiness as `true`, and sets up the `FlagsHandler` [repo://cmd/flaggo/main.go#L68-L73].
   - **`postgres`**: Connects to PostgreSQL using `DATABASE_URL`. If the connection or database migration (`st.Migrate`) fails, or if `DATABASE_URL` is empty, the backend logs the error, marks readiness as `false`, closes any partial store handles, and continues running in **degraded mode** (serving health and metrics endpoints only) [repo://cmd/flaggo/main.go#L74-L96].
4. **Router & Server Construction**: Constructs the HTTP router via `httpx.NewRouter` and builds an `http.Server` with configured port and read/write timeouts [repo://cmd/flaggo/main.go#L98-L113].
5. **Listener Spawn**: Spawns `srv.ListenAndServe()` in a background goroutine, logging errors unless the server was intentionally closed [repo://cmd/flaggo/main.go#L115-L121].

## Frontend Startup (`cmd/flaggo-web`)

The frontend control plane gateway (`cmd/flaggo-web`) follows a parallel initialization pattern in `runServer`:
1. Loads configuration and initializes structured logging [repo://cmd/flaggo-web/main.go#L50-L57].
2. Determines the backend API destination via `BACKEND_URL` (defaulting to `http://api:8080`) [repo://cmd/flaggo-web/main.go#L59].
3. Instantiates metrics and creates the frontend handler (`web.NewHandler`), terminating with an error log if handler initialization fails [repo://cmd/flaggo-web/main.go#L61-L71].
4. Starts the `http.Server` in a background goroutine [repo://cmd/flaggo-web/main.go#L73-L86].

## Signal Handling & Graceful Shutdown

Both backend and frontend services block on an OS signal channel waiting for `syscall.SIGINT` or `syscall.SIGTERM`:

```mermaid
sequenceDiagram
    participant OS as Operating System
    participant Main as Main Goroutine
    participant Health as Health Handler
    participant HTTP as HTTP Server
    participant Store as Store / Database

    OS->>Main: SIGINT / SIGTERM Signal
    Main->>Main: Log shutdown signal received
    Main->>Health: SetReady(false) [Backend only]
    Main->>HTTP: server.Shutdown(ctx with ShutdownTimeout)
    HTTP->>HTTP: Complete in-flight requests within timeout budget
    HTTP-->>Main: Server closed
    Main->>Store: st.Close() [Backend only]
    Main-->>OS: Process exits cleanly
```
Figure 2: Sequence of actions during graceful shutdown upon receiving SIGINT or SIGTERM.

1. **Signal Reception**: Upon receiving `SIGINT` or `SIGTERM`, the process logs the signal event [repo://cmd/flaggo/main.go#L123-L126, repo://cmd/flaggo-web/main.go#L88-L91].
2. **Readiness Demotion (Backend)**: The backend immediately sets readiness to `false` (`health.SetReady(false)`), causing Kubernetes readiness probes or load balancers to route traffic away before connections drain [repo://cmd/flaggo/main.go#L129].
3. **Context Timeout**: Creates a context with timeout bound to `ShutdownTimeout` (defaulting to 10 seconds) [repo://cmd/flaggo/main.go#L128, repo://cmd/flaggo-web/main.go#L93].
4. **Server Shutdown**: Calls `srv.Shutdown(ctx)`, allowing active in-flight requests to complete within the timeout budget [repo://cmd/flaggo/main.go#L130-L132, repo://cmd/flaggo-web/main.go#L94-L96].
5. **Resource Cleanup (Backend)**: Closes the database/storage connection (`st.Close()`) to release connection pools and cleanup persistent resources [repo://cmd/flaggo/main.go#L133-L135].
6. **Exit**: Logs successful stoppage and exits.

## Related

- [Overview](../architecture/overview.md)
- [Health and Readiness](../operations/health-and-readiness.md)
- [Environment Configuration](../configuration/environment.md)
- [Storage Layer](../storage/storage-layer.md)
