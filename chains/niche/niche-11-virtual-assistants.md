# Niche chain 11: Virtual Assistants

- Purpose: A worked example of how to set up SuiteDash for a virtual assistant agency.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the agency actually works.

> **Based on:** [appointment-led](../generic/generic-02-appointment-led.md) + [subscription-service](../generic/generic-07-subscription-service.md) + [support-to-success](../generic/generic-05-support-to-success.md)

## When this chain fits

This fits a small US virtual assistant agency, with an owner and 1 to 9 assistants, that sells monthly hour plans and prepaid hour blocks to business owners and executives. A named assistant works requests that clients send through the portal.

Three workflows cover the work. The monthly assistant retainer takes a client from the inquiry and discovery call through the signed plan, onboarding, monthly hours, reviews, and the end of the plan. Task requests handle the work inside that retainer, including extra hours that the client approves. A prepaid hour block is a one-off project purchase that can lead to a monthly plan.

## How this kind of business usually runs

- Agencies sell monthly hour plans. Market examples run from a few hundred dollars for about 10 hours to a few thousand dollars for about 60 hours. In this example the plans are 10, 20, or 40 hours, at sample prices of 450, 850, or 1,600 USD a month.
- Rollover of unused hours varies. Some agencies carry everything forward, some expire everything, and a capped rollover of 25 to 50 percent is common. This example carries up to a quarter of unused hours into the next month, and then those hours expire.
- Most arrangements need 30 days' notice to end. Some advertise no lock-in.
- Access is the riskiest part of onboarding. Shared credentials belong in a password manager vault that the client controls, with least privilege and two-factor sign-in. When the work ends, access is revoked and sensitive passwords are reset.
- The agreement says the assistants do not give legal, tax, or financial advice and do not sign anything on the client's behalf. That is a practice point, and the owner's attorney should review the agreement.

## Workflow 1: Monthly assistant retainer

The client arrives through a website inquiry form, picks a plan, and signs. Payment is a monthly card subscription. A plan form replaces a proposal, so the right invoice follows the signed agreement. Onboarding starts once the agreement is signed and billed, until a subscription's first payment can start it.

1. **Inquiry.** The client submits the inquiry form with the needs, the hours wanted, and the tools they use. A deal opens on the assistant retainers pipeline, and a thank-you email sends the link to book a free call. If the call is not booked, a follow-up schedule sends the booking link again, and the deal can move to lost if the person never books.
2. **Discovery call.** The client books a free 30-minute video call about the tasks they want off their plate. The booking page can block bookings inside 4 hours or beyond 21 days, and it can remind the client 24 hours and 1 hour before. Booking moves the deal to call booked and tells the agency owner. The call itself is a sales conversation.
3. **Call result.** After the call, a fit sends the plan form and moves the deal to plan offered. If the person is not a fit, a polite email says so and the deal moves to lost. If the person did not show, an email offers a new time. If the plan is not picked, a reminder sends the plan form, and the deal can move to lost. Whether to take the client on stays with a person.
4. **Pick and sign.** The plan form lets the client choose Starter 10, Growth 20, or Pro 40. The choice sends the services agreement for that plan and moves the deal to won. The client signs, then the agency signs, and reminders are on. When the agreement is signed, the first invoice for that plan goes out, due on receipt, payable by card.
5. **Onboarding.** Once the agreement is signed and the first month is billed, send the welcome, assign the onboarding flow, add the access checklist, create the support project, and start onboarding reminders. The portal page for the assistant holds the request form, the plan change form, and the end-my-plan form. It tells the client that hours renew on each billing date, that up to a quarter of unused hours carry into the next month, that requests go through the portal, that logins are shared only through a password manager vault, and that either side may end the plan with 30 days' written notice.
6. **Test the logins.** When access is ready, a person signs in and checks that each shared login works. The assigned assistant is told when access is ready. If an access checklist item sits unfinished for 3 days, treat it as stuck and follow up.
7. **Kickoff call.** The client books a 45-minute kickoff call to walk through tasks and tools and agree how the work will run. When kickoff is done, the client moves to active, and the review schedule starts.
8. **Monthly hours.** When a month is paid, set the plan's hours: 10, 20, or 40. Time logged on the client's project spends the hours. A low-balance email can go out at 20 percent. Showing an hours balance to the client, and carrying unused hours forward up to a limit, is not something the builder installs yet, so until then staff track the hours and state the rollover rule in the agreement and on the portal page.
9. **Plan payment failed.** When a month is unpaid, the client gets a link to update the card, and the agency owner is told. Sending that card-update link from an automation is not available yet, so staff send the link if the automation cannot.
10. **Quarterly review and summaries.** Each month, send a summary of hours used and requests done. Every 3 months, invite the client to book a quarterly review, and ask for a short review or testimonial.
11. **End the plan.** The client uses the cancel form in the portal. The notice is recorded, the agency owner is told, and the client is told the plan ends 30 days from the notice and that nothing changes until then. The plan stops 30 days later. Offboarding then hands back every file and removes the agency's access on the day the plan ends.

## Workflow 2: Task requests inside the retainer

Retainer clients send requests inside the monthly hours. Extra hours, at a sample rate of 48 USD an hour, are billed only after the client approves them. Keeping every request in the portal keeps the work in one place instead of email.

1. **Send a request.** The client submits the request form in the portal. A task opens for the assigned assistant, and the client gets a receipt.
2. **Urgent.** If the request is marked urgent, the assigned assistant is alerted at once. Urgent requests are handled the same day when possible. Other requests are answered within one business day.
3. **Do the work.** The assistant completes the task. The service itself stays with a person.
4. **More hours needed.** If the request goes over the plan, the assistant estimates the extra hours and sends an approval document. The client signs to approve. When it is signed, the extra hours are invoiced, due in 7 days, with the quantity read from the extra-hours field, and the assigned assistant is told to start.

## Workflow 3: Prepaid hour block

Owners with a one-off project can buy a prepaid block, in this example 10 hours for 520 USD, used within 90 days. It is a low-risk first purchase that can lead to a monthly plan.

1. **Buy.** The client submits the buy form. The form should take the payment itself. Until it can, it emails an invoice at once for the 10-hour block, due on receipt, payable by card.
2. **Hours on payment.** When the invoice is paid, add 10 block hours, give the client portal access, and start the 90-day window. The client is told the hours are good for 90 days and where to send the first request. Halfway through, at 45 days, a reminder invites the next request. 10 days before the block ends, a reminder says to use the last hours or buy another block, and notes that a monthly plan may cost less if the client needs help every month. At the end of the window, unused block hours are set to zero. A low-balance email can go out at 2 hours, once a block hours balance can be shown to the client.
3. **Do the work.** Requests spend the block. The service itself stays with a person.

## Gates and constraints

- A plan form can replace a proposal, but the services agreement is a document, signed by the client and then the agency.
- Convert the prospect to a Client before portal access, the support project, and client schedules depend on the Client Role.
- Do not bill extra hours until the client signs the extra-hours approval.
- Do not share passwords by email. Access goes through a password manager vault the client controls.
- End access and hand back files on the day the plan ends, after the 30 days' notice.

## Configuration notes

- Onboarding is meant to start on the first paid month. Until a subscription's first payment can start that automation, start onboarding once the agreement is signed and billed.
- The inquiry deal amount may need to be set by the owner. The sample default is the middle plan.
- Links in reminder emails to the booking page, the plan form, and the portal should be filled in after those pages exist.
- Plan changes made from the portal start on the next billing date.
- Sample prices are examples, not a pricing recommendation.

## What stays with a person

- The discovery call, and the decision whether to take the client on.
- Checking that shared logins work.
- The kickoff call.
- The assistant's work on each request, and estimating extra hours.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
