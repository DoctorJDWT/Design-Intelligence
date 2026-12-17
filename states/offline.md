# Offline and stale data

A disconnected device shows results that may no longer be current.

**Principle.** Separate local edits, last known remote state and unresolved conflicts.

**Approach.** Label freshness and queued work. Explain what survives closing. On reconnect compare versions before replacing another person's changes.

**Example.** 'Saved on this device, 2 edits awaiting sync' is different from 'All changes saved'.

**Avoid.** Allowing a stale balance to appear current or silently discarding a conflicting edit.

**Exception.** Sensitive content may not be cacheable. Explain that reopening requires a connection.

**Verify.** Disconnect, edit, restart and reconnect after another device edits the record. Check conflict resolution and timestamps.

Related: [error](../states/error.md) / [dashboards](../patterns/dashboards.md) / [Index](../INDEX.md)
