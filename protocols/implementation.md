# Implement safely

Use only for a requested change. Stay inside the target's instructions and existing permissions. Do not add a library dependency to the product.

1. **Define success before edits.** For each problem name the smallest responsible layer, affected consumers and observable acceptance test. Record existing test or rendering failures. Preserve unrelated local changes.
2. **Plan slices.** Start with shared causes when justified, prove the change on a representative journey and migrate affected consumers deliberately. Keep each slice small enough to inspect and reverse. Do not replace a framework to solve a local design issue.
3. **Preserve contracts.** Maintain platform semantics, permission checks, data integrity, API behavior and existing recovery paths. Never make a restricted operation appear successful or hide a safety step to simplify the screen. Stop the affected work if a necessary policy or data change is not authorized.
4. **Build the whole interaction.** Include real content constraints, input and focus behavior, feedback, cancellation, loading and error recovery. Reuse the project's styling and testing conventions. Keep mock data outside production paths.
5. **Check each slice.** Run relevant existing tests and builds where permitted. Add regression coverage in the project's existing test style when appropriate. Apply [visual](visual-verification.md) and [accessibility](accessibility.md) checks on the affected paths. Revisit shared consumers after each change.
6. **Refine.** After the first implementation, invoke [design review](../workflows/design-review.md) as a separate critical read. Fix in-scope findings, repeat the failing scenario and inspect neighboring behavior. Report unresolved defects rather than suppressing tests, accepting new snapshots blindly or broadening scope.
