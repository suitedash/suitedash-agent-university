# Niche chain 27: Manufacturing

- Purpose: A worked example of how to set up SuiteDash for a manufacturer or supplier.
- Last updated: Wednesday, December 30, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [staff-mediated-intake](../generic/generic-09-staff-mediated-intake.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

This fits a manufacturer that makes and supplies products for distributors, retailers, and business buyers, from standard lines to made-to-order runs. It also fits wholesale and distribution accounts that buy from a price list. Customers plan around lead times, so the business quotes clearly, confirms every order, and keeps customers updated from production through shipping.

The overall journey is an inquiry with the products and quantities needed, a reply with pricing and lead times, an order confirmation, production and shipping updates, delivery, invoicing on the account terms, handling of shortages or returns, and reorders.

Three workflows cover that journey. A made-to-order or custom production order is the most detailed path, and it creates the inquiry form, Company setup, quote, order confirmation, production updates, and document folders that the other two reuse, so it is the recommended first build. A new wholesale account differs in the entry, an account application, in the decision, which includes approving the account and its payment terms, and in pricing, which comes from a price list. Repeat orders from established accounts differ in the entry, a purchase order from a known account, and in the follow-up, which watches promised ship dates and reorder timing.

## How this kind of business usually runs

- A buyer inquires with the products and quantities needed, and the business replies with pricing and lead times. Prices depend on quantities, specifications, and delivery terms. Lead times are confirmed when the order is placed.
- For custom or contract manufacturing, a quote depends on how complete the request is. A complete request usually includes drawings with revision control, 3D models that match the drawing revision, the material with its grade, finish and coating requirements, expected volume and order pattern, any certifications required, packaging and shipping details, and required documentation such as inspection reports or certificates of conformance.
- Buyers sometimes sign a mutual nondisclosure agreement before releasing drawings.
- A good shop often comes back with clarification questions. Answers are best given in writing.
- A complete custom quote usually separates one-time tooling or engineering costs from the per-unit price, gives per-unit prices at the requested quantities, states lead times for the first article and for production, gives a validity period, often 30 to 90 days, and lists assumptions, exclusions, and terms.
- After a custom quote is awarded, the path often runs through a supply agreement, the first purchase order, a first article that the buyer approves, and then production release.
- New wholesale accounts often start on prepay or a deposit. Net terms usually come after a signed credit application, references, and a payment history. Opening accounts on a deposit, for example 50 percent up front, is common.
- Net 30 is a common wholesale term in the US. Terms and credit limits are reviewed over time, and new orders may be held when an account is past due.
- Customers confirm orders, follow production and shipping, and find invoices and price lists in one place.

## Workflow 1: Made-to-order or custom production order

The ideal custom order collects a complete request, answers clarification questions in writing, quotes tooling and per-unit prices with lead times and a validity period, confirms the order and the lead time, collects any deposit, keeps the customer updated through first article, production, and shipping, delivers the documents, invoices on the agreed terms, and handles shortages or returns quickly.

1. **Inquiry.** An inquiry form collects the products, quantities, specifications, and any required delivery date, and lets the buyer upload drawings or specifications. The confirmation says the business will review the request and reply with pricing and lead times. The inquiry enters as a Prospect.
2. **Account setup.** Business buyers are set up as Companies, with the buyer as the Primary Contact who acts for the company.
3. **Completeness check.** Staff check whether the request has the drawings and revision, material, finish, quantities, packaging, and documentation the quote needs. If something is missing, ask for it through the portal or by email before quoting.
4. **Nondisclosure agreement.** If the business or the buyer requires one before drawings are shared, send it for signature.
5. **Clarifications.** Send any questions about the specifications in writing, and record the answers on the deal.
6. **Quote.** Send an estimate with quantities, specifications, delivery terms, and lead times. For custom work, separate tooling or engineering costs from the per-unit price, show prices at the requested quantities, and list assumptions and exclusions. Freight, tooling, and custom packaging are listed separately if they apply. Set the estimate's validity period. Follow up if the quote has no reply.
7. **Order confirmation.** When the buyer accepts, confirm the order details and the lead time. Convert a new buyer to a Client and send the portal invitation. Ask for the buyer's purchase order.
8. **Deposit.** New accounts can be invoiced a deposit, for example 50 percent, when the order is placed. For tooling, the agreed tooling payment schedule is invoiced as agreed.
9. **First article.** Where the order includes a first article, share the first article and its inspection documents in the portal, and ask the buyer to approve it or list deviations. Approval of the first article stays with the buyer and the business.
10. **Production and shipping updates.** Keep the customer updated from production through shipping, and share tracking when the order ships. Send shipping updates to customers who opted in to texts. SMS needs Twilio. Watch for confirmed orders close to their promised ship date that have not shipped.
11. **Documents.** Keep quotes, order confirmations, invoices, price lists, and any certificates or inspection reports in the customer's portal.
12. **Invoicing.** Invoice the balance on the terms agreed for the account, with freight and handling listed. Ask customers to quote the invoice number and purchase order number with payment.
13. **Shortages and returns.** Ask customers to report any shortage or damage within the stated time after delivery, and sort it out quickly.
14. **Reorders.** Watch for regular accounts that have not reordered on their usual schedule, and follow up. Send reorder reminders to customers who opted in.

## Workflow 2: New wholesale account

The ideal new wholesale account collects an application, checks that the business is real, decides separately whether the buyer may see prices, how the first order is paid, and whether credit terms are offered, confirms the first order, and moves the account to terms only after a payment history.

1. **Account application.** A wholesale inquiry form collects the legal name and trade name, addresses, contact details, the products of interest, and the expected first order. Ask for a resale certificate if the business would otherwise charge sales tax.
2. **Company setup.** Set the buyer up as a Company, with the buyer contact as the Primary Contact.
3. **Verification.** Staff check that the business is real before the first order ships, for example by matching the legal name to the state registry, checking the business email domain, and calling the number on the buyer's own website. A residential or freight-forwarder ship-to address on a first order is a reason to check further.
4. **Price access.** Decide whether the buyer may see the price list. If approved, share the price list in the portal.
5. **Credit application, only if terms are requested.** If the buyer asks for payment terms, collect a signed credit application with trade references and a bank reference. Use the same written criteria for every applicant. Credit decisions and any decline wording should be reviewed with a legal or credit adviser, because business credit decisions can fall under credit rules.
6. **Terms decision.** Decide the first-order payment and whether terms are offered. New accounts commonly start on prepay or a deposit. Record the decision and the terms on the Company.
7. **First order.** Quote or confirm the first order from the price list, with quantities, delivery terms, and lead times. Invoice the deposit or prepayment if that is the agreed term.
8. **Production or fulfillment and shipping.** Keep the customer updated through shipping and share tracking.
9. **Invoicing.** Invoice on the agreed terms, and ask for the invoice number and purchase order number with payment.
10. **Moving to terms.** After on-time payments, the business may offer net terms with a written limit. Review limits and terms periodically, and after late payments.

## Workflow 3: Repeat orders from established accounts

The ideal repeat order starts from a purchase order by a known account, is confirmed with the lead time, is tracked through production and shipping, is invoiced on the account terms, and is followed by a reorder check.

1. **Purchase order received.** The account sends a purchase order through the portal or to staff, who record it. Check it against the account's agreed prices and terms.
2. **Order confirmation.** Confirm the order details, quantities, and lead time in writing, and place the confirmation in the portal.
3. **Account standing.** Before shipping on terms, staff check whether the account has overdue invoices. Holding new orders for past-due accounts is the business's own policy decision.
4. **Production and shipping.** Update the customer from production through shipping, and share tracking when the order ships. Watch for confirmed orders close to their promised ship date that have not shipped.
5. **Backorders or shortages.** If part of the order cannot ship on time, tell the customer what will ship, what is delayed, and the expected date.
6. **Invoicing.** Invoice on the account terms, with freight and handling listed.
7. **Delivery issues.** Handle any shortage, damage, or return reported within the stated time.
8. **Reorder timing.** If a regular account has not reordered on its usual schedule, follow up. Send reorder reminders to customers who opted in.

## Gates and constraints

- Quote from the products, quantities, specifications, and delivery terms given, and confirm lead times when the order is placed.
- Convert a new buyer to a Client before invoices are made available, because an invoice needs the Client role.
- Keep new-account payment terms and credit decisions with a person.
- List freight, tooling, and custom packaging separately when they apply.
- Tell customers early when an order will not ship by the promised date.
- Keep drawings and specifications shared under a nondisclosure agreement in the customer's own folders.

## Configuration notes

- Production planning, inventory, and shipping usually stay in the manufacturer's own systems. SuiteDash holds the customer relationship, quotes, order confirmations, documents, and billing.
- Business buyers are Companies, and invoices and projects are assigned to the Company.
- SMS needs Twilio.
- Sample deposits, terms, and validity periods in the research are examples, not a recommendation.
- Credit rules for wholesale accounts vary. This page does not give legal advice.

## What stays with a person

- Reviewing specifications, answering technical questions, and pricing.
- Confirming lead times and orders.
- Approving accounts and payment terms.
- Production, shipping, and handling shortages or returns.
- Approving a first article with the buyer.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
- Related: [niche chain 13, eCommerce](niche-13-ecommerce.md)
