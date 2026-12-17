# Find a decision

Choose a symptom, then follow related decisions only as needed. [Usage](DESIGN.md) / [Principles](PRINCIPLES.md) / [Full review](checklists/full-review.md)

## Foundations

- [Alignment](foundations/alignment.md) - Comparing values requires repeated eye movement.
- [Cognitive load](foundations/cognitive-load.md) - A user must remember details from another step.
- [Color meaning](foundations/color.md) - The same hue signals unrelated actions or states.
- [Composition](foundations/composition.md) - A screen feels like independent boxes rather than one task.
- [Contrast](foundations/contrast.md) - Text, focus or controls disappear on a real surface.
- [Spacing](foundations/spacing.md) - Labels seem to belong to the wrong field.
- [Typography](foundations/typography.md) - Headings are noisy or paragraphs are tiring to scan.
- [Visual hierarchy](foundations/visual-hierarchy.md) - Several elements compete for the first glance.

## Components

- [Buttons and actions](components/buttons.md) - Two actions have unclear effects or compete visually.
- [Cards](components/cards.md) - A collection is attractive but difficult to compare or activate.
- [Dialogs](components/dialogs.md) - An interruption disorients the user.
- [Dropdowns and choices](components/dropdowns.md) - People struggle to find or compare an option.
- [Inputs and validation](components/inputs.md) - A field loses its meaning after typing.
- [Navigation](components/navigation.md) - People lose their location after following a deep link.
- [Tables and grids](components/tables.md) - Rows are hard to scan, sort or act on safely.
- [Tooltips](components/tooltips.md) - Important instructions are discoverable only on hover.

## Patterns

- [Authentication](patterns/authentication.md) - Signing in interrupts the original task.
- [Bulk changes](patterns/bulk-actions.md) - A command succeeds for some selected records but not others.
- [Checkout and commitments](patterns/checkout.md) - The final step changes the cost or leaves payment uncertain.
- [Dashboards](patterns/dashboards.md) - Metrics are visible but no one knows what to do.
- [Destructive actions](patterns/destructive-actions.md) - Mistakes may discard work or affect other people.
- [Filtering](patterns/filtering.md) - A result set seems incomplete and the reason is hidden.
- [Onboarding](patterns/onboarding.md) - New users leave before producing anything useful.
- [Search](patterns/search.md) - People cannot tell why results changed or disappeared.

## Interaction

- [Feedback](interaction/feedback.md) - People repeat a command because nothing appears to happen.
- [Gestures](interaction/gestures.md) - A swipe, drag or precise path is the only way to act.
- [Motion](interaction/motion.md) - Animation attracts attention away from the task.
- [Progressive disclosure](interaction/progressive-disclosure.md) - Advanced options overwhelm the common path.
- [Transitions](interaction/transitions.md) - Changing views loses the user's place.

## States

- [Disabled and unavailable controls](states/disabled.md) - People see an action but cannot use it.
- [Empty states](states/empty.md) - A list shows nothing and the user needs a next step.
- [Errors and uncertain outcomes](states/error.md) - A save fails, times out or produces an ambiguous response.
- [Loading and progress](states/loading.md) - Waiting looks like a blank result or a frozen interface.
- [Offline and stale data](states/offline.md) - A disconnected device shows results that may no longer be current.
- [Success and receipts](states/success.md) - People cannot verify what happened after leaving a screen.

## Accessibility

- [Status announcements](accessibility/announcements.md) - A visible update is missed, repeated or interrupts speech.
- [Keyboard and focus](accessibility/keyboard.md) - A task requires pointing or loses focus during updates.
- [Magnification and themes](accessibility/low-vision.md) - Content becomes inaccessible at larger sizes or custom colors.
- [Accessible names and structure](accessibility/names.md) - Controls sound identical or lose their meaning without layout.

## Responsive

- [Mixed input methods](responsive/input-methods.md) - A layout assumes a large screen means a mouse.
- [Reflow and breakpoints](responsive/reflow.md) - A layout breaks between familiar device sizes.

## Content

- [Error messages](content/error-messages.md) - The interface reports a problem but not a remedy.
- [Labels and terminology](content/labels.md) - Different terms appear to describe the same object.
- [Localization and direction](content/localization.md) - Translation breaks text, ordering or number interpretation.

## Data visualization

- [Choosing a chart](data-visualization/comparisons.md) - A chart looks persuasive but obscures the comparison.
- [Uncertainty and missing values](data-visualization/uncertainty.md) - Missing observations look like zeros or projections look measured.

## Design systems

- [Design tokens](design-systems/tokens.md) - A global visual change causes unrelated regressions.
- [Component variants](design-systems/variants.md) - Combinations of flags produce impossible or untested states.

## Platforms

- [Desktop productivity](platforms/desktop.md) - Repeated operations require excessive navigation or pointer travel.
- [Games and controller navigation](platforms/games.md) - Directional focus stalls or the HUD distracts from play.
- [Mobile and touch](platforms/mobile.md) - The keyboard, hand or system edges obscure essential controls.
- [Web navigation](platforms/web.md) - Browser history or direct links break the workflow.

## Anti patterns

- [Attention inflation](anti-patterns/attention-inflation.md) - Every section has a badge, accent and call to action.
- [False simplicity](anti-patterns/false-simplicity.md) - The screen looks tidy only because useful evidence was removed.
