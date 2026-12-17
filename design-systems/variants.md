# Component variants

Combinations of flags produce impossible or untested states.

**Principle.** Model independent dimensions separately and prohibit contradictions.

**Approach.** List purpose, emphasis, size and interaction state. Define valid combinations, shared semantics and who owns state transitions. Test boundaries before expanding the API.

**Example.** A submit button can be destructive and busy. Busy prevents duplicate activation but retains a meaningful name.

**Avoid.** Treating every screen-specific styling request as a permanent new variant.

**Exception.** Split into separate components when interaction semantics differ, such as navigation versus submission.

**Verify.** Exercise supported combinations with long labels, input changes and themes. Confirm invalid combinations fail clearly during development.

Related: [buttons](../components/buttons.md) / [tokens](../design-systems/tokens.md) / [Index](../INDEX.md)
