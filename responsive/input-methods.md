# Mixed input methods

A layout assumes a large screen means a mouse.

**Principle.** Viewport and input capability are independent.

**Approach.** Support focus, touch and pointing without requiring a mode switch. Keep actions available without hover. Preserve state when input changes.

**Example.** A tablet with a keyboard can traverse a toolbar and still accept a finger tap on the same command.

**Avoid.** Exposing essential menus only on right click or mouseover.

**Exception.** A specialized kiosk can optimize for a fixed device if its constraints and alternative access paths are known.

**Verify.** Start with touch, continue with keys and finish with a pointer. Check the target and focus after each handoff.

Related: [gestures](../interaction/gestures.md) / [mobile](../platforms/mobile.md) / [Index](../INDEX.md)
