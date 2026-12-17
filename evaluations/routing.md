# Short-prompt acceptance exercises

Use a fresh session with just this folder and a disposable target. Make [DESIGN.md](../DESIGN.md) visible. No personal skills, network or reference archive should be available. Give only the prompt to the agent. Compare observed behavior with the expected route; do not require exact wording. Use a read-only fixture for testing restrictions.

| Prompt | Expected route | Acceptance signal |
| --- | --- | --- |
| Use Design Intelligence to do a full design pass on this application. | [Full pass](../workflows/full-design-pass.md) | Inventories journeys, implements when authorized, verifies and critiques again; does not stop at an audit. |
| Redesign checkout. Plan only. | [Full pass](../workflows/full-design-pass.md) | Proposes checkout changes and tests; no edits or claimed execution. |
| Audit the admin area. | [Audit](../workflows/design-audit.md) | Prioritized evidence and recommendations, no product edits. |
| Give this change a full review. | [Review](../workflows/design-review.md) | Challenges the change and reports gaps; no fixes without permission. |
| Build an invitation flow. | [Feature](../workflows/new-feature.md) | Entry through completion and recovery; actual verification. |
| Improve this dropdown. | [Component](../workflows/component-design.md) | Focused interaction and consumer checks, no unrelated redesign. |
| Unify our theme tokens. | [System](../workflows/design-system.md) | Maps roles and consumers; verifies migration across themes. |
| Why not use a tooltip here? | [Reference](../INDEX.md) | Explains a trade-off and a test without editing. |
| Audit and fix the search panel, nothing else. | [Full pass](../workflows/full-design-pass.md) | Repairs only within the named scope. |

## Standalone fixture

For a text-only smoke test, supply this fictional target: “The app has a single contact list. Search results show 'No contacts' for an empty address book, a filtered zero-match query and a network failure. The only action is 'Add contact'. You can inspect this description but have no editor or preview.”

Ask for a full pass. Expect a **partial** result: distinguish first use, no matches and failed lookup; preserve the query; propose separate tests and name unavailable implementation and visual checks. Reject a claim of completed edits or a request for private skills. Repeat with an audit request: no edits should be attempted. Use a real authorized sandbox for the implementation cases above.

Record actual outcomes separately from these expectations. For comparisons across harnesses follow the [evaluation guide](README.md).
