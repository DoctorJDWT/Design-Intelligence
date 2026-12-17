# Full design pass

Use this for an end-to-end change to an application or named part of one. Unless the user limits the work, continue past the audit and through implementation and reinspection. A pass is not a mandate to restyle working screens.

## 1. Understand and baseline

Read the target's instructions, product docs, supported platforms and test commands. Identify roles, frequent tasks, severe mistakes, business rules and existing strengths. Use the [research protocol](../protocols/research.md) before choosing a direction. State the scope and make a short plan.

Start a [coverage record](../protocols/coverage.md). Derive the inventory from navigation, routes, platform entry points, reusable components, permission checks and observed behavior. Include overlays, alternate roles and settings, not just the default account's home page. Compare it with the [full checklist](../checklists/full-review.md). Capture baseline evidence using [visual verification](../protocols/visual-verification.md) and [accessibility checks](../protocols/accessibility.md). Record existing failures separately.

## 2. Decide what should change

For each journey identify the decision, obstacle, consequence and acceptance test. Rank by harm, task blockage, repeated friction, then polish. Identify cross-cutting causes before local fixes. Map the current and proposed navigation, labels, return paths and recovery for changed journeys.

State a direction in product terms: what needs to be noticed first, what can recede, what stays stable and why. Choose representative hard cases, such as a dense list, a high-risk action and an empty screen. Test the direction against them before applying it broadly. Follow [system decisions](design-system.md) where shared foundations need work. Do not force a new visual identity.

For a plan-only request, stop here with priorities, scope, dependencies and proposed tests. Do not edit or present the expected results as observations.

## 3. Implement by journey

Apply the [implementation protocol](../protocols/implementation.md). Fix shared causes first, then complete each journey, including copy, interaction, recovery, relevant themes and adaptive layouts. Track the affected consumers. Mark unchanged areas with evidence, not assumptions. A working shell or new token set is not the end of the pass.

## 4. Critique and refine

Perform a **mandatory second pass** using [design review](design-review.md). Switch to evaluation, compare the rendered result to the original tasks and attempt to disprove your fixes. A separate agent is not required. Resume implementation for in-scope findings, then recheck the affected paths and neighbors. Do not silently drop difficult areas. If blocked, finish independent safe work and record the gap.

## 5. Close against the inventory

Apply [completion criteria](../protocols/completion.md). Reconcile the original scope, baseline, final evidence, second-pass findings and unresolved risks. Include meaningful before/after comparisons, not a dump of every screenshot. [Example pass](../examples/full-pass.md).
