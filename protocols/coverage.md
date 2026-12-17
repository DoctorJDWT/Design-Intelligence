# Coverage and continuity

For a small change use a short list. For a broad pass maintain the following record in working context or an approved scratch location. No tracker or generated file is required. Keep customer data, secrets and private captures out of reports.

## Compact record

```text
Target / build / user intent / authorized changes:
Roles / platforms / inputs / themes / exclusions:
Guidance reviewed / applicable decisions / exclusions:
ID | journey + role | state / surface | condition | baseline | expected | result | evidence | next step
Findings: ID | impact | proposed fix | owner or blocker | retest
Next checkpoint: completed IDs / open IDs / next action
```

1. Build the inventory before prioritizing. Include entry points, alternate paths, dialogs, permissions, relevant states and recovery. Add newly discovered rows. Split conditions when behavior or evidence differs.
2. Use **pass** for observed expected behavior, **fail** for a reproduced mismatch, **not tested** for missing evidence and **not applicable** only with a reason. An unavailable device is not the same as an unsupported device. Keep baseline and final results distinct.
3. Cover each critical journey end to end. Cross risky changes with the affected roles, themes, states and inputs. For lower-risk combinations state what was sampled and why; never extrapolate a pass to an untested combination.
4. At each checkpoint preserve completed work, unresolved findings and next tests. After context loss re-establish the target and current state before continuing. If evidence is lost, mark the check unverified. Do not assume a record persists between sessions.
5. Reconcile every original row before [completion](completion.md). Report counts with a clear denominator and exclusions. If scope grows, include new rows rather than replacing earlier failures.
