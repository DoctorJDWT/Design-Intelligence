# Gestures

A swipe, drag or precise path is the only way to act.

**Principle.** A shortcut should not be a hidden prerequisite.

**Approach.** Expose an equivalent visible command, preview the drop target and permit cancellation before commit. Avoid conflicts with scrolling and system gestures.

**Example.** A sortable list supports dragging, move up/down and choosing a position by number.

**Avoid.** Deleting an item as soon as a finger starts moving sideways.

**Exception.** Freehand drawing can depend on a path; still offer undo and accessible surrounding controls.

**Verify.** Complete the task without dragging, cancel mid-gesture and try scrolling diagonally. Compare the resulting order.

Related: [keyboard](../accessibility/keyboard.md) / [mobile](../platforms/mobile.md) / [Index](../INDEX.md)
