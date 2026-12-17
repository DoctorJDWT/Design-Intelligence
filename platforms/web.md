# Web navigation

Browser history or direct links break the workflow.

**Principle.** The browser is part of the interface.

**Approach.** Use addressable destinations for shareable views, distinguish navigation from commands and preserve safe history state. Keep secrets out of URLs.

**Example.** A report link restores the chosen reporting period while checking access for the current viewer.

**Avoid.** Intercepting Back to trap visitors or invalidating normal link behavior.

**Exception.** Transient sensitive work can use session-scoped state instead of a shareable URL.

**Verify.** Open a deep link in a fresh session, refresh, use Back and open a second tab. Confirm state and authorization boundaries.

Related: [navigation](../components/navigation.md) / [authentication](../patterns/authentication.md) / [Index](../INDEX.md)
