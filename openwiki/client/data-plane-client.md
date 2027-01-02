---
type: client-example
title: Data Plane Client
description: Polling client example that fetches flags and evaluates them in memory, printing state changes without restart.
tags: [client, data-plane, polling, evaluation]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-25b53892bc5b00be5d8f0155
    resource: repo://examples/client/main.go
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Data Plane Client

## Responsibility

The data plane client (`examples/client/main.go`) is the reference implementation of a feature flag data plane client in Flaggo. It periodically polls the control plane API, evaluates every retrieved flag in memory for a designated user key, and prints state updates or live transition changes (`[CHANGE]`) whenever an evaluated flag flips its effective state. This demonstrates the decoupling of deployment from feature release, allowing flag toggles performed in the control plane dashboard to take effect in downstream services without restarting them.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Parse error on line 21: ... POLL_INTERVAL } Expecting '()', 'SOLID_OPEN_ARROW', 'DOTTED_OPEN_ARROW', 'SOLID_ARROW', 'SOLID_ARROW_TOP', 'SOLID_ARROW_BOTTOM', 'STICK_ARROW_TOP', 'STICK_ARROW_BOTTOM', 'SOLID_ARROW_TOP_DOTTED', 'SOLID_ARROW_BOTTOM_DOTTED', 'STICK_ARROW_TOP_DOTTED', 'STICK_ARROW_BOTTOM_DOTTED', 'SOLID_ARROW_TOP_REVERSE', 'SOLID_ARROW_BOTTOM_REVERSE', 'STICK_ARROW_TOP_REVERSE', 'STICK_A -->
```text
sequenceDiagram
    participant Client as Data Plane Client (<br/>examples/client/main.go)
    participant Eval as Evaluation Engine (<br/>internal/eval)
    participant CP as Control Plane API (<br/>GET /flags)

    loop Every POLL_INTERVAL
        Client->>CP: HTTP GET /flags (or /flags/{name})
        CP-->>Client: JSON []model.Flag
        Note over Client: Sort flags alphabetically by name
        loop For each flag
            Client->>Eval: eval.Evaluate(flag, userKey)
            Eval-->>Client: bool (on/off)
            Note over Client: Compare with previous state
            alt First observation
                Client-->>Client: Print [state]
            else State changed
                Client-->>Client: Print [CHANGE] old -> new
            end
        end
        Client->>Client: Sleep POLL_INTERVAL
    }
```

## Control Flow & Polling Loop

1. **Initialization**: Reads configuration from environment variables (`CONTROL_PLANE_URL`, `POLL_INTERVAL`, `USER_KEY`, and optional `FLAG_NAME`).
2. **Polling**: Enters an infinite loop where it requests flag definitions from the control plane:
   - If `FLAG_NAME` is set, calls `GET /flags/{name}` to fetch a single flag model (`repo://examples/client/main.go#L81`).
   - Otherwise, calls `GET /flags` to fetch the complete slice of flags (`repo://examples/client/main.go#L77`).
3. **Error Handling**: If an HTTP request fails or returns a non-200 status code, the client logs a `[poll error]` message, sleeps for the remainder of `POLL_INTERVAL`, and retries (`repo://examples/client/main.go#L43-L47`). If no flags are defined yet, it logs a waiting notification (`repo://examples/client/main.go#L52-L54`).
4. **Sorting & Evaluation**: Flags are sorted alphabetically by name using `sort.Slice` to ensure stable output ordering (`repo://examples/client/main.go#L50`). For each flag, the client invokes local evaluation (`repo://examples/client/main.go#L57`).
5. **Change Detection**: The client maintains two in-memory maps: `seen` (tracking whether a flag has been observed) and `prev` (recording the previous evaluation boolean per flag name).
   - If a flag is seen for the first time, it logs `[state] <name> <ON/OFF> (<details>)` (`repo://examples/client/main.go#L69-L72`).
   - If the evaluated boolean state differs from `prev[f.Name]`, it logs a prominent `[CHANGE]` line detailing the transition (`[CHANGE] <name> OFF -> ON (...)`), enabling live observation during demos or testing (`repo://examples/client/main.go#L61-L68`).

## Local Evaluation

All flag evaluation logic executes entirely client-side via `internal/eval` (`repo://internal/eval/eval.go`). The server acts strictly as a control plane store and distribution API; it never performs user-specific evaluations. 

Evaluation takes into account:
- **Kill Switch**: If active, forces the flag off regardless of rollout or enabled status.
- **Enabled State**: If disabled, evaluates to false.
- **Rollout Percentage**: Performs a deterministic hash-based rollout calculation against the provided `USER_KEY`.

See the [Flag Evaluation](../evaluation/flag-evaluation.md) documentation for complete details on the evaluation algorithm.

## Configuration & Environment Variables

The client is fully configured via environment variables:

| Environment Variable | Default | Description |
| :--- | :--- | :--- |
| `CONTROL_PLANE_URL` | `http://localhost:8080` | Base URL of the control plane API. |
| `POLL_INTERVAL` | `2s` | Duration between successive polling attempts (parsed via `time.ParseDuration`). |
| `USER_KEY` | `demo-user` | The user identifier evaluated against rollout percentages. |
| `FLAG_NAME` | *(empty)* | Optional flag name filter to poll a single flag via `GET /flags/{name}` instead of the full list. |

## Related Pages

- [Control Plane API](../api/control-plane-api.md)
- [Flag Evaluation](../evaluation/flag-evaluation.md)
- [Environment Configuration](../configuration/environment.md)
- [Flag Domain Model](../domain/flag-model.md)
