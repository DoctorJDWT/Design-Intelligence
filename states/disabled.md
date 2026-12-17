# Disabled and unavailable controls

People see an action but cannot use it.

**Principle.** Explain recoverable prerequisites without exposing unauthorized information.

**Approach.** Show the reason near the decision and link to the missing step. Do not depend on focusing an unavailable control. Guard the underlying command as well.

**Example.** 'Choose at least one row to export' appears beside Export before selection.

**Avoid.** An unexplained dim button with a hover-only explanation.

**Exception.** Hide a permanently irrelevant action if showing it would expose restricted functionality or create a dead end.

**Verify.** Navigate without a pointer, meet and remove the prerequisite and invoke alternate shortcuts. Verify availability stays consistent.

Related: [buttons](../components/buttons.md) / [keyboard](../accessibility/keyboard.md) / [Index](../INDEX.md)
