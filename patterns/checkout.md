# Checkout and commitments

The final step changes the cost or leaves payment uncertain.

**Principle.** People need a stable summary before committing and a durable result afterward.

**Approach.** Present total, currency, recurrence, timing and destination with edit paths. Separate submitting, confirmed, declined and unknown outcomes.

**Example.** 'Pay $48 today' opens a receipt after confirmation; a timeout offers 'Check order status' before another attempt.

**Avoid.** Displaying success merely because a request was sent.

**Exception.** An estimate may change later; identify the uncertainty and ask for renewed consent when terms change materially.

**Verify.** In a sandbox, change shipping, retry after a timeout and reload. Verify the amount and number of resulting orders.

Related: [error](../states/error.md) / [success](../states/success.md) / [Index](../INDEX.md)
