# Using Design Intelligence

Work on the user's target, not this library. Respect its constraints, platform conventions, permissions and any controlled evaluation rules. This guide does not authorize edits, external calls, submissions or deployment. Resolve links relative to the document containing them.

## Choose the smallest useful scope

1. **Reference:** find the symptom in the [index](INDEX.md). Read the closest article. Answer the question with a concrete option, the trade-off and a way to check it. Stop there if enough.
2. **Design:** identify who is trying to do what, using which inputs, what can go wrong and what must stay unchanged. Inspect an existing neighboring flow. Use [principles](PRINCIPLES.md), the relevant pattern, components and states. Sketch the main path and one recovery path. Implement only when asked; test the actual result.
3. **Full review:** use the [coverage checklist](checklists/full-review.md) to inspect every in-scope journey, not just the initial screen. Read applicable articles, prioritize evidence, and repeat checks after any fixes. Audit-only means no edits.

No file tools? Ask for just the target context and relevant article text. No renderer? Distinguish code observations from predictions. Never invent tests, measurements or user research. Do not infer a visual defect from a filename.

## Combine guidance without copying a look

Example: an order list goes blank after the user changes a filter. Read [filtering](patterns/filtering.md), [empty results](states/empty.md) and [feedback](interaction/feedback.md). If a request failed, show recovery rather than a zero count. If the response is valid but empty, keep the query visible and offer to clear it. Test both responses with the same filter.

When advice conflicts, prefer safety, access and successful task completion over convention or polish. Explain the exception. Match the project's vocabulary and tokens unless they cause the problem. Do not change unrelated surfaces to satisfy a checklist.

**Hand off:** name the decision, evidence, change or recommendation, exception, checks actually run and open risks. Keep it proportional to the request. No required report files.
