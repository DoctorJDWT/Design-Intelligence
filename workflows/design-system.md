# Design system

1. Inventory actual patterns and consumers before defining abstractions. Compare the same role in different contexts and different roles that happen to look alike. Use [research](../protocols/research.md) and identify which differences express product needs.
2. Map raw values to [semantic tokens](../design-systems/tokens.md). Define purpose, theme pairs and states for color, text roles, spacing, layout, shape, depth, iconography and motion where applicable. Do not create tokens without consumers.
3. Define [component variants](../design-systems/variants.md) by purpose, emphasis, size and behavior. Document permitted combinations, ownership, keyboard contract, unavailable states and content limits. Check [accessibility](../protocols/accessibility.md) across variants, not just defaults.
4. Propose a migration in dependency order: old pattern, replacement, consumers, compatibility risk, rollback and acceptance test. When advising a full pass, return this plan to it. For a proposal only, stop here.
5. For an authorized migration, [implement](../protocols/implementation.md) one representative slice first. Test a dense, a sparse and an exceptional consumer where available. Expand only after [rendered verification](../protocols/visual-verification.md). Track remaining consumers with [coverage](../protocols/coverage.md); remove old patterns only after checking references.
6. Run [design review](design-review.md), fix regressions and [report](../protocols/completion.md) what migrated, what stayed local and why.
