# Games and controller navigation

Directional focus stalls or the HUD distracts from play.

**Principle.** The player must know what input controls and what can be ignored.

**Approach.** Define focus neighbors, default selection, pause behavior and return focus. Update prompts after remapping. Separate urgent gameplay signals from decorative motion.

**Example.** After closing an inventory detail, restore selection to the initiating slot or its nearest valid neighbor.

**Avoid.** Requiring pointer hover for item stats or communicating urgent damage through sound alone.

**Exception.** A real-time shared world may not pause. Indicate continued activity and avoid implying safety.

**Verify.** Use controller only, disconnect and reconnect, remap confirm and inspect the HUD at intended viewing distance with sound off.

Related: [motion](../interaction/motion.md) / [keyboard](../accessibility/keyboard.md) / [Index](../INDEX.md)
