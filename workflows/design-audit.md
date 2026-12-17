# Design audit

**Read-only.** Diagnose an existing experience. Do not edit the product, refresh snapshots or save reports in the project unless requested. An explicit request to fix findings belongs to the [full pass](full-design-pass.md) within that scope.

1. Identify the audience, decision, task frequency, cost of mistakes and constraints. Use [research](../protocols/research.md) to distinguish established requirements from hypotheses.
2. Inventory the requested surface using [coverage](../protocols/coverage.md) and the [review checklist](../checklists/full-review.md). Note what should be preserved. For a product audit, inspect all in-scope journeys, not only examples that support a theory.
3. Reproduce the critical paths in an authorized test environment. Apply [visual verification](../protocols/visual-verification.md) and [accessibility checks](../protocols/accessibility.md). For screenshots alone, report only what is visible. Do not infer keyboard behavior from a still image.
4. Group repeated symptoms by cause. For each finding state **where, reproduction, observed consequence, priority, proposed remedy and acceptance test**. Separate likely impact from observed impact. Resolve conflicting recommendations by naming the trade-off.
5. Revisit the highest-risk findings looking for counterexamples and false positives. Use [completion](../protocols/completion.md) to report evidence and blind spots. A complete audit is not a completed redesign.
