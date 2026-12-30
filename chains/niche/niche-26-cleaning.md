# Niche chain 26: Cleaning

- Purpose: A worked example of how to set up SuiteDash for a cleaning business.
- Last updated: Wednesday, December 30, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [appointment-led](../generic/generic-02-appointment-led.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

This fits a cleaning business that cleans homes, offices, and work sites, and takes on field jobs that keep a property in good shape, on a one-time or recurring schedule. Customers want to know who is coming, when they will arrive, and what will be done, so every visit is confirmed and a record of the work is kept.

The overall journey is a service request, a quote based on the size, condition, and services described, often after a walkthrough for recurring or commercial work, an accepted quote or signed service agreement, access details collected before the first visit, confirmed visits with arrival reminders, a record of what was completed, billing, and follow-up on anything missed.

Three workflows cover that journey. Recurring residential cleaning is the steady repeat work, and it creates the inquiry form, quote, service agreement, access notes, visit records, and billing pattern that the other two reuse, so it is the recommended first build. Commercial cleaning accounts differ in the customer, a business set up as a Company, in the scope, a written scope of work with tasks and frequencies, and in billing, often a monthly fee on agreed terms. One-time cleans, such as move-in and move-out cleaning, differ in the entry, a single job with a fixed date, and in the finish, a completion record and an offer of recurring service.

## How this kind of business usually runs

- A customer requests service, and the business checks its schedule for the area and replies with a quote. The quote is based on the size, condition, and services described. If the work on the day is different, any change is agreed before continuing.
- Before quoting, the business usually needs the service type, such as regular maintenance, deep cleaning, or move-in and move-out, the frequency, and special requirements such as pets, allergies, specific products, or access times.
- Recurring accounts are often walked before they are bid. The walkthrough notes square footage, floor types, existing buildup, restroom counts, and whether the business restocks consumables such as soap, liners, and paper towels or uses the client's supply closet.
- A commercial walkthrough works best when the client brings an area list, the service gaps they care about, the tasks already handled by employees or another contractor, the operating and access schedule, and who can authorize entry and schedule changes. Periodic projects are discussed on their own timing rather than added silently to a recurring visit.
- A cleaning bid or proposal describes the services, the frequency, and the price. A service agreement signed after the bid adds terms for invoicing, supplies, insurance, cancellation notice, and renewal.
- A commercial scope of work usually defines the areas to be cleaned, the tasks in each area, how often each task happens, the quality standard, and who is responsible for supplies, access, insurance, and reporting. Specialty work such as carpet extraction, floor stripping and refinishing, high dusting, window washing, and post-construction cleaning is listed and priced separately.
- Agreements often cover site access, a lockout fee if the crew arrives and cannot get in, proof of service such as completed checklists and photos, a window for the client to report missed items, and a cancellation notice period.
- Follow-up on an open quote often happens a few days after it is sent, and again after about a week. If the price is above the client's budget, a common option is to adjust the frequency or move deep-cleaning tasks to a periodic add-on rather than cut the rate.
- Recurring agreements are often reviewed before renewal, for example about 30 days before the term ends.
- Payment is due after each visit, or on the schedule agreed for recurring service.

## Workflow 1: Recurring residential cleaning

The ideal recurring residential engagement collects enough detail to quote, confirms the scope and frequency in writing, collects access details before the first visit, confirms each visit and sends an arrival reminder, records what was completed, bills on the agreed schedule, handles changes in writing, and follows up quickly if anything was missed.

1. **Service request.** An inquiry form collects the property details, the services wanted, the frequency, special requirements, and any preferred day or time. The confirmation says the business will check its schedule for the area and reply with a quote. The inquiry enters as a Prospect and is added to a service Circle such as "Recurring Cleaning".
2. **Quote.** Send an estimate that describes the size, condition, services, and frequency, and says what is not included. The estimate is valid for a set period, for example 30 days, and invites the customer to ask for a different frequency, a smaller scope, or an extra service.
3. **Follow-up.** If the quote has no reply after a few days, follow up. If there is still no reply after about a week, follow up again and offer a different frequency or a smaller starter scope if budget may be the reason.
4. **Booking.** When the customer accepts, convert the prospect to a Client, send the portal invitation, and confirm the first visit. Record the agreed schedule and what each visit includes.
5. **Service agreement.** Where the business uses one, send the service agreement for signature. It lists the included tasks, the excluded tasks that need a separate quote, the schedule, access, supplies and consumables, pricing and payment terms, how missed items are reported, and the term, cancellation notice, and renewal.
6. **Access before the first visit.** Ask the customer to share access notes, such as keys, codes, pets, and parking, and any special requests in the portal before the first visit. Do not put the crew on the schedule until the agreement is signed, where the business uses one, and access is confirmed.
7. **Before each visit.** Send an appointment confirmation and an arrival reminder, for example the day before with the arrival window, to customers who opted in to texts. SMS needs Twilio.
8. **After each visit.** Record what was completed, with a checklist or photos where the business uses them, so the customer can see it in the portal. Send a visit completion notice where the customer opted in.
9. **Billing.** Invoice after each visit, or on the agreed recurring schedule. List supplies, equipment rental, or extra time beyond the agreed scope as separate lines. Ask customers to quote the invoice number and the service address with payment.
10. **Recurring schedule.** Keep the next visit for each recurring customer on the schedule. If a recurring customer's next visit is not scheduled, alert the owner. SuiteDash does not read a field scheduling tool, so this check depends on the visits recorded in SuiteDash or on a staff review.
11. **Changes.** Let customers request a change, pause, or different frequency through the portal, and confirm the change in writing.
12. **Missed items.** If the customer reports anything missed, follow up quickly, inspect, and correct it.
13. **Renewal.** Before a recurring agreement renews, review the visit history and send the renewal and any rate change ahead of the renewal date, with an invitation to add periodic services.
14. **Follow-up.** After a completed job, ask for a review. Offer recurring service to one-time customers who were happy with the work.

## Workflow 2: Commercial cleaning account

The ideal commercial account starts with a request that describes the building, a walkthrough, a proposal with a written scope of work, follow-up, a signed agreement, access and insurance documents exchanged before the start, recurring service with inspection records, monthly billing, and a renewal review.

1. **Request.** The facility or property contact submits a request with the building location, the areas to be cleaned, the preferred service window, and the frequency. Business customers are set up as Companies, with the facility contact as the Primary Contact who acts for the company.
2. **Walkthrough.** Book a walkthrough. Ask the contact to prepare an area list with approximate cleanable size, the service gaps they care about, tasks handled by their own staff or another contractor, opening hours and preferred service windows, and who can authorize entry and schedule changes. During the walkthrough, note floors, restrooms, buildup, and consumables.
3. **Scope recorded.** At the end of the walkthrough, review the included areas, requested tasks, open questions, and separately priced items, and note who will supply missing information.
4. **Proposal and scope of work.** Send a proposal with the scope of work: the premises and excluded areas, service days and hours, the tasks by area, the frequency of each task, quality standards and inspections, supplies and equipment, exclusions and add-on services, and the pricing basis. Scope changes are agreed in writing.
5. **Follow-up.** Follow up a few days after sending, and again after about a week, offering a different frequency or moving periodic work to separately priced projects if budget is the concern.
6. **Agreement.** When the proposal is accepted, convert a new customer to a Client, send the portal invitation, and send the service agreement for signature. Provide a certificate of insurance if the client asks for one.
7. **Access and start.** Collect keys, alarm codes, or badge access before the first visit, and set the recurring schedule.
8. **Service records.** After visits, record completed checklists and any inspection notes in the portal. Log separately priced specialty work.
9. **Billing.** Invoice on the agreed schedule, often monthly for commercial accounts, on the agreed terms. List consumables and add-on services as separate lines where the agreement says so.
10. **Requests and deficiencies.** Let the client submit service requests or missed items through the portal, and respond within the time the agreement sets.
11. **Renewal.** About 30 days before the term ends, review the service history and send the renewal notice with any rate change and optional added services.

## Workflow 3: One-time clean, including move-in and move-out

The ideal one-time clean collects the property details and date, quotes a defined checklist, confirms access, records the completed work with photos where useful, bills after the visit, and offers recurring service afterward.

1. **Request.** The inquiry form asks for the property details, the type of clean, such as deep cleaning, move-in, or move-out, the date needed, and access details.
2. **Quote.** Send an estimate that lists the rooms and tasks included and anything excluded. If the condition is different on the day, agree any change before continuing.
3. **Booking.** When the customer accepts, convert the prospect to a Client if they are new, send the portal invitation, and confirm the date and arrival window.
4. **Before the visit.** Ask the customer to share access notes and to say whether the property will be empty. Send the arrival reminder to customers who opted in to texts.
5. **Completion record.** After the visit, record the completed checklist, and photos where the business uses them, in the portal. For move-out cleaning, a room-by-room record can help the customer if a question comes up later.
6. **Billing.** Invoice after the visit, with any agreed extras listed separately.
7. **Follow-up.** Follow up quickly if anything was missed, ask for a review, and offer recurring cleaning.

## Gates and constraints

- Quote from the size, condition, and services described, and agree any change found on the day before continuing.
- Convert the prospect to a Client before invoices are made available, because an invoice needs the Client role.
- Keep access notes in the portal rather than in open messages where possible.
- Confirm changes, pauses, and frequency changes in writing.
- List extras beyond the agreed scope as separate lines.
- Send text messages only to customers who opted in.

## Configuration notes

- SuiteDash holds the customer relationship, quotes, agreements, visit records, and billing. Crew scheduling and route planning may stay in a field service tool, and that tool is not read by SuiteDash.
- SMS needs Twilio.
- Only Prospects and Clients can be in Circles, so set the inquiry form so new customers enter as Prospects. The exact form setting for the intake role is not confirmed, so check it in the account.
- Sample terms, fees, and timings in the research are examples, not a recommendation. Contract terms and any lockout or cancellation fees are the business's own decision.

## What stays with a person

- Checking the schedule, walking the site, and pricing the quote.
- The cleaning work itself.
- Agreeing changes found on the day.
- Inspecting and correcting missed items.
- Deciding renewal rates.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
