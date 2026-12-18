---
type: client-example
title: Data Plane Client
description: Polling data plane client library and reference implementation that fetches flags and evaluates them locally in memory for given user keys.
tags: [client, data-plane, polling, evaluation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Data Plane Client

## Responsibility

The data plane client library and reference implementation (`examples/client/main.go`) demonstrates how edge and downstream applications consume the Flaggo control plane. It polls flag definitions from the control plane API, evaluates them locally in memory for specific user contexts, and detects state changes without requiring process restarts.

## Architecture and Control Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client as Data Plane Client (examples/client/main.go)
    participant CP as Control Plane (`GET /flags`)
    participant Eval as Local Evaluator (`internal/eval`)

    loop Every POLL_INTERVAL (default 2s)
        Client->>CP: GET /flags (or GET /flags/{name})
        CP-->>Client: []model.Flag (JSON)
        Note over Client: Sort flags alphabetically by name
        loop For each Flag
            Client->>Eval: eval.Evaluate(flag, userKey)
            Eval-->>Client: bool (effective state)
            Note over Client: Compare with previous state
            alt First observation
                Client->>Client: Print [state] ON / OFF + details
            else State flipped
                Client->>Client: Print [CHANGE] old -> new + details
            end
        end
        Client->>Client: Sleep(POLL_INTERVAL)
    end
```

## Polling and Reference Loop

The reference data plane (`examples/client/main.go`) operates as a continuous polling daemon:
1. **Environment Initialization**: Reads configuration parameters from environment variables (`CONTROL_PLANE_URL`, `POLL_INTERVAL`, `USER_KEY`, and optional `FLAG_NAME`).
2. **Fetch Phase**: Requests the complete flag collection (`GET /flags`) or a specific flag (`GET /flags/{name}`) using `http.Get`. Non-200 status codes or connection errors are caught, logged as `[poll error]`, and retried after `POLL_INTERVAL`.
3. **Sorting**: Flags are sorted alphabetically by `Name` (`sort.Slice`) to ensure consistent console output ordering across polls.
4. **Local Evaluation**: For each fetched flag, the client invokes `eval.Evaluate(flag, userKey)` locally.
5. **Change Detection**: The client tracks previous states in memory (`prev` and `seen` maps). On the first observation of a flag, it logs `[state]`. On subsequent polls, if the effective evaluation result flips (`prev[f.Name] != on`), it logs a `[CHANGE]` line detailing the transition (`OFF -> ON` or `ON -> OFF`) along with flag metadata (`enabled`, `rollout`, `kill switch`).

## Local Evaluation Integration

Unlike traditional centralized flagging architectures where every evaluation requires a round-trip to a server, Flaggo separates control and data planes:
- **Server Role**: The control plane backend (`cmd/flaggo`) only stores and serves flag definitions via JSON REST endpoints. It never evaluates flags for user keys.
- **Client Role**: The data plane client imports `internal/eval` to run the evaluation algorithm locally. This ensures ultra-low latency, zero per-evaluation network overhead, and continuous flag availability even if network connectivity to the control plane temporarily drops.

See [Flag Evaluation](../evaluation/flag-evaluation.md) for details on the FNV-32a rollout hashing, kill switch, and deterministic bucket assignment.

## Configuration Options

The reference data plane client is configured via environment variables:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `CONTROL_PLANE_URL` | `http://localhost:8080` | Base URL of the Flaggo control plane backend. |
| `POLL_INTERVAL` | `2s` | Duration between flag synchronization polls. |
| `USER_KEY` | `demo-user` | Unique user identifier used for deterministic rollout evaluations. |
| `FLAG_NAME` | *(empty)* | Optional filter to poll and evaluate a single specific flag instead of all flags. |

## Related

- [Request Flow](../architecture/request-flow.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
