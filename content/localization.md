# Localization and direction

Translation breaks text, ordering or number interpretation.

**Principle.** Meaning must survive different grammar, direction and conventions.

**Approach.** Use complete translatable messages, locale-aware formatting and logical edges. Isolate mixed-direction identifiers. Include timezone or currency when ambiguous.

**Example.** A shared event shows the date, time and zone instead of a bare '03/04 09:00'.

**Avoid.** Concatenating translated fragments or mirroring every icon indiscriminately.

**Exception.** Fixed technical identifiers may need a stable direction and literal spelling across locales.

**Verify.** Test expansion, plural forms, a right-to-left layout and mixed identifiers. Copy an ID and compare it with the source.

Related: [typography](../foundations/typography.md) / [reflow](../responsive/reflow.md) / [Index](../INDEX.md)
