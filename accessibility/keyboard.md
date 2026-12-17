# Keyboard and focus

A task requires pointing or loses focus during updates.

**Principle.** Focus represents the current place in an interaction, not merely a highlight.

**Approach.** Prefer platform controls. Match traversal to the task, expose a visible indicator and define where focus goes when an element disappears. Provide an exit from composite controls.

**Example.** Closing a menu returns to its trigger; deleting that trigger moves to the next logical item.

**Avoid.** Repairing a confusing layout with a second, manually numbered focus order.

**Exception.** A composite widget may use a single tab stop with internal arrow navigation rather than one stop per cell.

**Verify.** Complete the main and cancel paths using only keys in both directions. Check focus under sticky bars, after errors and after removal.

Related: [dialogs](../components/dialogs.md) / [contrast](../foundations/contrast.md) / [Index](../INDEX.md)
