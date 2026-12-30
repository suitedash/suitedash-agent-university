# Niche chain 13: eCommerce

- Purpose: A worked example of how to set up SuiteDash for a small product brand.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the brand actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [checkout-led-instant-client](../generic/generic-03-checkout-led-instant-client.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

This fits a small product brand, in this example a hand-poured candle company with an owner and 1 to 4 makers and packers, that sells on its own storefront and also runs custom orders, wholesale accounts, and a subscription club. The storefront stays on the commerce platform. SuiteDash runs the relationships around it: custom orders, stockists, and club members.

Three workflows cover that work. A custom-label order goes from request and quote through a deposit, a proof, production, the balance, and shipping. A wholesale account goes from application and approval to order sheets, reorders, and later payment terms. A subscription club covers sign-up with consent, monthly boxes, failed payments, and online cancellation.

## How this kind of business usually runs

- Custom makers commonly take a 50 percent deposit, send a proof with limited revision rounds, and start production only after approval. The deposit is often non-refundable once work starts.
- Wholesale applications usually require a resale certificate. Opening minimums of 250 to 500 USD are common, and net terms come after on-time prepaid orders. Wholesale prices are often about half of suggested retail.
- Orders placed by mail, internet, or telephone should ship within the time stated, or within 30 days if no time is stated. If the brand cannot ship in that time, it tells the buyer the new date and the buyer's right to cancel for a full, prompt refund.
- A subscription sold online needs clear terms before sign-up, express consent to the renewal, online cancellation for online sign-ups, and an annual reminder. State automatic renewal laws, including California's, set these duties. The federal click-to-cancel rule was vacated in July 2025, and other federal and state rules still apply.

## Workflow 1: Custom-label order

The customer is a couple, event planner, company, or shop ordering custom-label products, in this example from 24 pieces. The decision is signing the quote and terms. Payment is a 50 percent deposit, then 50 percent before shipping. The proof approval form puts approval in writing, and a delay notice keeps the brand inside the shipping rule. Refunds on cancellation stay a person's action in the payment processor.

1. **Request.** The customer submits the custom order request form with the order details and any artwork. A deal opens on the custom orders pipeline, with the amount left at zero until the quote is set, and the brand owner is told.
2. **Can we make it, and price.** The owner decides whether the brand can make the order and what it costs. Capacity and pricing stay with a person. If yes, send the quote and terms for signature. If no, decline the request and move the deal to lost.
3. **Accept and pay the deposit.** The customer signs the quote and terms. When it is signed, the 50 percent deposit invoice follows, due on receipt, payable by card. The deposit line uses the order price, so the quantity carries the dollar amount. If the quote is not accepted, a reminder schedule follows up, and the deal can move to lost. When the deposit is paid, the deal moves to deposit paid and the custom order project opens.
4. **Proof.** The studio designs the label proof. Completing the proof task sends the customer the link to the proof approval form.
5. **Approve.** The customer approves the proof or asks for changes. Approval tells the order coordinator and starts the production and shipping clock, in this example 21 days. If changes are requested, the coordinator is told and the proof is revised before approval. If the shipping date is missed, the brand owner is told, so the buyer can be given the new date and the right to cancel for a full refund.
6. **Make.** After approval, the makers print, pour, cure, label, and pack. The making itself stays with a person.
7. **Balance.** When the order is packed, the balance invoice for the other 50 percent goes out, due on receipt. Payment tells the coordinator to ship.
8. **Ship.** Staff ship the order, enter the tracking, and mark it shipped, which moves the deal to delivered. A follow-up schedule can check in after delivery.

## Workflow 2: Wholesale account

The customer is an independent shop. Wholesale is offered at about half of retail. The decision is approval of the application. Payment is prepaid by card or bank, and Net 30 comes after three on-time orders. Shops fill in order sheets instead of emailing orders.

1. **Apply.** The shop submits the wholesale application with store details and a resale certificate. The brand owner is told the application arrived.
2. **Approve.** The owner checks the resale certificate and approves or declines. Credit and brand fit stay with a person. Approval sends the shop portal access and the wholesale page, which holds the reorder form, the line sheet, and photos. A decline is sent without opening an account.
3. **Order.** The shop requests an order sheet. The prepaid order sheet, or the Net 30 order sheet once those terms are granted, lists every wholesale line at its wholesale price, with quantities at zero for the shop to fill in. When the shop approves the sheet, it converts to an invoice. A prepaid invoice is due at once. A Net 30 invoice is due in 30 days. In this example, an opening order must reach 250 USD and a reorder 150 USD before it can be approved. When the order is approved, the coordinator is told to pack it.
4. **Ship.** Staff pack and ship the wholesale order. The physical work stays with a person.
5. **Reorders.** After each order, reminders go to the shop at about 45 and 75 days, and the owner is prompted to call at about 100 days if there has been no reorder.
6. **Net 30.** After three on-time orders, the owner decides whether to switch the shop to Net 30. That credit decision stays with a person. When it is granted, the shop is told, and later order sheets use the Net 30 version.

## Workflow 3: Subscription club

The customer is a shopper who wants a recurring box, in this example 34 USD a month or 90 USD a quarter. The decision is joining. Payment is a card subscription, and a box is packed after each payment. The workflow is built around renewal rules: disclosure, consent, online cancellation, and a yearly reminder. Skipping a month needs a pause step that does not exist, so members can cancel and rejoin instead.

1. **Join.** The club checkout form shows the disclosure and asks for consent, and takes the first payment in the same checkout, for the monthly or the quarterly plan. The welcome follows, and the yearly reminder is scheduled.
2. **Each payment.** When a subscription payment is received, the packing alert tells staff to pack a box.
3. **Pack and ship.** Staff pack and ship the box. The physical work stays with a person.
4. **Failed payment.** When a payment is unpaid, the member gets an email asking them to update the card.
5. **Cancel.** The member uses the cancel form. The membership ends at once, and nothing more is charged. The member is told the membership has ended.

## Gates and constraints

- Do not start production on a custom order before the proof is approved.
- Do not ship a custom order before the balance is paid, unless other terms were agreed.
- Do not approve a wholesale account before the resale certificate is checked.
- Grant Net 30 only after the owner's credit decision.
- Show renewal terms and collect consent before charging a club subscription, and let members cancel online.
- If a stated ship date will be missed, tell the buyer the new date and the right to cancel for a full refund.

## Configuration notes

- The custom order deal amount starts at zero until the quote is set.
- Deposit and balance invoices read the order price from a field, so the quoted price has to be recorded before those invoices are raised.
- Wholesale minimums are checked before an order sheet can be approved.
- A pause for skipping one club month is not available, so cancellation and rejoining is the path.
- Sample prices and minimums are examples, not a pricing recommendation.

## What stays with a person

- Deciding whether a custom order can be made, and pricing it.
- Designing the proof, and making and packing the products.
- Approving wholesale accounts, and deciding on Net 30.
- Shipping, and refunds in the payment processor.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
