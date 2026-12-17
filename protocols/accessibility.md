# Accessibility checks by task

Follow applicable project requirements. This practical checklist is not a certification. Record platform, input, state, expected behavior, observed outcome and gaps. Do not treat an automated scan as a substitute for using the interface.

| Exercise | Check | Guidance |
| --- | --- | --- |
| Reach, operate, cancel and return without a pointer | Logical order, visible unobscured focus, no traps, sensible focus after removal or dialog close | [Keyboard](../accessibility/keyboard.md) |
| Navigate by headings and controls; inspect the accessibility tree | Distinct names, roles, values, selected states, field labels and associated errors | [Names](../accessibility/names.md) |
| Change a filter, submit invalid input and wait for a background result | Important updates are perceivable, not duplicated; speech and focus are not interrupted unnecessarily | [Announcements](../accessibility/announcements.md) |
| Enlarge text, zoom and change themes | No lost content, unreachable actions or obscured focus; state is not conveyed by color alone | [Low vision](../accessibility/low-vision.md) |
| Inspect text and controls on actual backgrounds | Measure relevant pairs against the applicable target. Record measured values and criterion, or mark unmeasured | [Contrast](../foundations/contrast.md) |
| Try touch, controller or alternative input as supported | Targets can be selected reliably; precise gestures have alternatives; no essential hover-only actions | [Gestures](../interaction/gestures.md) |
| Reduce motion and interrupt transitions | Equivalent content, predictable focus, no need to wait for decorative motion | [Motion](../interaction/motion.md) |

Use actual assistive technology when available. If only semantics were inspected, report that distinction. For a failed task, capture the first blocking step and retest the entire path after the fix.
