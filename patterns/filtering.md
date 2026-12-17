# Filtering

A result set seems incomplete and the reason is hidden.

**Principle.** Applied constraints must remain inspectable even when their editor closes.

**Approach.** Show removable active criteria and count. Distinguish pending from applied settings. Define what reset clears and retain the surrounding search.

**Example.** 'Clear dates' removes the date range but keeps the project and search terms.

**Avoid.** Reporting zero items as an empty account while filters remain active.

**Exception.** A large analytics query may use explicit Apply to avoid repeated recomputation.

**Verify.** Combine two filters, produce zero matches, remove one and return from details. Reconcile counts and selection.

Related: [empty](../states/empty.md) / [tables](../components/tables.md) / [Index](../INDEX.md)
