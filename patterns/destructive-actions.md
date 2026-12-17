# Destructive actions

Mistakes may discard work or affect other people.

**Principle.** Match friction to consequence and real recoverability.

**Approach.** For low-risk reversible changes, act and offer reliable undo. For permanent changes show the named target, affected dependents and an explicit action with a safe exit.

**Example.** 'Delete workspace Atlas and its 12 projects' distinguishes deletion from simply leaving the workspace.

**Avoid.** Vague 'Are you sure?' prompts or defaulting Enter to an irreversible action.

**Exception.** When recovery is guaranteed and frequently used, repetitive confirmation can teach people to dismiss warnings blindly.

**Verify.** Cancel, undo where supported and test stale counts with disposable fixtures. Verify exactly which objects remain.

Related: [dialogs](../components/dialogs.md) / [bulk actions](../patterns/bulk-actions.md) / [Index](../INDEX.md)
