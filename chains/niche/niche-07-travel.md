# Niche chain 07: Travel

- Purpose: A worked example of how to set up SuiteDash for a small leisure travel advisory.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the advisory actually works.

> **Based on:** [appointment-led](../generic/generic-02-appointment-led.md) + [date-anchored-event](../generic/generic-06-date-anchored-event.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

This fits a small US leisure travel advisory, usually affiliated with a host agency, that sells custom trips with a planning fee, destination wedding and other group blocks, and annual travel memberships. Large agencies with their own accreditation, tour operators, and corporate travel management are outside this example.

Three workflows cover the work. A custom trip is the one-trip project. A destination wedding group differs in the customer, a couple plus many guests, in payment, because each guest authorizes the resort to charge their own card, and in delivery, which is a roster, a release of unpaid rooms, and a rooming list. An annual travel membership differs in payment, a yearly subscription, and in delivery, an allowance of trip credits and a renewal.

## How this kind of business usually runs

- The design fee is stated before the free call, and design work starts after the planning agreement is signed and the fee is paid.
- The advisory does not hold trip money. Suppliers charge the client's card on a signed authorization for that booking, and the client receives a written statement.
- The trip questionnaire does not collect passport numbers or card numbers. Passport numbers go straight to the supplier. If a client sends a passport photo by message, delete it and reply with that policy.
- Passports are checked for validity, often 6 months after the return date, and for blank pages, along with entry requirements.
- Travel insurance is offered, and a decline is signed. No answer is not a declination.
- Seller of travel rules vary by state. Where a written statement is required after payment, it carries the registration details and the cancellation terms.
- Group guests pay the resort, not the advisory. The couple can see progress without seeing card data.
- A membership states the price, the allowance, the automatic renewal, and how to cancel online, before any charge.

## Workflow 1: Custom trip with a planning fee

The ideal custom trip is a free call with the design fee stated up front, a written agreement that says the firm holds no trip money, the fee paid before design work, a questionnaire that never collects passport numbers or cards, a passport validity check, options and a client choice, a secure card capture with a signed authorization for each booking, supplier charges with confirmations in the client's name, a written statement at payment, insurance offered with a signed waiver on decline, reminders driven by supplier deadlines, documents two weeks out, support during the trip, a welcome-home review, and commission reconciliation.

1. **Trip inquiry.** The plan-a-trip form creates a prospect who has not been invited to the portal, adds the inquiry Circle, emails the booking link, and alerts the coordinator. If the email already exists, merge into the existing contact and keep the history.
2. **Free discovery call.** The call is booked within about 7 days. The confirmation explains the fee and that suppliers charge the client's card on signed authorizations. If the client does not show, call once and send a rebook link by hand. If the client wants a free quote only, explain the fee or refer them to a supplier, and leave them in the inquiry Circle.
3. **Planning agreement signed.** When the call confirms a fit, generate the planning agreement the same day and send it. When the document is completed, apply the planning fee invoice. If it is not signed in 3 days, send one reminder by hand.
4. **Planning fee paid.** When the fee invoice is paid, convert the prospect to a Client, move the Circles, create the trip project, and assign the kickoff flow. If it is not paid in 5 days, send one overdue reminder, then close the inquiry.
5. **Trip design questionnaire.** The client completes the kickoff flow within about 5 days. The coordinator copies the travel dates and passport expiry dates into date fields. If the flow is not started in 3 days, email by hand. Do not keep passport photos sent by message.
6. **Passport and entry check.** Within about 2 days of the questionnaire, check that every passport is valid long enough after the return date, with blank pages, and note entry requirements. Record that the check passed. If a passport expires too soon, email renewal guidance and hold the booking until it is renewed or the dates move. Automation conditions cannot compare two date fields, so this check is done by hand.
7. **Itinerary design and holds.** In the first week or two, build the options in the itinerary tool and the supplier systems, place courtesy holds, and upload the draft. If holds expire, requote and update the draft. Itinerary tools and supplier booking systems stay outside SuiteDash.
8. **Client chooses an option.** Within about 3 days of the draft, the client answers the approval task. The coordinator reads the answer and moves to authorization by hand, because approvals do not fire an automation today. One revision round can be included in the fee.
9. **Card authorization.** The same day the option is chosen, send a secure card request link, valid for a few days, and the card authorization document for this booking. The saved card and the signed document each alert the advisor. If the link expired, send a new request. If the card is declined, the client tries another card. Staff send the card request, and the authorization lives in a separate document.
10. **Booking and supplier deposit.** Within one business day after the card is saved and the authorization is signed, book with the supplier and use the saved card on the supplier's payment page so the supplier charges the client. Record the final payment date and the confirmation numbers, and move the client from planning to booked. If the supplier rejects the card, send a new card request and have the authorization signed again. The firm holds no trip funds. The Circle change is made by hand.
11. **Written booking statement.** Within 3 business days of the supplier deposit, generate the booking statement, send it, and record the date it was sent. If the email bounces, resend it and post it in the portal folder.
12. **Insurance offer and decision.** Within 7 days of booking, and before final payment, send the insurer's quote and the acceptance or waiver document, and record the result. If there is no answer by 30 days before final payment, call. A non-response is not a declination.
13. **Final payment.** 21 days before the final payment date, email the client and alert the coordinator, who confirms the supplier charges the balance on the authorized card. If the card fails at the supplier, send a new card request and authorization the same day. If the client cancels, supplier penalties apply as stated on the statement, so record the cancellation and close.
14. **Documents and pre-departure.** 14 days before departure, apply the travel documents folder, assign the checklist, and alert the coordinator, who uploads the final itinerary and vouchers. If a passport problem is found, stop and fix it before departure.
15. **Support during the trip.** During travel, answer portal messages and calls. Supplier changes are made in the supplier systems. If a connection is missed, rebook with the supplier and log the change.
16. **Welcome home and review.** 2 days after the return, move the client to past travelers, add the follow-up schedule, delete the saved card, and keep the statement and the authorizations.
17. **Commission reconciliation.** 30 to 90 days after the return, check the commission received in the host agency system against the booking, and close the project. Commission tracking stays in the host agency system.

## Workflow 2: Destination wedding group

The ideal group trip is an organizer agreement that keeps the couple out of the guests' payments, a contracted block, a guest page with prices, dates, and penalties, each guest authorizing the resort to charge their own card, a statement for each payment, a roster the couple can see without card data, reminders keyed to the resort's dates, release of unpaid rooms on time, and a clean rooming list.

1. **Couple inquiry and consultation.** The inquiry form, with the group option ticked, leads to the same discovery call within about 7 days. Compare two or three resorts' group terms. If the guest count is unknown, start with a small courtesy block.
2. **Organizer agreement and fee.** Within about 3 days of choosing the resort, create the company record, generate the organizer agreement, add the second partner as a signer, and send it. If the second partner was not added, bind that signer by hand before sending. When the document is completed, apply the coordination fee invoice.
3. **Resort block contract.** Within about 14 days after the fee is paid, sign the group contract with the resort, set the company dates from it, and build the guest page. Supplier contracts stay outside SuiteDash.
4. **Guest registration.** A guest submits the registration form any time before the release date. The form creates a prospect who has not been invited to the portal, adds the registered Circle, and alerts the coordinator, who links the guest to the company record. If the block is full, keep a waitlist by hand or ask the resort for more rooms. Forms do not cap seats.
5. **Guest card and terms.** Within one business day of registering, send the secure card request and the terms. The guest is marked deposit authorized once the card is saved and the document is signed. If the link expired, resend it. If a guest wants to pay by bank transfer, refer them to the resort's own payment options, never to the advisory.
6. **Resort charges the deposit.** Within 2 business days, enter each authorized guest's card on the resort's group payment page and record the confirmation. If the card is declined, send a new card request.
7. **Guest written statement.** Within 3 business days of the deposit, generate and send the written statement for that guest's payment.
8. **Weekly organizer update.** Each Monday, export the group filter and email the couple a summary of rooms registered and paid. The couple has no portal view of guest status today.
9. **Final payment chase and release.** 30, 14, and 3 days before the resort's final payment date, email each unpaid guest. Confirm the resort charges each balance, and move guests to paid in full, or release unpaid rooms by the release date. If a guest cannot pay, the room is released under the terms, and the deposit follows the resort's rules. If the resort moves the date, update the final payment date for the group, and the reminders follow the new date. Date reminders work per guest once the group date is copied to each guest.
10. **Names and rooming list.** By the rooming list due date, export the paid-in-full guests with names, room types, roommates, and arrival dates, and send that list to the resort. If a name changes after the cutoff, ask the resort, because fees may apply. A spreadsheet export works, but there is no room-sharing record or hotel-ready rooming list in the product.
11. **Before arrival and wedding week.** 14 days before arrival, send one Circle email to paid-in-full guests and post the documents.
12. **After the wedding.** Within a week of the return, thank the couple, ask for a review, reconcile group commissions in the host agency system, and delete the saved cards.

## Workflow 3: Annual travel membership

The ideal membership is an application with a member cap and a waitlist, a call, terms that state the price, the allowance, the automatic renewal, and online cancellation before any charge, a yearly charge, a visible allowance that refills and expires as promised, regular check-ins, a renewal notice 15 to 45 days before the charge, and easy online cancellation.

1. **Membership application.** The application creates a prospect in the applicants Circle and alerts the advisor. When the membership is full, for example at 30 active members, add the applicant to the waitlist and email by hand.
2. **Membership call.** Within about 7 days, confirm fit and explain the allowance and the renewal terms. If the applicant is not a fit, offer a custom trip instead.
3. **Membership agreement signed.** The same day fit is confirmed, send the membership agreement. When it is completed, email the paid portal access link.
4. **Membership paid.** When the first subscription charge is paid, set the trip credits, for example 3, move the Circles, and add the membership schedule. If the card is declined, follow the retry steps, then call.
5. **Member trip request.** A trip request uses one credit, if the balance is at least 1, and starts the custom trip project, which then follows the custom trip workflow. If no credits are left, quote the custom trip design fee. A low balance alerts only the account owner.
6. **Quarterly check-ins.** While the member is active, the schedule emails at about 90, 180, and 270 days. Replies can start trip requests.
7. **Renewal notice.** About 30 days before renewal, while the member is active, the schedule email carries the renewal terms and the cancel link. If a member was joined mid-year by hand, check that the schedule start matches the subscription start. The product has no built-in renewal notice, so the schedule is the notice.
8. **Renewal.** When the renewal is paid on the anniversary, the same payment automations reset the credits and add the schedule again, after removing it first. Unused credits are lost at renewal under the agreement, and there is no expiry notice.
9. **Cancellation.** The member can cancel online. Access ends at the end of the term, and the status moves the member to former members.
10. **Waitlist promotion.** When a seat opens, email the oldest waitlisted applicant within a week and run the membership steps. There is no waitlist feature, so this is done by hand.

## Gates and constraints

- Do not start design work before the planning agreement is signed and the planning fee is paid.
- Convert the prospect to a Client when the planning fee is paid, before the trip project is created.
- Do not collect passport numbers or card numbers on forms. Card capture uses the secure card request, and passport numbers go to the supplier.
- The advisory does not hold trip money or group guest payments. Suppliers and resorts charge the traveler's card.
- A missing insurance answer is not a declination.
- Delete saved cards after travel, and keep the statements and authorizations.

## Configuration notes

- Date automations that send reminders before a supplier deadline, departure, or return should be run once live before the advisory relies on them.
- The completed slot of the discovery call can be left empty, so a no-show is handled by hand.
- Membership credits that expire and refill on a rule are not a built-in balance behavior, so the agreement states the rule and staff apply it at renewal.
- Sample fees, credits, and prices in the research are examples, not a pricing recommendation.

## What stays with a person

- The discovery call, the itinerary design, and advice on the trip.
- Checking passports and entry requirements.
- Booking with suppliers and resorts, and handling changes during travel.
- Deciding membership fit, and promoting people from the waitlist.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
