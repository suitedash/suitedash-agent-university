# Niche chain 06: Bookkeeping

- Purpose: A worked example of how to set up SuiteDash for a bookkeeping business.
- Last updated: Wednesday, December 30, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

The architect library covers bookkeeping and tax preparation inside its accounting and tax chain, now carried in full by [niche chain 01, Accounting / CPA](niche-01-accounting-cpa.md). Read that chain alongside this one.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [appointment-led](../generic/generic-02-appointment-led.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

This fits an independent or small bookkeeping firm, usually 1 to 10 people, that keeps the books for US small businesses on QuickBooks Online or Xero. Seasonal tax preparation is outside this chain and is covered by [niche chain 21, Tax Preparation](niche-21-tax-preparation.md). In a two-person firm, one person owns the client relationship and reviews the work, and a staff bookkeeper does the monthly close. A solo operator does both jobs, and the review step becomes a self-review checklist. A solo operator may also need to move the close target, for example from business day 10 to business day 15.

The overall journey is an inquiry or a booking, qualification against transaction volume and the condition of the books, a priced offer, a signed agreement with a payment authorization, onboarding of access and documents, a monthly close tied to payment, a scope or volume review, and offboarding with an access handover.

Three workflows cover that journey. The consultative monthly bookkeeping retainer is the core recurring model, and it creates the Circles, proposal, engagement letter, folders, and checklists that the other two reuse, so it is the recommended first build. The catch-up and clean-up project differs in the entry, a paid diagnostic booking, in the decision, which follows a written findings report, and in payment, a deposit and a balance. The self-service low-volume subscription differs in the entry, a public checkout, in the decision, which is the client choosing a plan, and in payment, a native subscription.

## How this kind of business usually runs

- Practitioners usually price only after seeing the books, either through read-only access or from about two months of bank and card statements. Many do not give a price on the discovery call.
- Monthly packages are often tiered by transaction volume and number of accounts, with a one-time onboarding fee. Catch-up work is quoted separately, because it is a different scope.
- A signed engagement letter commonly carries the services and volume limits, the exclusions, the client's document deadline, the close target, the fees, the payment authorization, and termination on notice, often 30 days.
- Most firms bill the monthly fee in advance on the 1st, often by automatic ACH debit. Some bill on the 15th, and some bill after the work on net 30 terms.
- Recurring ACH debits need the client's authorization. For business accounts, the Nacha rules call for an agreement that binds both parties to those rules. The engagement letter or service terms usually carry that language, and the firm keeps the authorization record.
- Each month the client is asked for statements. Requests that do not name the month and the account lead to duplicates and missed months. Some firms pull statements themselves through read-only bank access, because clients do not always upload.
- The close follows a fixed rhythm: reconcile, collect client questions into one list, review, and deliver reports by a set business day.
- Written billing policies often say that work pauses when payment is missing.
- Catch-up and clean-up are often priced from the monthly fee times the number of months, with a minimum, and billed half up front and half on delivery. Some firms charge for a diagnostic review first, some credit an assessment fee, and some offer a free health check. Clean-up pricing can be flat, hourly, or capped.
- When a client leaves, the handover includes removing the firm's access to the accounting software, the bank, and payroll, and revoking any IRS authorization such as Form 8821 or Form 2848 if the firm holds one.
- The accounting software stays the system of record. Access is granted when the client's administrator invites the firm. The firm does not collect bank or software passwords in forms.

## Workflow 1: Consultative monthly bookkeeping retainer

The ideal monthly engagement qualifies quickly, prices only after seeing the books, sends one written proposal, signs an engagement letter that carries the ACH authorization, has a payment method on file before work starts, and runs a structured onboarding checklist. The monthly cycle then repeats: bill in advance on the 1st, request statements named by month and account, reconcile, review, and deliver reports by a fixed business day. Payment holds, volume-based repricing, and a clean written offboarding complete the model.

The customer is a US small business, often an LLC or S corporation with roughly 50 to 500 transactions a month, on QuickBooks Online or Xero, often with a payroll provider, whose books are current or less than 3 months behind. The example offer has three monthly tiers plus a one-time onboarding fee, and includes categorization, reconciliation of every account, a monthly profit and loss statement and balance sheet by business day 10, and a question list. It excludes tax returns and payroll processing. The sample prices in the research are examples, not a pricing recommendation.

1. **Inquiry and discovery booking.** A website inquiry form asks about the entity, the accounting software, the accounts, payroll, monthly volume, and whether the books are current or behind, and lets the prospect book a free 20 to 30 minute discovery call in the same visit. The form creates a Prospect and the Company, and adds the prospect Circle. A prospect who has not been invited to the portal does not receive the system's appointment notice, so the booking confirmation is also sent as a direct email to the prospect. If the email matches an existing contact, the known-contact path updates the record and does not create a second deal. If the Company name closely matches another Company, staff check the link.
2. **Discovery call.** The owner confirms fit and scope and does not quote a price on the call. The appointment's completed event fires automatically after the end time whether or not the prospect attended, so it only emails staff to log the outcome. If the prospect did not show, staff cancel the appointment and email a link to rebook. If the prospect cancels, staff are alerted and send a rebook link.
3. **Fit decision.** If the prospect is a fit, the owner applies an Auto-Template that sends the next steps and a secure upload link for pricing. If the prospect is not a fit, the owner refers them out the same day.
4. **Pricing input.** Before pricing, the firm asks for read-only access to the books or for two months of bank and card statements. A prospect who has not been invited cannot log in, so a file request sent to them is skipped. The next-steps email carries the file request's public upload link instead. If no access or statements arrive after 7 days, staff follow up by phone, and the inquiry can be marked lost.
5. **Proposal with packages.** The portal invitation is sent before the proposal, so later document and invoice emails reach the client. The owner sends one proposal with tiered packages based on transactions and accounts, the onboarding fee, a note that catch-up is quoted separately, and an expiry date. If the firm prefers not to invite the prospect before signing, the approve link can be copied and sent directly. Do not send the proposal while the pricing fields are blank, because the placeholders would be empty.
6. **Decision.** The prospect approves or declines. A decline is recorded and the prospect can be kept for later follow-up. If the proposal expires, the owner resets it or marks the inquiry lost.
7. **Engagement letter.** When the proposal is approved, the prospect is converted to a Client. Each package's own actions on approval record the chosen package, the monthly fee, and the onboarding fee, then generate the engagement letter for that package. The letter covers services and volume limits, exclusions, the client's document deadline, for example business day 5, the close target, for example business day 10, fees, the ACH authorization language, and termination with notice. The client signs and the firm countersigns. If the bank account holder is a different person from the signing contact, the letter is generated as a draft and the owner adds that person as a signer, because an automation fills in only the contact it runs for and fixed signers. If the client declines the letter, the reason goes to the owner. If it is still unsigned after the reminders, the owner calls.
8. **Onboarding fee and payment method.** When the letter is fully signed, the onboarding fee is invoiced, and the onboarding checklist is assigned. Asking the client to authorize a bank account for recurring payment is a staff action today. If the client prefers a card, the client authorizes the card instead. If the onboarding payment is returned, staff ask for another payment method. If the wrong package was recorded, archive the recurring billing and apply the correct one before the 1st.
9. **Onboarding checklist.** The client works through the checklist: entity and accounting basis, inviting the firm as accountant in QuickBooks Online or Xero, read-only bank access, the account list, payroll, the prior trial balance, and report recipients. A checklist assigned by automation waits until the client opens it, so staff check on day 3. If onboarding stalls for about 5 business days, the bookkeeper emails personally.
10. **Kickoff check.** At the kickoff, the firm verifies access, opening balances against the prior trial balance, the chart of accounts, payroll treatment, and the close calendar. If the opening balances do not tie out, quote catch-up work before the first close.
11. **Monthly billing.** The monthly fee is billed in advance on the 1st by a recurring invoice with automatic payment. The automatic payment first shows as processing, and ACH debits typically take two to three business days to count as paid. Each generated invoice creates that month's close project.
12. **Monthly documents.** The close project emails the client a request that names the month and each account, with the upload link, and the bookkeeper creates that month's file request named for the period. A file request cannot be reissued automatically as a new monthly request, so the month-named email and the staff-created request cover it. If nothing arrives by about day 5, send a reminder, call on day 7, and move the close date as the letter allows.
13. **Close.** When the monthly invoice is paid, the close project moves to in progress. The bookkeeper categorizes and reconciles, posts one question list where the client can see it, and the client answers in the thread. If the client stays silent, the open items are left uncategorized and listed in the report.
14. **Review and delivery.** The owner reviews the close, the reports are placed in the client's monthly reports folder, and the project is marked complete. Completing the project emails the client that the reports are ready, with a short summary.
15. **Missed payment.** If a monthly invoice is still unpaid after its due date, the overdue step alerts the owner, emails the client, and puts the close project on hold. There is no immediate failed-payment event and no automatic retry, so the owner contacts the client. After the grace period in the firm's policy, for example 10 days, work pauses.
16. **Volume review.** After each close, the bookkeeper records the month's transaction count in a custom field. SuiteDash does not read the client's accounting volume, so the count is entered by staff or pushed in from another system. After two consecutive months over the package limit, the client is tagged and sent a proposal for the next package. If it is approved, archive the old recurring billing and apply the new one.
17. **Offboarding.** On notice from either side, or on termination for nonpayment, set the recurring billing to end on a specific date, send the notice of disengagement, and assign the offboarding checklist. The client removes the firm from the accounting software, the bank, and payroll, confirms who holds primary administrator access, and revokes any Form 8821 or Form 2848. If the client never completes this, the firm removes its own access where it can and records it. After the final close, deliver the final package, move the client out of the monthly Circle, and mark the record inactive after the notice period.

## Workflow 2: Catch-up and clean-up project

The ideal catch-up project starts with a paid diagnostic, credited to the project, with documents uploaded before the call. A written findings report leads to a fixed-scope proposal with a low and high range, a deposit before work, month-by-month reconciliation with batched questions, written change orders for new scope, and a balance billed on delivery before the final files are released. It ends with an offer of monthly bookkeeping.

The customer is a US small business whose books are 3 or more months behind or wrong, often discovered at tax time or by a lender or CPA. The entry is a public booking form for a paid diagnostic appointment, linked from a page for businesses that are behind on their books, and from the monthly inquiry form when the books are more than 3 months behind.

1. **Paid diagnostic booking.** The prospect books a diagnostic appointment, for example 45 minutes, and pays by card at booking. The booking creates the Prospect, adds the catch-up Circle, and creates a deal.
2. **Documents before the call.** The booking confirmation asks for the last tax return, the last reconciled statement, and the trial balance or general ledger. Because the prospect cannot log in yet, this email carries the file request's public upload link. Whether the job is catch-up or clean-up depends on the prior reconciliations and on whether the books tie to the tax return.
3. **Diagnostic.** The owner reviews the books with the client, and the bookkeeper checks the data. The completed event fires after the end time, so it only starts the internal follow-up.
4. **Findings report.** Within a couple of days, the client receives a written findings report covering reconciliation status, uncategorized items, tie-out gaps, and months behind, followed by a short walkthrough. If the client does not proceed, close the inquiry.
5. **Scope proposal.** The owner sends a fixed-scope proposal with the deliverables, the client's responsibilities, the deposit terms, a low and high estimate where useful, and an expiry date. Unfiled tax returns are separate scope.
6. **Deposit.** Approving the proposal converts the proposal to an invoice for the full value, and there is no deposit option on that conversion. Instead, the approval applies a one-time invoice for the deposit, for example 50 percent less the diagnostic credit, and the project opens as awaiting deposit. When the deposit is paid, the project moves to in progress. If it is not paid, the project stays on hold.
7. **Records and access.** The project assigns the client a checklist and sends a file request for the missing statements and access. This works here because the client has been invited.
8. **Work month by month.** The bookkeeper reconciles from the oldest month forward and batches questions. Waiting on client records is the main cause of overruns, so the checklist stays visible to the client.
9. **Change orders.** New scope, such as an extra account that turns up, is written as a change order. When the client approves it, the amount is added to the balance due. The change order is approved before the extra work is done.
10. **Delivery and balance.** When the project is marked complete, the final balance invoice goes out, including approved change orders. When it is paid, the final trial balance and reports are released from the deliverables folder.
11. **Offer monthly bookkeeping.** At handover, offer monthly bookkeeping with the monthly proposal. Any remaining balance is spread into monthly payments only for clients who stay. If the client does not continue, complete the closeout checklist.

## Workflow 3: Self-service low-volume monthly subscription

The ideal self-serve plan publishes the price and eligibility rules, checks eligibility and routes non-fits to a consultation, takes a card or ACH subscription at checkout, has the service terms signed during onboarding, guides a short onboarding, and runs a light monthly cycle. Failed payment restricts access, growing volume leads to an upgrade, and cancellation includes offboarding.

The customer is a solo owner or very small service business, with 1 to 4 accounts, low monthly volume, no payroll, and current books. Evidence for self-checkout is thinner than for the retainer. The example plans and prices are examples, not a pricing recommendation.

1. **Plan page.** A public pricing page links to a checkout form that lists the plans, what each includes, and the eligibility rules, such as one entity, no payroll, and account and volume limits.
2. **Eligibility check.** The checkout form asks short eligibility questions. Conditional logic can show a routing notice that points a non-fit to a consultation or the full-service inquiry, but no setting was found that blocks checkout on a disqualifying answer. Staff review catches misfits.
3. **Checkout.** The visitor chooses a plan and pays. Checkout creates the Client and the subscription. Portal access waits for payment, and an ACH payment gives access only after it clears. When the subscription is created or paid, the client is welcomed and tagged.
4. **Terms.** The onboarding checklist includes the service terms, with the payment authorization, as a read and e-sign step, which creates a signed document.
5. **Onboarding.** The client enters the business profile, uploads the last three statements, and invites the firm in QuickBooks Online or Xero. When onboarding is complete, the client joins the subscription Circle and the folders are created.
6. **Monthly cycle.** Each month, a recurring project generator on the subscription Circle creates one close project per client. Members must hold the Client role. The same month-named upload email and staff-created file request used in Workflow 1 apply here. The bookkeeper closes by the plan's fixed day, for example business day 15, and the client receives a reports email.
7. **Failed payment.** If a renewal goes unpaid, the subscription moves the client to a payment-issue Circle and emails them, and portal access is restricted. Re-subscribing restores access.
8. **Upgrade.** When volume passes the plan limit, the client is offered an upgrade, which they can make from the manage subscriptions button. The volume count is entered by staff.
9. **Cancel.** When the client cancels, the subscription removes the service Circles and assigns the offboarding checklist, which reminds the client to remove the firm's access.

## Gates and constraints

- Price the monthly retainer only after reviewing the books or statements.
- Send the portal invitation before the proposal, the engagement letter, and invoices, because a prospect who has not been invited does not receive those system emails.
- Convert the prospect to a Client when the proposal is approved, before invoices and projects depend on the Client role.
- Collect the onboarding fee and a payment authorization before work starts.
- Release each month's close when the monthly invoice is paid, if the firm bills in advance. A firm that bills after the work sets a later due date and drops that payment hold.
- Do not collect bank or accounting software passwords in forms. Ask the client to invite the firm or share access securely.
- Keep tax returns and payroll processing out of the bookkeeping scope unless the firm offers them separately.
- A change order is approved in writing before the extra catch-up work is done, and final catch-up files are released after the balance is paid.

## Configuration notes

- The monthly retainer design uses features on the Pinnacle plan, including checklists, trigger and action automations, and dynamic invoice items. Proposals and deals need the Thrive plan or higher.
- QuickBooks Online or Xero remains the accounting system of record. SuiteDash holds the client relationship, documents, forms, billing, and tasks.
- Monthly statement requests are handled with a month-named email and a file request created by staff each month.
- Requesting a payment method is a staff action.
- There is no no-show event, so a missed discovery call or diagnostic is handled by staff.
- Sample prices, fees, and business day targets in the research are examples, not a pricing recommendation.
- State licensing for bookkeeping, and whether the FTC Safeguards Rule applies to a given firm, were not researched. Treat both as open compliance checks for the firm.

## What stays with a person

- Deciding fit, reviewing the books, and pricing the work.
- Requesting the payment authorization.
- Creating each month's named file request.
- The bookkeeping, reconciliation, and review itself.
- Answering client questions about their books.
- Deciding when to pause work, reprice, or end an engagement.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
- Related: [niche chain 01, Accounting / CPA](niche-01-accounting-cpa.md), [niche chain 21, Tax Preparation](niche-21-tax-preparation.md)
