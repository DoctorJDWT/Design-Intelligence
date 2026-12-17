# Transitions

Changing views loses the user's place.

**Principle.** Preserve useful continuity, not obsolete state.

**Approach.** Define what persists, what resets and where focus lands for forward, back and interrupted navigation. Resolve late responses against the active view.

**Example.** Opening a detail starts at its heading; returning restores the list position and selected record.

**Avoid.** Resetting scroll after every refresh or carrying a stale selection to a new account.

**Exception.** A new search often warrants returning to the first result, with the change announced.

**Verify.** Navigate forward, back and forward before loading finishes. Verify the final title, content, focus and route match.

Related: [navigation](../components/navigation.md) / [loading](../states/loading.md) / [Index](../INDEX.md)
