# Accessible names and structure

Controls sound identical or lose their meaning without layout.

**Principle.** Expose purpose, role, value and state in the platform accessibility tree.

**Approach.** Use native semantics and visible labels. Include distinguishing context for repeated controls, and associate hints without replacing the label. Mark decorative images as such.

**Example.** For two 'Remove' buttons, expose 'Remove Atlas' and 'Remove Harbor' while keeping the visible verb.

**Avoid.** Naming every icon by shape, such as 'three dots', instead of explaining its action.

**Exception.** A familiar symbol may omit visible text when the meaning is clear in context and an accessible name remains.

**Verify.** Inspect the accessibility tree, then navigate by headings and controls with assistive technology. Confirm labels still match voice commands.

Related: [inputs](../components/inputs.md) / [announcements](../accessibility/announcements.md) / [Index](../INDEX.md)
