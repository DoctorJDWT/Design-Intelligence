# Component or focused improvement

Keep the scope small. A dropdown fix should not trigger a whole-product redesign.

1. Identify the control's job, failure and expected outcome. Inspect the local example and any shared implementation. Use [targeted research](../protocols/research.md) for the nearest article and its exception.
2. Choose native semantics or an existing primitive first. Define the input, output, label, state owner and focus destination. For a screen, identify the primary action and the components responsible for it. List only applicable states: default, hover, focus, active, selected, unavailable, waiting, invalid and complete.
3. Preserve the existing API and visual vocabulary unless they cause the defect. Use [implementation](../protocols/implementation.md) for authorized changes. If the request is a proposal, show the behavior and acceptance test instead.
4. Check the component in context with long text and constrained space. Exercise each applicable state, cancellation, repeated activation and [alternative inputs](../protocols/accessibility.md). Verify a second consumer for shared changes. Perform a focused [visual check](../protocols/visual-verification.md) and [critique](design-review.md); fix and recheck before a [brief handoff](../protocols/completion.md).
