# Loading and progress

Waiting looks like a blank result or a frozen interface.

**Principle.** Uncertainty about progress should not become false precision.

**Approach.** Preserve context, reserve space when structure is known and show measurable progress only with a meaningful denominator. Offer recovery for stalled work.

**Example.** A file import reports 'Reading file' before its size is known, then '36 of 80 records processed'.

**Avoid.** Showing invented percentages or an indefinite shimmer after a failure.

**Exception.** For near-instant work, an immediate control state may be clearer than flashing a full-page indicator.

**Verify.** Test instant, slow, stalled and canceled requests. Ensure no empty-state flash and no late update after cancellation.

Related: [feedback](../interaction/feedback.md) / [error](../states/error.md) / [Index](../INDEX.md)
