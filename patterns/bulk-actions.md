# Bulk changes

A command succeeds for some selected records but not others.

**Principle.** A batch is a set of outcomes, not a single success flag.

**Approach.** Confirm scope, keep stable identifiers and separate completed, failed and unattempted records. Offer retry only for eligible items.

**Example.** '47 archived, 3 locked' links to the three locked items and leaves completed rows out of retry.

**Avoid.** Turning the entire result green because the transport succeeded.

**Exception.** An atomic operation may roll back all changes. Say explicitly that nothing changed.

**Verify.** Force one permission failure and a page change. Reconcile totals, retry scope and the final list against stored records.

Related: [tables](../components/tables.md) / [error](../states/error.md) / [Index](../INDEX.md)
