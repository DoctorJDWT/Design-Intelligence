# Design tokens

A global visual change causes unrelated regressions.

**Principle.** Share values by intent rather than accidental visual similarity.

**Approach.** Separate raw values from semantic roles. Introduce component overrides only for demonstrable differences. Document foreground and background pairs across states.

**Example.** A danger action and a negative financial return may both be red today but should not be the same semantic token.

**Avoid.** Creating a new global token for every one-off coordinate.

**Exception.** A small prototype can start with a short role list and promote values when reuse is demonstrated.

**Verify.** Change one role across themes. Confirm all intended users change and unrelated roles stay fixed.

Related: [color](../foundations/color.md) / [variants](../design-systems/variants.md) / [Index](../INDEX.md)
