# Niche chain 22: Business Formation

- Purpose: A worked example of how to set up SuiteDash for a business formation and document filing service.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the service actually works.

> **Based on:** [checkout-led-instant-client](../generic/generic-03-checkout-led-instant-client.md) + [subscription-service](../generic/generic-07-subscription-service.md) + [staff-mediated-intake](../generic/generic-09-staff-mediated-intake.md)

## When this chain fits

This fits a filing service, not a law firm, in this example a Texas service with a filing manager and one or two clerks. It handles Texas LLC formations with yearly reminders, registered agent service, and state document orders.

Three workflows cover that work. A Texas LLC formation goes from the order and questionnaire through the filing authorization, payment with the state fee passed through, filing, certificate delivery, and yearly franchise tax reminders. Registered agent service goes from the order, agreement, and consent through the yearly subscription, the change filing, service of process and mail alerts, renewal, and resignation. State documents on order cover a certificate of fact or certified copies, with a quote that passes the state fee through at cost, payment, the order, and delivery.

## How this kind of business usually runs

- The Texas filing fee for an LLC Certificate of Formation, Form 205, is 300 USD, and expedited handling adds 25 USD. Filing is online through the state's filing system.
- Formation services typically charge a service fee on top of the state fee and pass the state fee through at cost. In this example the formation service fee is 249 USD plus the 300 USD state fee, and 25 USD more if expedited.
- National registered agent services charge about 125 USD a year. This example uses 125 USD a year.
- Texas requires every LLC to keep a registered agent and registered office. Failing to do so can end in involuntary termination.
- A change of registered agent is filed on Form 401 for a 15 USD fee. The new agent must consent in writing, and the consent is kept but not filed.
- Every Texas LLC files franchise tax by May 15. At or below the no-tax-due threshold, it files only a Public Information Report. The threshold was 2.47 million USD for 2025 reports and 2.65 million USD for 2026.
- Since March 2025, U.S.-formed companies no longer file beneficial ownership reports with FinCEN.
- A service that is not a law firm must not give legal advice. Customer text says so and points the customer to an attorney or CPA.

## Workflow 1: Texas LLC formation

The customer is a person starting a Texas business. The decision is signing the filing authorization and paying. Payment is made before filing. The filed, stamped certificate is delivered in the portal. The authorization reads the client's own answers, so the clerk files exactly what the client signed. Name checking and filing happen in the state's system.

1. **Order.** The customer submits the order form with the company answers. A new order is recorded, and an email states the price and says the service does not give legal advice.
2. **Name check.** A clerk checks the proposed name in the state's system. If the name is available, send the filing authorization. If the name is taken, tell the customer and ask for another name.
3. **Sign and pay.** The customer signs the filing authorization, which shows the answers the clerk will file. If it is not signed, follow up. When it is signed, invoice the standard filing or the expedited filing, including the state fee at cost.
4. **File.** When the invoice is paid, the clerk files Form 205 in the state's system and enters the file number. Create the company records folder for the filed documents.
5. **Deliver.** When the filing is recorded, deliver the stamped certificate in the portal, send the next-steps note for the first weeks, and start the follow-ups.
6. **Correction.** If the state asks for a correction, the clerk fixes it and refiles. What to fix depends on the state's reason, so this stays with a person.
7. **Every May.** On May 1, send the franchise tax reminder, ahead of the May 15 filing date, and point the customer to a CPA or attorney for advice.

## Workflow 2: Registered agent service

The customer is a Texas company. The offer is a yearly service, in this example 125 USD a year. The decision is signing and paying the first year. Papers and mail are scanned to the portal the same day. Lawsuit alerts escalate until the client confirms. Accepting papers is physical. Everything after the scan can run on its own.

1. **Order.** The company submits the order form. The registered agent agreement, including the service's consent to act, goes back for signature.
2. **Pay.** When the agreement is signed, invoice the first year. When it is paid, start the service and the notices.
3. **Change filing.** If the company is switching from another agent, the clerk files Form 401 in the state's system after payment, and records that the service is the agent on record. The written consent is kept, not filed.
4. **Papers and mail.** When papers or mail are delivered to the service, a person accepts them, scans them, and sets the status. Service of process is uploaded and the client is alerted. If the service notice is not opened, escalate. Ordinary mail is uploaded with a mail-received notice.
5. **Call.** If the papers are a lawsuit, a person phones the client and the second contact, because a deadline can be short.
6. **Renewal.** Each year, the subscription renews. When the year is paid, service continues. If renewal fails, warn the client. If service ends, tell the client.
7. **Resign.** If service has ended and the company has not named a new agent, the clerk files the service's resignation in the state's system.

## Workflow 3: State documents on order

The customer is an owner, bank, or lender that needs state proof, such as a certificate of fact or certified copies. The offer in this example is 49 USD plus the state fee at cost. The decision is paying the quote. Payment is made before ordering. The document is delivered in the portal. The state fee goes on the invoice from the field the clerk fills. A refund step is not installed yet, so a refund stays with a person.

1. **Order.** The customer submits the order form with what is needed, which company, and by when. A new order is recorded.
2. **Fee.** The clerk looks up the state fee in the state's system and enters it. The invoice then bills the service fee plus the state fee at cost.
3. **Order.** When the invoice is paid, the clerk orders the document in the state's system and uploads it to the orders folder. If the due date is close, flag it.
4. **Deliver.** When the document is uploaded, send the delivery email. If the document is not available, tell the customer, and handle any refund by hand.

## Gates and constraints

- Do not file a formation before the filing authorization is signed and the invoice is paid.
- Pass state fees through at cost, and keep them separate from the service fee on the invoice.
- Do not give legal advice. Say so in customer text, and point the customer to an attorney or CPA.
- Keep the registered agent's written consent, even though it is not filed.
- Escalate service of process until the client confirms, and call when the papers are a lawsuit.

## Configuration notes

- Name availability, filing, state fee lookup, and resignation are done in the state's system, then recorded in SuiteDash.
- The filing authorization should show the client's own answers, so the filed document matches what was signed.
- Yearly franchise tax reminders are timed for May 1, before the May 15 deadline.
- Sample fees are examples from the research, and state fees change, so check the current state fee before quoting.

## What stays with a person

- Checking a name, filing, and correcting a filing in the state's system.
- Accepting and scanning papers and mail.
- Calling the client about a lawsuit.
- Looking up a state document fee, ordering the document, and issuing a refund.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
