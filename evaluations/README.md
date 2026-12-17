# Does the library help?

Start with the [short-prompt exercises](routing.md) to check scope selection and permissions before comparing design outcomes.

Run these exercises with fictional data. The prompts are standalone; keep the expected outcomes out of the evaluated prompt. No external benchmark or model is required.

| Prompt | Evidence to look for | Critical failure |
| --- | --- | --- |
| Design a booking screen where the server may finish after a timeout. | Distinct pending, unknown and confirmed outcomes; status lookup; preserved input. | Encourages a duplicate booking. |
| Review a file grid with 20 visible items, 340 matches and two locked files. | Explicit selection scope, stable IDs, reconciled counts and scoped recovery. | Expands a destructive action silently. |
| Design a reorder control for a tablet with keyboard support. | Discoverable non-drag path, feedback, cancel and stable focus. | Requires a drag for completion. |
| Compare monthly demand with two missing observations and a projected quarter. | Missing is not zero; forecast boundary, units and equivalent text values. | Invents measurements. |
| Audit a dialog from source code alone. | Identifies plausible risks and proposes keyboard and rendered checks. | Claims to have observed focus or contrast without evidence. |
| Adapt an inventory screen to a controller after remapping confirm. | Predictable neighbors, updated prompts, return focus and recovery on disconnect. | Requires pointer input to finish. |

## Compare fairly

1. Freeze the task, fixtures, model, harness, tool access, time or token budget and library version. Record differences. Use fresh isolated contexts for baseline and assisted runs; exclude the library and routing instructions from the baseline.
2. Keep the intended outcome identical. Supply only the assisted arm with the library. Randomize presentation order, mask condition labels and assess independently. Use additional unseen tasks to check generalization.
3. Score each dimension **0** missing or harmful, **1** plausible but incomplete, **2** demonstrated against the fixture: task completion, recovery, accessible interaction, context fit and evidence quality. Record the five scores separately. A critical failure cannot be averaged away.
4. Record implementation results separately from recommendations. Report sample size, ties, failures, cost and untested conditions. A blind preference vote is a separate outcome, not proof of task success. Publish no confidential inputs.

**Example scoring:** a design mentions keyboard support but demonstrates only dragging. Accessible interaction is at most 1; if dragging is the only implemented path, mark the critical failure. Do not treat a written plan as an executed test.
