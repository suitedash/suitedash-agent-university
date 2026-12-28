# Generic chain 03: Checkout-Led Instant Client

- Purpose: A worked example of a business that takes payment at the door, then onboards and delivers right away.
- Last updated: Monday, December 28, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

Productized services and anything sold from a price list: fixed packages, audits, intensives, care plans, subscriptions. The prospective client pays first through a Checkout Form, so there is no separate sales step. The work is instant onboarding and delivery.

## Example setup

1. **Intake.** The Checkout Form takes payment and runs the Kickoff machinery. First-time buyers can enter as Prospects and be converted when payment clears, or enter as Clients. The exact form setting for the intake Role is not confirmed, so check it in the account. Returning buyers use the known-Target side and skip onboarding.
2. **Paid.** Use Item Purchased or Package Purchased, which fire when the invoice is paid, or Subscription Paid if a plan was sold. Convert to Client, set the delivery Coordinator, and alert staff.
3. **Instant onboarding.** On the same paid event, send the portal invitation, assign an onboarding Checklist, apply the Folder Generator, add "New Client", and send a welcome email. A Start Page can make the first login land on a welcome page. On Pinnacle, an On-Boarding FLOW can replace the Checklist.
4. **First login.** When the Client confirms the account and logs in, start the Project Generator with its Task Template. Waiting for first login makes sure the conversion has already happened. When the Project is generated, alert the team and add "In Delivery".
5. **Onboarding complete.** When the Checklist is completed, remove "New Client" so the welcome Start Page ends. If a Checklist Item is marked stuck, email the client and alert staff.
6. **Delivery and wrap.** Phase and Task automations carry progress notes. When the generated Project completes, move the client to "Alumni", ask for a review, apply retention Follow-ups, and add them to a cross-sell Audience.
7. **Recurring branch.** For a Subscription Plan, each renewal runs Subscription Paid, which can start the next cycle of delivery. For a retainer billed by a Recurring Invoice Generator, use Recurring Invoice Paid. Never use both to bill the same fee, because the client would be billed twice. Because Subscription Paid repeats, keep the one-time onboarding steps above from running again on renewals. If a subscription payment fails, alert staff and add the client to a payment recovery Schedule. When payment clears, remove them. On cancellation or expiry, remove member Circles, remove them from any held Schedules, cancel remaining Follow-ups, and move them to "Alumni".

## Rules this example respects

- Conversion to Client happens before any Project.
- No Lead step at all, because payment is the qualification.
- Purchase triggers depend on payment, not on form submission alone.

## Setup notes

- Start onboarding from paid triggers. Form Submitted runs even if payment fails.
- Make sure returning buyers do not get a second portal invitation or onboarding Checklist.
- A business that meters hours can use an Accumulating Invoice Generator.
- A business that still wants a signed agreement adds a Document Generator step after payment.

## Next

- [Chain index](../index.md)
- [Generic chain 07, Subscription Service](generic-07-subscription-service.md)
- [Generators](../../satellites/generators.md)
