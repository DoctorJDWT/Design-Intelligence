# Contrast

Text, focus or controls disappear on a real surface.

**Principle.** Measure the rendered pair, including transparency and changing backgrounds.

**Approach.** Identify the applicable accessibility target. Check text and meaningful boundaries separately across default, hover, focus, error and selected states. Prefer a stable backing over variable imagery.

**Example.** Place a caption on a solid backing when photos can include bright snow and dark water.

**Avoid.** Sampling just one point in a gradient or trusting a token name.

**Exception.** Decoration can be subtle if removing it loses no information or control affordance.

**Verify.** Test the worst background in each theme and record actual foreground, background, measured ratio and applicable criterion.

Related: [low vision](../accessibility/low-vision.md) / [color](../foundations/color.md) / [Index](../INDEX.md)
