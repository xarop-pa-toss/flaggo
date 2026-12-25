---
type: client-example
title: Data Plane Client
description: Polling client example that fetches flags and evaluates them in memory, printing state changes without restart.
tags: [client, data-plane, polling, evaluation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Data Plane Client

The data plane client (`examples/client/main.go`) acts as a reference data plane application. It polls the control plane periodically, evaluates feature flags locally in memory for a configured user key, and prints state changes as they happen without requiring process restarts.

```mermaid
sequenceDiagram
    participant CP as Control Plane API
    participant DP as Data Plane Client (examples/client)
    participant Eval as Local Eval (internal/eval)

    loop Every POLL_INTERVAL
        DP->>CP: GET /flags (or GET /flags/{name})
        CP-->>DP: Return flag definition(s)
        loop For each flag
            DP->>Eval: Evaluate(flag, userKey)
            Eval-->>DP: bool (effective state)
        end
        Note over DP: Compare with previous state<br/>Print [state] or [CHANGE]
    end
```

## Responsibilities and Architecture

- **Decoupled Release**: Demonstrates that client applications evaluate flags locally in memory based on definitions fetched from the control plane. The control plane stores and serves flag configurations, but does not participate in request-time evaluation.
- **Polling Loop**: Periodically requests the flag collection or a single filtered flag from the control plane API.
- **Local Evaluation**: Uses `internal/eval` to compute whether a flag is active for a given user key using kill-switch logic, enablement flags, and deterministic percentage rollouts via FNV-32a hashing.

## Control Flow and Operation

1. **Initialization**: Reads configuration from environment variables (`CONTROL_PLANE_URL`, `POLL_INTERVAL`, `USER_KEY`, and optional `FLAG_NAME`).
2. **Fetch**: Issues an HTTP `GET` request to `${CONTROL_PLANE_URL}/flags` (or `/flags/{FLAG_NAME}` if filtered).
3. **Sort & Evaluate**: Sorts fetched flags alphabetically by name, then iterates over each flag to execute `eval.Evaluate(f, userKey)`.
4. **Change Detection**:
   - On first observation of a flag, logs `[state]` with current status and details (`enabled`, `rollout`, `kill`).
   - On subsequent polls, if the effective evaluation result differs from the previous tick, logs a `[CHANGE]` record showing `from -> to` along with updated flag details.
5. **Retry on Failure**: Network errors or non-200 responses are logged as `[poll error]`, and the client sleeps for the poll interval before retrying.

## Configuration Options

| Environment Variable | Default | Description |
|----------------------|---------|-------------|
| `CONTROL_PLANE_URL` | `http://localhost:8080` | Base URL of the control plane API. |
| `POLL_INTERVAL` | `2s` | Duration between successive polling requests. |
| `USER_KEY` | `demo-user` | User identifier used for deterministic rollout bucket evaluation. |
| `FLAG_NAME` | *(none)* | Optional flag name to filter requests (`GET /flags/{name}`). |

## Related Pages

- [Flag Evaluation](../evaluation/flag-evaluation.md)
- [Flag Model](../domain/flag-model.md)
