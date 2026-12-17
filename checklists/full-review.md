# Full design review

Use this for a product or journey, not as a tax on every small edit. Start with the [decision principles](../PRINCIPLES.md) and open [articles](../INDEX.md) as needed.

## 1. Set boundaries

Name the build, roles, platforms, supported inputs, highest-cost mistakes and explicit exclusions. Inventory entry points and completion criteria. Use test data. Do not make real purchases, send messages or delete production records. Agree on what can be changed before editing.

## 2. Map coverage

Create one row per distinct journey and role. Split rows when outcomes differ. Mark each check **pass**, **fail**, **not tested** or **not applicable** with a reason. Do not turn unavailable evidence into a pass.

| Journey | Entry and intent | Completion | Interruption and recovery | Input and layout | Evidence |
| --- | --- | --- | --- | --- | --- |
| Example: editor invites a member | Member list | Pending invite visible | Retry after timeout | Keys, narrow viewport | Not tested: needs sandbox |

For every relevant row check:

- **Orientation:** direct entry, current location, next step, return path and initial focus.
- **Understanding:** first decision, wording, visible scope, units, hierarchy, typography, grouping and contrast.
- **Action:** labels, discoverability, selection, cancellation, irreversible consequences and prevention of duplicate work.
- **Time:** loading, empty, populated, stale, disabled, failed, partially completed, confirmed and late responses.
- **Access:** input alternatives, focus order, semantics, announcements, reduced motion and non-color cues. Test with actual assistive technology when available; a static inspection is not equivalent.
- **Adaptation:** narrow and wide layouts, intermediate sizes, large text, long translations, themes and real data extremes.
- **Continuity:** reload, back, resume, lost connection, permission changes and switching objects or accounts.
- **System fit:** consistent terminology, shared components, token use and platform conventions.

## 3. Prioritize and recheck

Prioritize harm or lost work, blocked tasks, recoverable friction, then preference. Keep likelihood and evidence separate from severity. Give each finding a reproduction, actual outcome, consequence, proposed change and acceptance test.

For implementation, capture a baseline, change the smallest responsible layer and repeat the same steps. Inspect rendered states after changes. Check one neighboring flow for regressions. For audit-only work, supply proposed tests rather than claiming a fix.

## 4. Report

Lead with the most consequential result. State which roles, states and input methods were actually exercised. Separate observed defects from hypotheses. Note skipped checks, reasons and the next verification step. If a requested path is untested, call the review partial. Do not claim formal compliance based on this checklist.
