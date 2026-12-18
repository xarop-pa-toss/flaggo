---
type: evaluation-logic
title: Flag Evaluation
description: In-memory flag evaluation algorithm including kill switch, enabled state, and deterministic rollout hashing by user key.
tags: [evaluation, rollout, kill-switch, hashing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-18T14:39:32.981Z
sources:
  - id: openwiki-source-1272ca1baf6d0cd9ea048363
    resource: repo://internal/eval/eval_test.go
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
generated: { by: "openwiki/0.9.0", at: "2026-12-18T14:39:32.981Z" }
---

# Flag Evaluation

## Responsibility

The feature flag evaluation engine (`internal/eval/eval.go`) provides the core `Evaluate(f model.Flag, userKey string) bool` function [repo://internal/eval/eval.go#L11-L32]. It executes entirely in the data plane (client runtime), operating on cached flag definitions without making server calls or maintaining mutable state [repo://internal/eval/eval.go#L11-L32].

## Evaluation Algorithm

The evaluation logic proceeds through a strict sequence of checks, returning early when any condition resolves the flag state:

```mermaid
flowchart TD
    Start([Evaluate f, userKey]) --> CheckKill{KillSwitch?}
    CheckKill -- Yes --> ReturnFalse[Return false]
    CheckKill -- No --> CheckEnabled{Enabled?}
    CheckEnabled -- No --> ReturnFalse
    CheckEnabled -- Yes --> CheckRolloutMax{RolloutPercent >= 100?}
    CheckRolloutMax -- Yes --> ReturnTrue[Return true]
    CheckRolloutMax -- No --> CheckRolloutMin{RolloutPercent <= 0?}
    CheckRolloutMin -- Yes --> ReturnFalse
    CheckRolloutMin -- No --> HashStep[Hash flag name and userKey with FNV-32a]
    HashStep --> BucketStep[Compute bucket = hash % 100]
    BucketStep --> CompareStep{bucket < RolloutPercent?}
    CompareStep -- Yes --> ReturnTrue
    CompareStep -- No --> ReturnFalse
```
*Figure 1: Control flow and decision precedence in flag evaluation.*

1. **Kill Switch Override**: If `f.KillSwitch` is `true`, evaluation immediately returns `false` [repo://internal/eval/eval.go#L15-L17]. The kill switch takes absolute precedence over enablement and rollout percentages.
2. **Enabled State**: If `f.Enabled` is `false`, evaluation returns `false` [repo://internal/eval/eval.go#L18-L20].
3. **Full Rollout Boundary**: If `f.RolloutPercent >= 100`, evaluation returns `true` [repo://internal/eval/eval.go#L21-L23].
4. **Zero Rollout Boundary**: If `f.RolloutPercent <= 0`, evaluation returns `false` [repo://internal/eval/eval.go#L24-L26].
5. **Deterministic Hashing**: For intermediate rollout percentages (between `1` and `99`), the engine hashes the concatenation of the flag name, a colon separator (`:`), and the `userKey` using FNV-32a (`hash/fnv`) [repo://internal/eval/eval.go#L27-L30]:
   ```go
   h := fnv.New32a()
   _, _ = h.Write([]byte(f.Name))
   _, _ = h.Write([]byte{':'})
   _, _ = h.Write([]byte(userKey))
   bucket := int(h.Sum32() % 100)
   ```
6. **Bucket Comparison**: Returns `true` if `bucket < f.RolloutPercent`, and `false` otherwise [repo://internal/eval/eval.go#L31].

## Key Properties

- **Determinism**: Evaluating the same flag and user key always yields identical results across processes and time [repo://internal/eval/eval_test.go#L37-L44].
- **Kill Switch Precedence**: Emergency disablement overrides all other configuration settings [repo://internal/eval/eval.go#L15-L17].
- **Monotonic Rollout**: Increasing `RolloutPercent` strictly expands the set of matching users for a given flag and user population [repo://internal/eval/eval.go#L31].
- **Side-Effect Free**: Evaluation is a pure function performing no network I/O, logging, or state mutation [repo://internal/eval/eval.go#L11-L32].

## Testing Strategy

Unit tests in `internal/eval/eval_test.go` verify:
- Boundary conditions (disabled flags, kill switch activation, 0% and 100% rollouts) [repo://internal/eval/eval_test.go#L14-L23].
- Deterministic evaluation consistency for repeated calls with the same user key [repo://internal/eval/eval_test.go#L37-L44].
- Statistical distribution of rollout percentages across simulated user populations (e.g., verifying a 30% rollout lands within expected error bounds) [repo://internal/eval/eval_test.go#L46-L54].

## Related Pages

- [Flag Model](../domain/flag-model.md)
- [Data Plane Client](../client/data-plane-client.md)
