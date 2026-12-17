# Authentication

Signing in interrupts the original task.

**Principle.** Preserve the intended destination without weakening account protections.

**Approach.** Support password managers and paste. Explain recovery and expiration, retain safe draft context and restore only authorized destinations.

**Example.** After a session expires, return to the draft for the same account rather than a generic home page.

**Avoid.** Asking for secrets in support text or exposing whether an unrelated account exists.

**Exception.** A sensitive operation may require deliberate reauthentication; state why and avoid persisting sensitive fields.

**Verify.** Test expired links, account switching, canceled verification and password-manager input with test accounts. Check for cross-account leakage.

Related: [inputs](../components/inputs.md) / [error](../states/error.md) / [Index](../INDEX.md)
