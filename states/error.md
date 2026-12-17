# Errors and uncertain outcomes

A save fails, times out or produces an ambiguous response.

**Principle.** Failure to receive confirmation is not proof that nothing changed.

**Approach.** Distinguish rejected, pending and unknown outcomes. Retain safe input, identify the affected object and reconcile unknown results before offering unsafe retries.

**Example.** 'We could not confirm your booking. Check bookings before trying again.' A rejected date instead gets a field correction.

**Avoid.** Blaming the user, clearing the form or retrying an irreversible operation blindly.

**Exception.** An automatic retry can be appropriate when the operation is demonstrably safe to repeat.

**Verify.** Simulate rejection, lost response after success and lost connection before sending. Check for duplicates and preserved work.

Related: [offline](../states/offline.md) / [error messages](../content/error-messages.md) / [Index](../INDEX.md)
