# Niche chain 05: Insurance

- Purpose: A worked example of how to set up SuiteDash for an independent insurance agency.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the agency actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [date-anchored-event](../generic/generic-06-date-anchored-event.md) + [support-to-success](../generic/generic-05-support-to-success.md)

## When this chain fits

This fits an independent property and casualty agency or broker, usually 3 to 15 people. It is separate from financial advisors, who give investment advice. The agency places new commercial business, reviews household policies at renewal, and runs a certificate and policy change desk during the year. Carrier quoting, binding, policy administration, and ACORD forms usually stay in the agency management system. SuiteDash holds the client relationship around that work: the intake, the signed engagement and disclosures, document requests, proposals, written bind instructions, delivery, certificates, and the renewal clock.

The overall journey is a review request, a signed engagement and compensation disclosure, underwriting data and loss runs, marketing to carriers, a proposal, a written bind instruction that lists declined coverage, the carrier's binder, a policy check and delivery, certificates and changes all year, and a renewal clock that starts the cycle again 90 to 120 days before expiration.

Three workflows cover that journey. Commercial new business placement creates the account, the folders, the documents, the fee handling, and the renewal clock that the other two reuse, so it is the recommended first build. Household renewal review differs in the customer, in the entry from a renewal clock, in a decision that both named insureds sign, and in commission-only payment. The certificate and change desk differs in the entry, a service request, and in the decision, which is delivery or a written confirmation. It is the daily work that takes most staff time.

## How this kind of business usually runs

- New commercial clients often arrive 30 to 120 days before their current program renews. A staff member decides within about a day whether to pursue the account.
- A fee needs a signed memorandum before service where the state requires it, and the producer compensation disclosure is given at or before the application. New York is the anchor in this example. Other states differ: California uses its own forms, and Michigan bars retail agent broker fees.
- Premium is kept apart from agency fees. Direct bill premium goes to the carrier, premium finance goes to the finance company, and agency bill premium goes to the agency's premium trust account outside SuiteDash. SuiteDash invoices only disclosed fees.
- Underwriting needs applications, schedules, and about 5 years of loss runs, requested on a signed authorization. State rules set how quickly loss runs must be produced, for example 15 days in Florida and 10 business days for Tennessee commercial lines.
- Nothing is bound until the carrier's binder arrives. The client signs a written instruction to bind the exact option, with every declined coverage listed.
- Every policy has an expiration date. Commercial renewal review starts about 120 days out, and household renewal review starts about 90 days out.
- Certificates are a large share of service time. A standard certificate can be issued by service staff. Special wording, such as additional insured, waiver of subrogation, or primary and noncontributory, is checked by a licensed person against the endorsements. A certificate itself confers no rights; the endorsements do.
- A policy change is not in force until the carrier confirms it in writing, with an effective date.

## Workflow 1: Commercial new business placement

The ideal placement is a quick discovery, a signed engagement with any fee memorandum and the compensation disclosure before service, complete underwriting data and loss runs, a broker of record letter only when markets are blocked, a side-by-side proposal while the quotes are valid, a written instruction to bind the exact option with every declined coverage signed, premium paid to the carrier or finance company and kept apart from fees, binding only on the carrier's binder, a policy checked against the proposal before delivery, master certificates built, and the renewal clock started on the expiration.

1. **Review request.** A public intake form, or a referral entered by staff, captures the business, its current program, the current carrier, and the renewal date. The form creates a Prospect and an inquiry deal, sends a confirmation email, and tells the account manager to call within one business day. Record the expiration date in a date field.
2. **Discovery call.** Within one business day, the account manager learns the operations, the current program, the expiration dates, the claims, and why the business is shopping, then decides whether to pursue it and what fee applies. If the expiration is under 30 days away and there is no data, offer to help at the next renewal and set a reminder. If the incumbent recently remarketed the account, the markets may be blocked, and a broker of record letter may be needed.
3. **Engagement, fee memorandum, and disclosure.** Before any market work, send one signing packet with the engagement, the fee memorandum, and the compensation disclosure. The client signs, and the principal countersigns. When it is fully signed, convert the prospect to a Client, issue the fee invoice if a fee applies, create the folders and the placement project, and move the deal. If the client will not sign the fee memorandum, there is no fee, and the principal decides whether to work on commission only. If a fee is not allowed in the client's state, set the fee to zero and remove the invoice action.
4. **Fee paid, kept apart from premium.** The fee invoice is due on receipt and is paid by card or ACH into the operating account. No premium is collected in SuiteDash. If the client wants to pay premium to the agency, that agency bill premium is deposited to the premium trust account outside SuiteDash. Check the shipped insurance billing text before use, because the default wording can say the invoice covers the premium and can use non-US wording. Replace it with fee-only text.
5. **Underwriting documents.** The placement project sends a file request with a deadline, for example 7 days. The client uploads declarations, driver lists, vehicle lists, and payroll. The account manager completes the applications and supplementals in the agency management system. If the documents are late, resend the request and move the submission date.
6. **Loss runs.** The client signs a loss run authorization. The account manager sends it to each prior carrier and diaries the due date set by the state rule. If the incumbent agent is slow, request the loss runs directly from the carrier and cite the state deadline. Slow loss runs lose prospects.
7. **Broker of record, only when markets are blocked.** If a carrier reports that the risk was already submitted by another agent, and the client wants that carrier through this agency, the principal sends a broker of record letter within a day of the block. The client signs it, the principal sends it to the underwriter, and the client is prepared for the incumbent's call during the waiting window, often 10 days. If the incumbent rescinds within that window, the carrier keeps the incumbent, and the agency markets the remaining carriers.
8. **Marketing to carriers.** When the underwriting file is complete, the account manager submits it through carrier portals, the comparative rater, and wholesalers, from the agency management system. Quotes are saved to the carrier correspondence folder. If fewer than two quotes come back, explain the market and present what exists.
9. **Proposal with options.** While the quotes are valid, often up to 30 days, present the options side by side, with coverage summaries, deductibles, and carrier premiums shown as information, plus any add-on such as cyber. Set the proposal's valid-until date to the earliest quote expiry. If the proposal expires, requote, because expired quotes cannot be bound.
10. **Written bind instruction.** When the client approves the proposal, and the selected option matches a current quote, generate the request to bind with the declined coverages. The client and the principal sign it. The deal moves to bind requested, and the account manager is told to send the bind request to the carrier. If the client will not sign the declinations, keep proof that the form was sent and have the principal email a recap. If it is signed after the quote expired, requote before binding. Staff type the selected option, because it is not filled in automatically, and the document has no sign-by date, so follow up by hand.
11. **Premium payment arranged.** Before binding, the client pays the carrier's down payment for direct bill, or signs a premium finance agreement and pays its down payment. SuiteDash records only that this happened. Agency bill premium is deposited to the premium trust account outside SuiteDash.
12. **Bound on the carrier's binder.** When the carrier's binder arrives, usually within one business day, check that it matches the requested option and date, and upload it to the policies folder. Completing the bind-confirmed task moves the deal to bound, emails the client, writes a note, and adds the policy delivery checklist to the placement project. If the carrier binds with changes, explain the changes and get written agreement before the effective date.
13. **Policy check and delivery.** Within about 30 days of the effective date, compare each issued policy to the proposal and the binder. Request an endorsement for any difference, tell the client in writing, upload the policies, and send the delivery letter through the portal.
14. **Master certificates.** In the same week the policies are delivered, build the year's master certificate in the agency system, with dates, policy numbers, and limits, and with the holder left blank, so each later certificate request is a short job.
15. **Renewal clock.** Record the common expiration date and the policy summary. Completing the delivery task adds the client to the commercial renewal cycle, which opens the renewal about 120 days before expiration. If a client joins with less than 120 days left, steps already in the past do not run, so open that renewal by hand. If policies expire on different dates, only one date drives the schedule, so align the dates where carriers allow, or diary the others in the agency management system.

## Workflow 2: Household renewal review and remarket

The ideal household renewal starts 90 days out with a short review of life changes, checks the renewal offer against last year, remarkets large increases or changed risks, holds a short review call, presents the renewal beside alternatives with lost discounts shown and umbrella limits offered, has every named insured sign the decision and any declined coverage, rewrites without a gap when the household moves, delivers with a plain change letter, and starts next year's clock.

1. **Renewal opens at 90 days.** A schedule step 90 days before the home expiration date creates a renewal deal and emails the household the annual coverage review form. If a household is added within 90 days of renewal, the past steps never run, so send the form by hand.
2. **Coverage review answered.** The household reports changes, such as a new driver or a new roof. The form updates the status, moves the deal, and logs a note. If there is no answer by about day 75, send a reminder, then follow up by text and phone. Recap any coverage conversation in writing.
3. **Renewal offer reviewed.** About 60 days before renewal, enter the carrier's renewal premium beside last year's premium and record the increase. The agency reviews every renewal. An increase at or above about 15 percent, or a reported change, is remarketed. If the increase is under that level and nothing changed, renew as offered and still offer the review call.
4. **Remarket.** From about 45 to 30 days before renewal, quote the household with the agency's personal lines carriers through the comparative rater and save the best two alternatives. If nothing better is found, renew and explain why in the review.
5. **Review call.** About 45 days before renewal, the household books a review call. Walk through the increase, the reported changes, any credits, and any recommended umbrella. If the household does not show, the completed appointment can still fire, so resend the booking link by hand.
6. **Options presented.** About 21 days before renewal, send the current renewal, the alternative with the same coverage, and a higher-deductible version, with add-ons such as umbrella and water backup, and with the discounts the household would lose by moving.
7. **Decision signed by every named insured.** At least 7 days before renewal, every named insured signs the decision and any declined coverage. Add the second named insured as a signer before sending. If that signer was not added, the document goes to the first named insured only, so void it and generate it again. If there is no decision by day 7, the principal calls, and the renewal proceeds as offered by default.
8. **Rewrite or renew.** Before the effective date, a rewrite uses a rewrite task template: new applications signed, payment set with the new carrier, old policies cancelled the same day, and mortgagee and lienholders updated. A renewal confirms that the carrier offer stands. If the new carrier declines after inspection, renew with the current carrier before expiration so there is no gap.
9. **Delivery and change letter.** Within about 10 days, upload the declarations and ID cards and send a short letter on what changed and what was declined.
10. **Clock re-armed for next year.** First set the expiration date forward to the next year by hand, then move the deal to renewed or rewritten. That stage move removes the household from the renewal schedule and adds it again, so next year's steps start fresh. If the date changes without the remove and re-add, the steps that already went out do not send again. If the stage is moved before the date is rolled forward, the steps land in the past and are skipped, so fix the date, then remove and re-add. An alternative for yearly steps is a set of date automations on the expiration date minus 90, 75, 60, 45, 21, and 7 days. Those are checked daily and do not keep a sent flag, so rolling the date forward is enough. The schedule keeps the step list and the member view.

## Workflow 3: Certificate and policy change desk

The ideal desk uses one intake form with the holder, project, coverages, wording, and contract, accepts requests only from authorized requesters, lets service staff issue standard certificates, has a licensed person check special wording against the endorsements, delivers the same day before a cutoff, logs the holder, checks daily for anything still open, confirms changes in writing before they are treated as in force, discloses any rush fee in advance, and reissues every holder at renewal.

1. **Certificate requested in the portal.** The client submits a certificate request form with the holder, the project, the coverages, any special wording, and the contract. A standard request is handled the same day if it arrives before the cutoff, for example 2 pm. The form adds the certificate tasks to the service desk project, logs a note, tells the service representative, and confirms to the client. If the request arrives by email, staff enter it on the form for the client, because tickets do not carry these automations.
2. **Requester check.** Confirm the requester is authorized. A holder or a stranger asking for a certificate is pointed to the insured. If the requester is not authorized, email the insured to confirm before issuing.
3. **Triage and licensed review.** Standard certificates go straight to issue. If additional insured, waiver, or primary wording is requested, a licensed person checks the contract against the policy and its endorsements. If the endorsement is missing, open a policy change to add it first. If the contract asks for something no policy can do, such as a promise to give notice of cancellation, tell the client in writing what can be shown.
4. **Certificate issued.** Issue the certificate from the master certificate in the agency system, with the holder and the description of operations.
5. **Delivered and logged.** Email the certificate to the holder, upload it to the certificates folder, add the holder to the holder register, complete the delivery task, and send the client a confirmation. The holder list is kept as a text field today.
6. **Same-day check.** Each day at the cutoff, run the overdue tasks report and finish or escalate anything due that day. There is no task-overdue event, so this check is a daily report.
7. **Policy change requested.** The client submits a policy change form, for example to add a vehicle from a stated date. The form adds the change tasks and tells the client in writing that the change is not covered until the carrier confirms. If a change arrives by text, ask for the form, because a change sent informally can miss coverages.
8. **Change confirmed in writing.** Request the endorsement, get the carrier's confirmation before the change is relied on, and tell the client the effective date. Update ID cards and any certificates that list the changed items.
9. **Rush fee, only when agreed.** If a rush is requested and the signed fee memorandum allows a rush fee, raise that invoice. If the fee is not in the memorandum, do not invoice it, and treat the rush as service.
10. **Certificates reissued at renewal.** Within a week of renewal, build the new master certificate and reissue it to every holder on the register with the new dates, because holders require current certificates. If the carrier no longer issues renewal certificates, the agency does it from the master.

## Gates and constraints

- Convert the prospect to a Client when the engagement is signed, before the placement project, folders, and client schedules depend on the Client Role.
- Keep premium off SuiteDash invoices. Invoice only disclosed agency fees.
- Send the engagement, fee memorandum, and compensation disclosure before market work, where the state requires it.
- Do not treat coverage as bound until the carrier's binder arrives, and do not treat a policy change as in force until the carrier confirms it in writing.
- Every named insured signs the renewal decision and any declined coverage.
- A renewal schedule sends each step once per enrollment. After the expiration date rolls forward, set the new date first, then remove and re-add the client, or use the date-automation alternative.
- One expiration date drives one schedule, and there is no policy record, so policies on other dates are aligned or diaried outside the schedule.

## Configuration notes

- The agency management system remains the policy system of record. SuiteDash holds the client relationship, documents, forms, and tasks.
- Proposal packages can show premiums in the descriptions, with the proposal valid-until date set to the earliest quote expiry.
- Proof that a disclosure was delivered lives in the signed documents.
- Email certificate requests are re-entered on the portal form by staff.
- Sample fees and premiums in the research are examples, not a pricing recommendation.

## What stays with a person

- Deciding to pursue an account, marketing it to carriers, and advising on coverage.
- Licensed review of certificate wording and policy changes.
- Binding, which happens with the carrier.
- Checking an issued policy against the proposal and the binder.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
