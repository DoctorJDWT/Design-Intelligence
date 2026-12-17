# Worked examples

See [a full pass from one sentence](full-pass.md) for an end-to-end example including a partial verification report.

These fictional cases illustrate decisions, not measured improvements. The diagrams use text so the same information survives without images. Adapt the interaction, not the styling.

## 1. An invoice list goes blank

**Before:** three visually identical blank screens say `No invoices. [Create]`. One account is new, one is filtered and one request timed out. Creating another invoice is only a sensible response in the first case.

**After:** decide what the application knows before choosing the message.

```text
Was a current response received?
  no  -> Could not load invoices.                  [Retry]
  yes -> Do any match the current view?
           yes -> List matches and active criteria.
           no  -> Are filters applied?
                    yes -> No matches for June.    [Clear June]
                    no  -> No invoices yet.        [Create invoice]
```

This assumes a user permitted to read and create invoices. If creation is restricted, omit that command. If old data remains visible after a timeout, label its age. **Test:** keep the same filter while alternating a timeout and an empty result; only the second should assert no matches.

[Empty states](../states/empty.md) / [Filtering](../patterns/filtering.md) / [Errors](../states/error.md)

## 2. Archive a selection

**Before:** the toolbar says `Archive all`. A checkbox selected only the current page. Nobody can tell whether the command affects 20 files or 340.

```text
20 files selected on this page       [Archive 20]
[Select all 340 matching files]       [Clear selection]

                     | 2 files are locked
                     v
18 archived. 2 locked.                [Review 2]
```

**Why:** naming both sets keeps expansion deliberate. Preserve failed IDs, not row positions, after sorting. Offer undo only when the service supports it. For a changing result set, freeze the selection or require renewed confirmation of scope.

**Test:** change sorting while the request runs. Confirm 18 distinct archived IDs and two unchanged locked IDs, then verify that a retry cannot repeat the completed work.

[Tables](../components/tables.md) / [Bulk changes](../patterns/bulk-actions.md)

## 3. A compact comparison on a small screen

**Before:** two wide columns become two long cards. The reader must scroll back and forth to compare each pair of values.

```text
                 North     South
Open cases          16         9
Oldest wait       2 h        7 h
On call           Lee        Ren
```

**After:** when the task is comparing regions, keep each metric next to its counterpart, with accessible row and column headers. South has fewer cases but a longer wait. Do not declare either team healthier without a decision rule.

**Exception:** for dispatching to one region at a time, a regional summary with a local action may serve better. **Test:** ask which region has the oldest case using enlarged text and again without the visual layout.

[Reflow](../responsive/reflow.md) / [Comparisons](../data-visualization/comparisons.md)
