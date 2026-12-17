# Status announcements

A visible update is missed, repeated or interrupts speech.

**Principle.** Communicate important changes without stealing the user's place.

**Approach.** Use platform status mechanisms for asynchronous outcomes. Group rapid updates, reserve interruption for urgent events and keep a visible history when action is needed.

**Example.** Announce the settled result count once after filtering rather than announcing each row.

**Avoid.** Moving focus to every notification or speaking both the alert and identical focused text.

**Exception.** A blocking decision may require a named dialog with deliberate focus movement instead.

**Verify.** Test with speech enabled during typing, repeated saves and failure. Listen for missing, stale, duplicate or interrupted announcements.

Related: [feedback](../interaction/feedback.md) / [dialogs](../components/dialogs.md) / [Index](../INDEX.md)
