# Generic chain 07: Subscription Service

- Purpose: A worked example of a business that sells ongoing access billed on a cycle, including failed payments and cancellation.
- Last updated: Monday, December 28, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A membership, retainer, maintenance plan, or continuity program billed on a cycle. The member pays to start, gets a member experience for as long as they pay, and the relationship handles failed payments and cancellations cleanly. Every grant has a matching removal.

## Example setup

1. **Entry.** The member buys the Subscription Plan through a Checkout Form. For a considered purchase, a Direct Proposal that contains the plan can start the same chain when approved.
2. **Subscription paid.** Grant the LMS Product if the plan includes course content, and add the member to a "Members" Circle. Subscription Paid runs again on renewals, so put one-time steps, such as the portal invitation and a welcome email, somewhere that runs only once. The "Members" Circle carries the member Dashboard, Portal Pages, menu items, and Shared Folders.
3. **Billing cycle.** The Subscription Plan bills itself. Each cycle it charges the member's saved payment method and records the payment on the subscription. It does not create a new invoice. Do not add a Recurring Invoice Generator for the same fee, because the member would be billed twice. Each successful renewal runs Subscription Paid, which can send a thank-you or start that cycle's work. On a plan with a fixed number of cycles, the last charge runs Subscription Expired instead.
4. **Payment fails.** On Subscription Unpaid, alert staff and add the member to a "Payment Recovery" Schedule with reminders a few days apart that grow firmer. If payment succeeds, remove them from the Schedule. If the Schedule ends without payment, its last step can cancel the subscription with Manage Subscriptions.
5. **Canceled.** Remove the "Members" Circle, remove the LMS Product, send an exit survey Form by Form Cannon, add "Former Members", optionally add a win-back Audience, and alert the Coordinator.
6. **Expired.** Run the same closing steps, and offer a "Renew now" link in the expiration email that runs an Auto-Template to restore access.

## Rules this example respects

- Members must be Prospects or Clients before Circles, portal access, or Schedules apply.
- If the subscription includes delivered work, the person must be a Client before a Project is created.
- A membership agreement, if any, uses the Document Generator.

## Setup notes

- Set the four subscription events once on the Subscription Plan, so they cover every subscriber.
- Bill each fee one way only. Use a Subscription Plan when access should follow payment. Use a Recurring Invoice Generator instead of the plan when the customer needs a separate numbered invoice each period, or pays by check or wire.
- Removing a member from the "Members" Circle does not stop the subscription. Only canceling the subscription does.
- New members can spend their first week in an onboarding Circle tied to a Start Page.
- A returning member who must repeat a Schedule needs to be removed and added back.
- Use an Update Form for the exit survey.

## Next

- [Chain index](../index.md)
- [Generic chain 03, Checkout-Led Instant Client](generic-03-checkout-led-instant-client.md)
- [Automation Actions](../../satellites/automation-actions.md)
