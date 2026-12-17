# Tables and grids

Rows are hard to scan, sort or act on safely.

**Principle.** Preserve row identity and column meaning through every transformation.

**Approach.** Associate headers, align like data and expose sort direction. Define whether selection spans pages. Use a grid interaction model only if cell navigation is needed.

**Example.** '20 selected on this page' offers a separate action to select all 340 matching records.

**Avoid.** Silently expanding a bulk action beyond visible rows.

**Exception.** A small screen may use labeled summaries when within-record reading matters more than cross-row comparison.

**Verify.** Select, sort, filter and paginate. Confirm the action still targets the intended IDs and headers remain available.

Related: [bulk actions](../patterns/bulk-actions.md) / [reflow](../responsive/reflow.md) / [Index](../INDEX.md)
