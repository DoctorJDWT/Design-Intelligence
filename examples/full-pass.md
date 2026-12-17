# A full pass from one sentence

> Use Design Intelligence to do a full design pass on the invitation flow.

This is a fictional exercise, not a claim about a real build. The [router](../DESIGN.md) selects the [full pass](../workflows/full-design-pass.md), limited to invitations. No one needs to specify the individual articles or review stages.

## What the agent discovers

An owner invites teammates, a member can view invitations but cannot send them, and delivery may lag. Inspect entry from the people list, compose dialog, pending list, resend and return. Preserve the permission boundary and existing delivery service. Use a test mailbox, never real recipients.

The current dialog closes on submission and says “Member added”. It only requested an invitation. When the response is lost, a second click can send a duplicate. On a narrow screen the validation message pushes the action below a fixed footer.

## What the agent chooses

- [Success](../states/success.md): distinguish request, pending invitation and actual membership. Keep the existing people list as the durable record.
- [Uncertain outcomes](../states/error.md): on a lost response, show “Invitation not confirmed” and a status check. Do not blindly retry. If the service cannot reconcile state, report that limitation instead of fabricating certainty.
- [Dialogs](../components/dialogs.md) and [reflow](../responsive/reflow.md): keep entered addresses, associate errors with fields and make the action reachable with the keyboard open. Return focus to the opener when dismissed.

The direction is to make the recipient and delivery state easier to verify, not to replace the entire design system. Fix the shared footer only if other dialogs need the same behavior. Check a neighboring dialog after any shared change.

## Example evidence after implementation

| Scenario | Baseline | Recheck | Result |
| --- | --- | --- | --- |
| Owner, successful request | Membership claimed too early | Pending record visible after reload | Pass |
| Owner, response lost | Immediate resend available | Status lookup returns existing invitation | Pass |
| Member, direct entry | No send permission | Still no send permission | Pass |
| Owner, narrow layout | Action covered after validation | Scroll reveals action with keyboard open | Pass |
| Owner, speech feedback | Unknown | No screen reader available | Not tested |

**Second critique:** dismissing the newly corrected dialog returned focus to the page start. Restore it to the opener and repeat the keyboard path. Test both opening locations. Preserve the untested speech row.

**Example handoff:** Partial. Four of five scenarios verified. Pending invitations no longer imply completed membership. Reopening after a lost response showed one pending record. Fixed and rechecked return focus. Speech feedback still needs a screen-reader check.
