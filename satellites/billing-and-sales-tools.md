# Billing and sales tools: which one, and when

- Purpose: Explains how to choose among estimates, proposals, Sales Rooms, items, packages, subscriptions, Portal Bank, and payment options.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Choose billing and sales tools by what the business wants to accomplish. Estimates and proposals are mostly interchangeable, a Sales Room is a living micro-site for one contact, and a Subscription Plan and a Recurring Invoice Generator fit different ways of paying. Portal Bank holds hour, appointment, or money credit that clients refill through a checkout.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's Architect interview, December 25 and 26, 2026. Product facts were checked against the
> production code on December 26, 2026.
>
> **How to read the labels:** *(Mike)* is his own words. *(Mike, call summary)* is the interview
> call's summary of his answer, not word for word. *(checked)* was read in the code.
> marks something not built, limited to some accounts, or unconfirmed.

## Estimate or proposal (Mike, 2026-12-25)

Estimates and proposals are mostly interchangeable. The choice depends on the business, the use
case and the presentation it wants. *(Mike)*

| Use | When |
|---|---|
| **Estimate** | The client asks for a price, or a long conversation has to become a line-item rundown. A window installer gives an estimate: the homeowner sees every line and the math is in front of them |
| **Proposal** | The business needs to convince the client, or wants a more formal presentation. Its real edge is the storytelling around the price |

- **Both can offer choices.** A proposal can hold a choice block where the client picks options
  and the total adds up. An estimate does the same as a **Dynamic Estimate**: for example ten
  lines, two of them mandatory, the others optional, and the total follows as the client selects
  and changes quantities, then approves. *(Mike, call summary; checked)*
- **On a Dynamic Estimate, two marks do different jobs** *(checked)*: a **required** line is
  already ticked and the client cannot remove it; a **locked** line has a fixed quantity, and if
  it is optional the client can still leave it out.
- Clients say "quote" and "estimate" for the same thing. The SuiteDash name is Estimate.
- An **Estimate Generator** builds a fresh estimate for a client on the spot. It is not a saved
  estimate used as a template.

## Proposal Content Library or Dynamic Proposal Generator (Mike, 2026-12-25)

- **Content Library:** staff write proposals by hand and keep reusing the same few pages in
  different mixes.
- **Dynamic Proposal Generator:** the proposal is nearly the same every time. *(Mike confirmed
  both as "totally right".)*
- A proposal has two automation triggers of its own: **approved** (signed) and **rejected**.
  *(checked)* They are set on the Generator, and each proposal is created carrying them.

## Proposal or Sales Room (Mike, 2026-12-25)

- **A proposal is held frozen.** It should not change between delivery and signing. Even one
  changed word is "like a betrayal trust almost". *(Mike)*
- **A Sales Room is a living micro-site for one contact.** Use it when a sale takes several
  conversations and the buyer needs one place to come back to. It is unlisted and reached by a
  coded link sent only to that person, who is told to bookmark it. Typical pages: What We Covered,
  Next Steps, What I Need From You, How to Reach Me. *(Mike, call summary)*
- **Keeping it current.** Staff edit its pages. An automation keeps it current through **Custom
  Fields**: put a Dynamic Data Placeholder on the page, and when a Deal moves Stage, Set Custom
  Field Value changes what the buyer reads at the next visit. A Custom Field can hold a whole
  paragraph. Send a "go back and check your Sales Room" email at the same moment. *(Mike, call
  summary; placeholders filled at each visit: checked)*

**What a Sales Room cannot do today** *(checked)*:

- No automation action edits a Sales Room, moves its pages or adds files to it. The only one is
  **Sales Room Generator**, which creates it; running it again for the same contact keeps the
  room they already have.
- It has no file upload block. Mike described buyers uploading files there; today, collect files
  with a **File Request** and link to it from the room.
- It is plan-gated along with proposals.

## Items, add-ons, packages and price bumps (Mike, 2026-12-25)

| Tool | What it is | Price and period |
|---|---|---|
| **Item** | One product or service | Its own, one-time or subscription |
| **Add-on** | An upsell to something already being bought. Can be offered only when a chosen item or package is selected | Its own, one-time or subscription |
| **Price Bump** | An upsell that raises the price of the line it is attached to | An amount only; it follows the line's period |
| **Package** | Several items and add-ons sold as one deal | The package's own. Everything inside loses its own price and period |

**Add-on or price bump?** *(Mike, call summary)*

- **Add-on: stands on its own.** A $40 a month item with a $10 a month add-on makes two
  subscriptions and two card charges. If the $10 is declined, the $40 continues. The cost is
  clutter: five add-ons make six lines on the client's card statement.
- **Price bump: one line.** The same $40 item with a $10 bump becomes $50 a month; a $40 a year
  item becomes $50 a year. The statement shows one line, but if the charge fails, all of it
  fails.
- A price bump can also be attached to an add-on, and it is multiplied by the line's quantity.
  *(checked)*

**Why packages sell.** Ten $100 services plus a few bonus items, sold together for $700. The
client spends more than they would buying piecemeal and sees more value, because it all comes in
one deal. *(Mike)*

## Attach automations to what was bought, not only to the invoice (Mike, 2026-12-25)

"When the invoice is paid, do these automations" is a blunt instrument. Items, add-ons, packages
and price bumps each carry their own automations, so what runs is exactly what was on the
document. Mike calls this turning a blunt instrument into "a surgical instrument".

- **They run at three moments:** invoice paid, estimate approved, proposal signed. Each moment has
  its own set of automations. *(checked)* The help article leaves out proposals.
- **Only saved ones carry them.** A line typed by hand, not linked to a saved item, starts
  nothing of its own. *(checked)*
- **Purchase-driven access:** tie the item or package to what it unlocks: an LMS Product, a Circle
  that opens shared folders and pages, a private community. The client's whole experience can be
  built from what they bought. *(Mike, call summary)*

**Design habit:** one checkout or invoice can sell ten things. Put each thing's delivery steps on
that item or package, and keep on the invoice only what is true for every buyer.

## Subscription Plan or Recurring Invoice Generator (Mike, 2026-12-25)

There is no black-and-white answer. It depends on what the business wants to accomplish, how it
traditionally does business, and what it and its customers prefer. *(Mike, call summary)*

| | Subscription Plan | Recurring Invoice Generator |
|---|---|---|
| Fits | A more modern arrangement: a card or bank account is charged every period | A traditional or enterprise arrangement: payment by check or wire |
| Strength | Programmatic and verifiable; paid portal access can depend on it | Each period sends a numbered invoice both companies can file and reference |

- A Recurring Invoice Generator can also charge a saved card or bank account, with its **AutoPay**
  setting. Without an authorized payment method the invoice simply stays open. *(checked)* So
  "wants invoice numbers" and "wants automatic payment" are not opposites.
- A Recurring Invoice Generator is not a saved invoice. It is a factory that produces one each
  period.
- What a subscription ends by itself, and what needs an automation: [automation-model](automation-model.md).
- Open: whether a Subscription Plan and a Recurring Invoice Generator should ever bill the same
  client together. Until Mike answers, do not use both for the same fee.

## A flat monthly fee plus extras (2026-12-25)

Mike expected an **Accumulating Invoice Generator** to hold a locked flat-fee line that stays
after each reset. It cannot. *(checked)* When it issues its invoice, the lines billed are removed,
and only taxes and discounts can be kept. A flat fee typed as a normal line is billed once and is
gone the next month. This is on the list of product gaps, and Mike has not chosen a replacement
design.

**Until then** *(inference, not Mike's words)*: bill the flat fee with a Recurring Invoice Generator
or a Subscription Plan, use the Accumulating Invoice Generator for the extras only, and say
plainly that the client receives two bills.

## Portal Bank: selling and refilling hours, appointments or money credit (Mike, 2026-12-25)

- **Refills go through a checkout.** Build a Checkout Form with items or packages that carry the
  Adjust Contact Balance automation, and place it where the client already goes, such as their
  Dashboard. The client buys another five or ten hours, and payment fills the balance. *(Mike)*
- **The client can see the balance** but cannot buy from inside Portal Bank.
- **Nothing tells the client the balance is low.** Only the account owner gets that email, and
  Trigger Logic cannot read these balances. Never promise an automatic low-balance reminder to the
  client. *(on the gap list)*

## Payment gateway (Mike, 2026-12-25)

**Stripe is the preferred gateway.** SuiteDash works with every gateway it offers, but Stripe opens
the most ways to pay, including Apple Pay and Google Pay. A business with its own preference, or
with an account already open at Square, for example, can use that.

- In a two-way conversation, ask which gateway the business has.
- In a ready-made journey there is nobody to ask, so do not assume one. List "a connected payment
  gateway" as something the business needs.

## Payment types: checks, wires and payments recorded by staff (Mike, 2026-12-25)

- Payment types such as Check and Wire Transfer exist already. Only staff see them, when they
  record a payment made outside the gateway.
- Staff can also charge a saved card, or open the invoice and enter the client's card while on the
  phone.
- The client pays an invoice through the gateway only.
- **A check still moves the workflow.** When a staff member records a payment that covers the whole
  invoice, the Invoice Paid automations run, the same as for a card. A partial payment does not
  run them. They run once per invoice. *(checked)*

## Getting a payment method on file early (Mike, 2026-12-25)

A very common need: ask for a card early in onboarding, wait, and continue when it arrives.

- **Continue automatically:** Card on File Added, Bank Account Added and Bank Account Validated are
  automation triggers. *(checked)*
- **Asking is not an automation step.** "Request Authorized Payment Info" is sent by a staff
  member from the contact's record. *(checked; on the gap list)* A design must show it as a staff
  step, or remind the client another way, such as the Pop-Up Notice pattern in
  [content-and-website-tools](content-and-website-tools.md).

## Ask about costs, and suggest expenses (Mike, 2026-12-25)

Whenever a design creates an item, add-on, package or subscription, **ask whether it has a fixed
cost**, such as materials or a contractor, and offer to set up an expense or a **Recurring Expense
Generator** for it.

Example: a logo sells for $500 and the designer charges $200. The item is $500 and the expense is
$200. Now the business can see its margin. Mike: expenses are "really the only true way that we can
help them with business intelligence as far as the health of their business."

## Name the reports to watch (Mike, 2026-12-25)

A finished design names the one or two reports the business should check, and how often. Mike
agreed to this and did not say which reports; choose them from what the workflow is meant to
improve.

## Does the business need Deals at all? (Mike, 2026-12-25)

No black-and-white answer. *(Mike, call summary)*

- **Forecasting money in the pipeline requires Deals.** Circles cannot do it.
- Automations can run when a Deal enters or leaves a Stage, including Stages it skips.
- Some businesses drag Deals by hand and let the Stage automations do the rest.
- The count per Stage helps a team of five see its load.

If none of these matter, Circles alone can carry the process. When Deals are used, mirror their
Stages as Circles ([architect-mindset](architect-mindset.md), section 5).

## Next

- [Satellite index](index.md)
- [Subscription Plan or Recurring Invoice Generator](subscription-or-recurring-invoice.md)
- [Proposal or Document](proposal-or-document.md)
- [One Proposal Generator per Circle pricing tier](one-proposal-generator-per-circle-pricing-tier.md)
- [Generators](generators.md)
