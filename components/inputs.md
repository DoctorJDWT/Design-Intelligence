# Inputs and validation

A field loses its meaning after typing.

**Principle.** Labels and constraints should outlive temporary values.

**Approach.** Keep a visible associated label. Show format and units before input, accept equivalent formats where safe, and attach specific corrections without clearing other values.

**Example.** For a duration, label the field 'Travel time (minutes)' and explain the allowed range beside an invalid value.

**Avoid.** Validating an incomplete value as a final error on every keystroke.

**Exception.** A live rule checklist can help while composing a password if it reports progress rather than repeated interruptions.

**Verify.** Paste an invalid value, submit, correct it and revisit. Confirm that focus, accessible feedback and valid fields survive.

Related: [error](../states/error.md) / [names](../accessibility/names.md) / [Index](../INDEX.md)
