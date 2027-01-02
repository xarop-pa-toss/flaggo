---
type: evaluation-logic
title: Flag Evaluation
description: In-memory flag evaluation algorithm including kill switch, enabled state, and deterministic rollout hashing by user key.
tags: [evaluation, rollout, kill-switch, hashing]
verified:
  - by: openwiki/0.9.0
    at: 2027-01-02T15:01:54.092Z
sources:
  - id: openwiki-source-1272ca1baf6d0cd9ea048363
    resource: repo://internal/eval/eval_test.go
  - id: openwiki-source-9ef53414007a0bac3914ddd2
    resource: repo://internal/eval/eval.go
generated: { by: "openwiki/0.9.0", at: "2027-01-02T15:01:54.092Z" }
---

# Flag Evaluation

## Responsibility

`internal/eval/eval.go` implements `Evaluate(flag, userKey) bool`, the single
function that decides whether a flag is on for a given user [repo://internal/eval/eval.go#L11-L15].
It executes entirely in the data plane client in memory, operating on cached flag definitions without server roundtrips.

## Evaluation Algorithm

The evaluation follows a strict precedence order (kill switch -> enabled state -> 100%/0% rollout -> deterministic hashing).

```mermaid
flowchart TD
    Start([Evaluate flag, userKey]) --> CheckKill{f.KillSwitch is true?}
    CheckKill -- Yes --> ReturnFalse[Return false]
    CheckKill -- No --> CheckEnabled{f.Enabled is false?}
    CheckEnabled -- Yes --> ReturnFalse
    CheckEnabled -- No --> Check100{f.RolloutPercent >= 100?}
    Check100 -- Yes --> ReturnTrue[Return true]
    Check100 -- No --> Check0{f.RolloutPercent <= 0?}
    Check0 -- Yes --> ReturnFalse
    Check0 -- No --> HashStep[Hash flag.Name + : + userKey using FNV-32a]
    HashStep --> BucketStep[bucket = hash % 100]
    BucketStep --> CompareStep{bucket < f.RolloutPercent?}
    CompareStep -- Yes --> ReturnTrue
    CompareStep -- No --> ReturnFalse
```
*Figure: Decision flow for feature flag evaluation.*

1. **Kill Switch Check**: If `f.KillSwitch` is `true`, `Evaluate` immediately returns `false`, overriding all other settings [repo://internal/eval/eval.go#L16-L18].
2. **Enabled Check**: If `f.Enabled` is `false`, `Evaluate` returns `false` [repo://internal/eval/eval.go#L19-L21].
3. **Rollout Bounds**:
   - If `f.RolloutPercent >= 100`, it returns `true` [repo://internal/eval/eval.go#L22-L24].
   - If `f.RolloutPercent <= 0`, it returns `false` [repo://internal/eval/eval.go#L25-L27].
4. **Deterministic Hashing**: For intermediate rollout percentages (0 < `RolloutPercent` < 100), the algorithm computes an FNV-32a hash over the concatenation of the flag name, a colon delimiter (`:`), and the `userKey` [repo://internal/eval/eval.go#L28-L31]. It then takes `bucket = int(h.Sum32() % 100)` and returns `true` if `bucket < f.RolloutPercent` [repo://internal/eval/eval.go#L31-L32].

## Properties & Invariants

- **Deterministic**: Given the same flag name and user key, `Evaluate` consistently returns the exact same result across independent processes and restarts [repo://internal/eval/eval_test.go#L35-L42].
- **Kill Switch Precedence**: The kill switch strictly overrides both the enabled status and rollout percentages, providing an instant emergency shutoff capability [repo://internal/eval/eval.go#L16-L18].
- **Monotonic Rollout Expansion**: Because the hash bucket assignment for any user key is fixed for a given flag name, increasing `RolloutPercent` monotonically adds eligible users without changing the status of previously included users.
- **Pure & Side-Effect Free**: Evaluation requires no database access, network calls, or shared state mutation.

## Testing

`internal/eval/eval_test.go` verifies correctness across edge cases:
- `TestEvaluate` checks disabled flags, kill switches, 0%, and 100% rollout bounds [repo://internal/eval/eval_test.go#L10-L24].
- `TestEvaluateDeterministic` confirms repeat evaluations for the same user key produce identical results [repo://internal/eval/eval_test.go#L35-L43].
- `TestEvaluateDistribution` validates statistical distribution over large sample sizes for percentage rollouts [repo://internal/eval/eval_test.go#L45-L54].

See [Test Strategy](../testing/test-strategy.md) for broader test execution guidelines.

## Related

- [Flag Model](../domain/flag-model.md)
- [Data Plane Client](../client/data-plane-client.md)
