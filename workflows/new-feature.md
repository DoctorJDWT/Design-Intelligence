# New feature

1. Write a brief in one sentence: **who needs which outcome, under what constraint, and how will we know it worked?** Use [research](../protocols/research.md) and inspect a neighboring flow. Resolve material uncertainty about permissions or irreversible behavior before building.
2. Place the feature in existing navigation. Map entry, default state, primary action, cancellation, errors, completion and return. Define which state survives reopening. Sketch the smallest useful version with representative content, including a hard case.
3. Choose existing [components and patterns](../INDEX.md). Specify names, input behavior, responsive changes and [accessibility](../protocols/accessibility.md). Include a main-path and recovery test. For design-only work, deliver this specification, label untested assumptions and stop.
4. For a build, follow [implementation](../protocols/implementation.md) from entry to persisted outcome, not just a static screen. Verify in the [rendered product](../protocols/visual-verification.md), including a neighboring task. Perform a [second review](design-review.md), correct in-scope issues and retest before [handoff](../protocols/completion.md).
