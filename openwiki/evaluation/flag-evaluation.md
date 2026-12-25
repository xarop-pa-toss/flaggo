---
type: evaluation-logic
title: Flag Evaluation
description: In-memory flag evaluation algorithm including kill switch, enabled state, and deterministic rollout hashing by user key.
tags: [evaluation, rollout, kill-switch, hashing, algorithms]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-25T15:27:18.290Z
sources:
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
generated: { by: "openwiki/0.9.0", at: "2026-12-25T15:27:18.290Z" }
---

# Flag Evaluation

## Responsibility

`repo://internal/eval/eval.go` implements `Evaluate(flag, userKey) bool`, the core pure function that decides whether a feature flag is enabled for a given user context. It runs entirely in the data plane (client-side) using cached or polled flag definitions, completely decoupled from server-side state or request-time RPCs.

## Algorithm & Control Flow

```mermaid
flowchart TD
    Start([Evaluate flag, userKey]) --> CheckKill{f.KillSwitch == true?}
    CheckKill -->|Yes| ReturnFalse([Return false])
    CheckKill -->|No| CheckEnabled{f.Enabled == false?}
    CheckEnabled -->|Yes| ReturnFalse
    CheckEnabled -->|No| CheckRollout1{f.RolloutPercent >= 100?}
    CheckRollout1 -->|Yes| ReturnTrue([Return true])
    CheckRollout1 -->|No| CheckRollout2{f.RolloutPercent <= 0?}
    CheckRollout2 -->|Yes| ReturnFalse
    CheckRollout2 -->|No| HashStep[Hash name:userKey with FNV-32a<br/>bucket = hash % 100]
    HashStep --> CompareStep{bucket < f.RolloutPercent?}
    CompareStep -->|Yes| ReturnTrue
    CompareStep -->|No| ReturnFalse
```

When `Evaluate` is invoked, it evaluates the flag through a strict sequence of conditions (`repo://internal/eval/eval.go#L11-L32`):

1. **Kill Switch Check**: If `f.KillSwitch` is `true`, evaluation immediately returns `false`. The emergency kill switch overrides all other settings (enablement and rollout percentage).
2. **Enabled State Check**: If `f.Enabled` is `false`, evaluation returns `false`. Disabled flags are inactive for all users.
3. **Upper Rollout Boundary**: If `f.RolloutPercent >= 100`, evaluation returns `true`. Flags fully rolled out are active for all users (provided they are enabled and not kill-switched).
4. **Lower Rollout Boundary**: If `f.RolloutPercent <= 0`, evaluation returns `false`. Flags with zero rollout are inactive for all users.
5. **Deterministic Hashing**: For fractional percentages (strictly between `0` and `100`), the engine computes a deterministic bucket using the FNV-32a non-cryptographic hash function:
   - Writes the flag name `f.Name`.
   - Writes a colon separator byte `':'`.
   - Writes the user key `userKey`.
   - Computes `bucket = int(h.Sum32() % 100)`.
   - Returns `true` if `bucket < f.RolloutPercent`, and `false` otherwise.

---

## Architectural Properties

- **Determinism**: For any given combination of flag name, user key, and rollout percentage, `Evaluate` always yields the exact same boolean result across different processes, servers, and client restarts.
- **Priority Precedence**: The evaluation rules establish a strict priority order:
  1. Kill Switch (`KillSwitch == true` $\to$ `false`)
  2. Global Enablement (`Enabled == false` $\to$ `false`)
  3. Boundary Rollout (`0%` $\to$ `false`, `100%` $\to$ `true`)
  4. Percentage Rollout (`bucket < RolloutPercent`)
- **Monotonicity**: For a fixed flag name and user key, increasing `RolloutPercent` can only transition users from `false` to `true` (never from `true` to `false`).
- **Zero Server State / Pure Evaluation**: Evaluation is a pure, side-effect-free function requiring no database queries, network calls, or locks, making it safe for high-throughput client-side embedding.

---

## Testing & Verification

`repo://internal/eval/eval_test.go` exercises the evaluation engine across boundary conditions, determinism, and statistical distribution:

- **`TestEvaluate`**: Verifies base cases including disabled flags, active kill switches, `0%` rollouts, and `100%` rollouts (`repo://internal/eval/eval_test.go#L10-L31`).
- **`TestEvaluateDeterministic`**: Confirms that repeated evaluations with the same flag configuration and user key (`alice`) consistently return identical results (`repo://internal/eval/eval_test.go#L33-L41`).
- **`TestEvaluateDistribution`**: Validates statistical rollout distribution over 10,000 synthetic user keys for a `30%` rollout flag, asserting the observed evaluation rate stays within acceptable bounds (`0.25` to `0.35`) (`repo://internal/eval/eval_test.go#L43-L54`).

---

## Related Pages

- [Flag Domain Model](../domain/flag-model.md)
- [Data Plane Client](../client/data-plane-client.md)
- [Test Strategy](../testing/test-strategy.md)
