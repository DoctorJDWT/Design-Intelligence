# Search

People cannot tell why results changed or disappeared.

**Principle.** The displayed results must belong to the displayed query.

**Approach.** Retain the query, distinguish suggestions from committed results and prevent older responses from replacing newer ones. Explain corrections.

**Example.** If 'cap' completes after 'cape', keep results for 'cape' and discard the obsolete response.

**Avoid.** Replacing the query with a guessed spelling without offering the original.

**Exception.** Explicit submission can be better for slow or costly retrieval. Mark the boundary between edited and applied text.

**Verify.** Reverse the response order, try no results and simulate failure. Confirm each state identifies the right query.

Related: [empty](../states/empty.md) / [loading](../states/loading.md) / [Index](../INDEX.md)
