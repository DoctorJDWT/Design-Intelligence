# Design review

**Evaluate, do not edit.** As a standalone request, return findings. Inside an implementation workflow, return findings to the caller for fixes; do not restart the workflow.

1. Recover the original task, acceptance tests and constraints. Inspect the changed surface or supplied artifact before reading the author's rationale. If no brief exists, state the assumed task rather than inventing a requirement.
2. Reattempt it from a fresh start, then from an interrupted or unusual state. Compare actual outcomes with the baseline using [visual checks](../protocols/visual-verification.md) and [access checks](../protocols/accessibility.md). Follow [coverage](../protocols/coverage.md) at the caller's scope.
3. Challenge the result: what became harder to find? Can a user act on the wrong object? Does an error destroy work? Did a shared fix break an unrelated consumer? Check an alternative input and the hardest supported layout. Look for new defects, not just previously listed ones.
4. For each issue give a reproducible observation, user impact and smallest test that would demonstrate a fix. Distinguish regressions, pre-existing problems and preferences. Record what worked as well.
5. Report verified, failed and untested paths using [completion](../protocols/completion.md). If no defect is found, say what was examined and where uncertainty remains. Never report an independent human or agent review unless one actually occurred.
