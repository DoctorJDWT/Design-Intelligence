# Reflow and breakpoints

A layout breaks between familiar device sizes.

**Principle.** Breakpoints should reflect when content stops working, not a device list.

**Approach.** Shrink the available container until a task fails. Recompose before that point. Preserve meaningful reading order and avoid duplicating live controls.

**Example.** Move a filter sidebar into a disclosure above results while keeping active filters and counts visible.

**Avoid.** Hiding the only primary action or reducing type to preserve a desktop silhouette.

**Exception.** A large comparison matrix may require contained horizontal scrolling with persistent row labels.

**Verify.** Sweep through intermediate widths with long content and enlarged text. Check for stray horizontal scrolling, overlap and reordered focus.

Related: [tables](../components/tables.md) / [localization](../content/localization.md) / [Index](../INDEX.md)
