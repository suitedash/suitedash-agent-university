# Subscription Plan or Recurring Invoice Generator

- Purpose: Helps an agent choose between the two ways to bill on a schedule, and plan for what each one does and does not do by itself.
- Last updated: Monday, December 28, 2026 (Eastern)

TL;DR: If access should follow payment, use a Subscription Plan. If the customer needs a numbered invoice every period, or pays by check or wire, use a Recurring Invoice Generator. Never use both for the same fee. Canceling a subscription removes very little by itself, so plan the removals.

## Ask these questions first

There is no single right answer. It depends on how the business works and what its customers prefer.

1. **How will the customer pay?** A card or bank account charged automatically can work with either one. A check or a wire every period fits only the Recurring Invoice Generator.
2. **Does the customer need an invoice number every period?** If yes, use the Recurring Invoice Generator.
3. **Should something change when payment stops?** If access, a course, or a service should end, a subscription gives you clear events to build on.
4. **Is this one customer's arrangement, or a plan sold to many?** A plan sold to many people usually fits a subscription.

## Side by side

| | Subscription Plan | Recurring Invoice Generator |
|---|---|---|
| What each period produces | A payment recorded on the subscription. Only the first payment is made on an invoice | A new, separate invoice |
| How it gets paid | Automatically, from the saved payment method. A connected payment gateway is required | Online, by AutoPay from an authorized payment method, or by a payment staff record, such as a check |
| Events that can start automations | Subscription Paid, Unpaid, Canceled, Expired | Recurring Invoice Generated, Recurring Invoice Paid, Invoice Past Due |
| Started by an automation | It starts when its first invoice is paid | Yes, with the Recurring Invoice Generator action |
| Stopped by an automation | Yes, with Manage Subscriptions | No. A person pauses it |
| Bills a whole Circle | No | Yes. Each member gets their own invoice |

Wanting invoice numbers and wanting automatic payment are not opposites. A Recurring Invoice Generator with AutoPay does both. Without an authorized payment method, the invoice stays open until it is paid.

## What a subscription ends by itself

Do not assume that canceling closes everything.

- **Portal login.** It closes by itself only when the subscription was bought through a form with Paid Portal Access, and then on both Canceled and Expired. For any other subscription, the login stays open.
- **A course bought through its own LMS Landing Page checkout.** It is removed on Canceled, unless something else also gives it. It stays on Expired.
- **Circles, and any LMS Product given by the Grant LMS Product action, stay** until an automation or a person removes them.

**Design rule:** for everything you grant when the subscription is paid, add the matching removal on both Subscription Canceled and Subscription Expired. They are separate events. If another active plan gives the same access, decide whether the person should keep it.

## Timing to plan for

- **Subscription Paid runs again on every successful renewal,** except the last one on a plan with a fixed number of cycles. Its automations must be safe to repeat.
- **Subscription Expired runs when the last charge goes through,** not when the last period ends. If the customer should keep access through that period, delay the removal.
- **Canceling takes effect right away,** not at the end of the paid period. If the business promises access until the period ends, plan for it.
- **A failed payment is retried.** Subscription Unpaid runs while another try is still scheduled. When the tries run out, the subscription is canceled and Subscription Canceled runs.
- **Clients cannot cancel for themselves** unless the business allows it in the Subscription settings.

## Two worked examples

**A membership at $49 a month.** People join online and should lose the member area when they stop paying. Use a Subscription Plan. On Subscription Paid, add them to the "Members" Circle. On Subscription Canceled and on Subscription Expired, remove them from it. See [generic chain 07](../chains/generic/generic-07-subscription-service.md).

**A $4,000 monthly retainer.** The customer's accounts payable team needs an invoice number and sends a check. Use a Recurring Invoice Generator. Staff record each payment. Use Invoice Past Due to alert the Coordinator. Whether to limit access is a decision for a person.

## In your proposal

- Ask how the customer pays before you recommend either one.
- Say which parts end by themselves and which need an automation. Never promise that canceling removes all access.
- Creating, changing, or canceling billing affects real customers. Get a clear yes first, and suggest a test with one sample contact.

## Next

- [Satellite index](index.md)
- [Generators](generators.md)
- [Automation Triggers](automation-triggers.md)
- [Generic chain 07, Subscription Service](../chains/generic/generic-07-subscription-service.md)
