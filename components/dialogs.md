# Dialogs

An interruption disorients the user.

**Principle.** A modal borrows attention and must return it predictably.

**Approach.** Use it only for a bounded decision. Name the dialog, move focus to a sensible element, keep background controls unavailable, and restore focus on close.

**Example.** After deleting a row, move focus to the next meaningful row or list heading if the trigger is gone.

**Avoid.** Stacking confirmation dialogs on top of complex editors.

**Exception.** A nonmodal inspector should allow movement back to the canvas without closing.

**Verify.** Open by keyboard, traverse both directions, cancel and reopen. Confirm background actions cannot fire and work is preserved.

Related: [keyboard](../accessibility/keyboard.md) / [destructive actions](../patterns/destructive-actions.md) / [Index](../INDEX.md)
