# Navigation

People lose their location after following a deep link.

**Principle.** Location and escape routes need to survive entry from outside the app.

**Approach.** Use stable destination names, indicate the current section and preserve meaningful return state. Keep object actions separate from navigation.

**Example.** Opening a ticket from filtered results retains the filter and the ticket's position on return.

**Avoid.** Making the active section recognizable only by a slight color change.

**Exception.** A focused transaction can hide global navigation if cancel and safe return remain explicit.

**Verify.** Enter through a detail link, navigate up, then back. Check location cues and behavior without prior session history.

Related: [filtering](../patterns/filtering.md) / [web](../platforms/web.md) / [Index](../INDEX.md)
