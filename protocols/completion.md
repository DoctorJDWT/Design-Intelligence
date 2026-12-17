# Completion and handoff

Return the result in the conversation unless a different deliverable is requested. Do not generate a report tree for a small fix.

## Decide what can be claimed

- **Reference or proposal:** answer the question, explain a trade-off and provide a way to test it. Do not claim implementation.
- **Audit or review:** identify the examined scope, evidence, prioritized findings and suggested tests. An audit can be complete while the product has defects. Missing required observations make it partial. No edits are implied.
- **Implementation:** reconcile intended changes with the actual diff and acceptance tests. Require inspection of the rendered outcome, applicable input and accessibility checks, relevant build/test results, a distinct second critique, fixes and rechecks. Distinguish new failures from baseline failures. A build alone is not sufficient.
- **Full pass:** also require an accounted-for inventory, research decisions, before/after evidence, shared-component checks and end-to-end verification of in-scope journeys. Identify deliberately preserved behavior. Do not count an audit or a first draft as a finished pass.

If a required task or check remains open, mark the outcome **partial**. If nothing can proceed, say **blocked**. Name the constraint, what was attempted and the smallest next step. A failed acceptance test remains a failure even if another test passed. Never claim work by a tool or reviewer that did not participate.

## Short report format

```text
Outcome: complete / partial / blocked, and scope
Result: most important user-visible change or finding
Evidence: baseline -> final observation, environment and checks run
Coverage: verified, failed, untested and excluded with reasons
Second pass: issue found -> fix -> recheck, or what was challenged
Remaining: specific risks, blockers and next verification step
```

Omit irrelevant fields. For large jobs group by journey; for a focused fix a few sentences suffice. Keep preference, verified behavior and hypotheses distinct.
