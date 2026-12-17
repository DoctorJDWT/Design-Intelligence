# Desktop productivity

Repeated operations require excessive navigation or pointer travel.

**Principle.** Support throughput while keeping commands discoverable.

**Approach.** Pair shortcuts with visible commands, indicate their scope and preserve useful pane sizes. Respect system shortcuts and editing contexts.

**Example.** Delete removes a selected row only when the list owns focus, not while editing its name.

**Avoid.** Assuming a wide display or using global single-key commands during typing.

**Exception.** A dedicated command mode can remap keys if the active mode and exit are apparent.

**Verify.** Resize to a narrow window, switch focus between panes, edit text and invoke shortcuts. Verify command ownership.

Related: [keyboard](../accessibility/keyboard.md) / [tables](../components/tables.md) / [Index](../INDEX.md)
