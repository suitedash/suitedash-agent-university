# Generic chain 07: Subscription Service

- Purpose: A worked example of a business that sells ongoing access billed on a cycle, including failed payments and cancellation.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A membership, retainer, maintenance plan, or continuity program billed on a cycle. The member pays to start, gets a member experience for as long as they pay, and the relationship handles failed payments and cancellations cleanly. Every grant has a matching removal.

## Example setup

1. **Entry.** The member buys the Subscription Plan through a Checkout Form. For a considered purchase, a Direct Proposal that contains the plan can start the same chain when approved.
2. **Subscription paid.** Grant the LMS Product if the plan includes course content, add the member to a "Members" Circle, send the portal invitation if needed, and send a welcome email. The "Members" Circle carries the member Dashboard, Portal Pages, menu items, and Shared Folders.
3. **Billing cycle.** A Recurring Invoice Generator, assigned to each member or to the "Members" Circle, creates an invoice each cycle. Optional emails can say an invoice is ready or thank the member when paid.
4. **Payment fails.** On Subscription Unpaid, alert staff and add the member to a "Payment Recovery" Schedule with reminders a few days apart that grow firmer. If payment succeeds, remove them from the Schedule. If the Schedule ends without payment, its last step can cancel the subscription with Manage Subscriptions.
5. **Canceled.** Remove the "Members" Circle, remove the LMS Product, send an exit survey Form by Form Cannon, add "Former Members", optionally add a win-back Audience, and alert the Coordinator.
6. **Expired.** Run the same closing steps, and offer a "Renew now" link in the expiration email that runs an Auto-Template to restore access.

## Rules this example respects

- Members must be Prospects or Clients before Circles, portal access, or Schedules apply.
- If the subscription includes delivered work, the person must be a Client before a Project is created.
- A membership agreement, if any, uses the Document Generator.

## Setup notes

- Set the four subscription events once on the Subscription Plan, so they cover every subscriber.
- If the Recurring Invoice Generator bills the "Members" Circle, removing someone from that Circle also stops future billing. Confirm that is intended.
- New members can spend their first week in an onboarding Circle tied to a Start Page.
- A returning member who must repeat a Schedule needs to be removed and added back.
- Use an Update Form for the exit survey.

## Next

- [Chain index](../index.md)
- [Generic chain 03, Checkout-Led Instant Client](generic-03-checkout-led-instant-client.md)
- [Automation Actions](../../satellites/automation-actions.md)
