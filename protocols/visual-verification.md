# Verify what the user sees and does

Use the target's documented local preview, test environment or native equivalent. Prefer synthetic fixtures. Avoid production writes and sensitive captures. No particular browser, screenshot service or automation tool is required.

## Make comparisons meaningful

- Before changing existing UI, record build, route, role, fixture, dimensions, theme, input and the visible problem. Use a permitted screenshot or precise direct observation. For a new flow use the entry point and acceptance criteria as the baseline.
- Reproduce with the same data and conditions after changes. Inspect actual rendered states, not just source, snapshots of markup, filenames or build output. Wait for stable layout; separately inspect transitional states under delay.
- Test narrow, intermediate and wide supported layouts. For resizable surfaces move through breakpoints, not just preset widths. Check safe areas, on-screen keyboards, zoom, large text, overlays, long labels, truncation, wrapping and scrolling. For fixed displays test intended viewing distance and supported scaling instead.
- Exercise supported themes and inputs. Check the first decision, grouping, hierarchy, readability, affordances and visible result. Include relevant waiting, empty, populated, denied, failed and confirmed states. Try returning, interrupting and repeating the action.
- Check that a correction did not move the problem elsewhere. Recheck every changed surface and at least one additional consumer of changed shared UI, if one exists.

## Evidence limits

Record the observed result, not just “looks good”. A supplied screenshot supports claims about the pictured state only. If rendering or observation is unavailable, perform permitted static checks and give exact reproduction steps; mark rendered checks **not tested**. Do not require saving screenshots when policy prohibits it.
