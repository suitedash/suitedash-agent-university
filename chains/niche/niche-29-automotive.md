# Niche chain 29: Automotive

- Purpose: A worked example of how to set up SuiteDash for an automotive service or repair business.
- Last updated: Wednesday, December 30, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [appointment-led](../generic/generic-02-appointment-led.md) + [service-funnel](../generic/generic-01-service-funnel.md) + [staff-mediated-intake](../generic/generic-09-staff-mediated-intake.md)

## When this chain fits

This fits a shop that services, repairs, and details cars and light trucks for local drivers and fleet accounts, from routine maintenance to tracking down a warning light. Most customers are not mechanics, so findings are explained in plain terms, an estimate is sent before work starts, and the customer is asked for approval if something else is found.

The overall journey is a service request, a booked visit, inspection, an estimate, approval, the work, approval of any additional work, a ready notice, payment and pickup, a service history kept for the vehicle, and a reminder when the next service is due.

Three workflows cover that journey. Repair and service with an estimate is the core path, and it creates the service request form, booking, estimate approval, ready notice, invoice, and service history that the other two reuse, so it is the recommended first build. Detailing differs in the quote, which often depends on the vehicle's size and condition and on photos, and in preparation, such as access, water, and power for mobile work. Fleet accounts differ in the customer, a Company with a fleet contact, and in approval and billing, which follow the terms agreed with the fleet.

## How this kind of business usually runs

- A customer requests service, and the shop checks its schedule and books the visit.
- An estimate is sent before work starts, and any additional work needs the customer's approval.
- Several states regulate repair estimates or work orders, including California, Connecticut, Florida, Illinois, Minnesota, New York, and Washington. Each requires the customer's authorization before work begins, and most set limits on how far the final bill may exceed the estimate without new authorization. The rules differ by state and can change, so the shop follows the rules where it operates.
- Payment is due when the customer collects the vehicle, unless other terms are agreed.
- The shop keeps a service history for each vehicle and reminds customers when the next service is due.
- For detailing, a quote without seeing the car usually needs the year, make, and model, the service requested, whether the work is mobile or in the shop, and photos of the vehicle, including the worst area.
- Detailing bookings often collect the address, parking instructions, gate code, and best contact method, and confirm what is needed on arrival, such as keys ready, the car accessible, and personal items removed. Mobile work may need a plan for water and power.
- Deposits are sometimes used for larger detailing jobs, and cancellation terms are stated up front.

## Workflow 1: Repair and service with an estimate

The ideal repair visit books the customer, inspects the vehicle, sends a clear estimate, starts work only after approval, asks for approval before any additional work, tells the customer when the vehicle is ready, takes payment at pickup, keeps the service history, and reminds the customer when the next service is due.

1. **Service request.** An inquiry form collects the vehicle details, such as year, make, model, and mileage, and the problem or service needed. The confirmation says the shop will check its schedule and reply to book the visit, and asks the customer to say if the vehicle cannot be driven to the shop. The inquiry enters as a Prospect.
2. **Booking.** Book the visit and send an appointment reminder to customers who opted in to texts. SMS needs Twilio.
3. **Inspection.** The shop inspects the vehicle and records the findings and the odometer reading.
4. **Estimate.** After inspection, send an estimate for the parts and labor, explained in plain terms. The customer can approve it or ask questions in the portal. Offer to split the estimate if the customer wants to handle the most urgent repairs first. Alert staff if an estimate has waited for approval for more than a day.
5. **Approval.** Record the customer's authorization before work starts, in the form the shop's state requires.
6. **Additional work.** If the shop finds something else, contact the customer for approval before doing more work, and record that approval.
7. **Ready for pickup.** When the work is done, send a vehicle-ready notice to customers who opted in. Convert the customer to a Client before the invoice is made available, because an invoice needs the Client role, and estimate approval does not convert a Prospect. Then make the invoice available in the portal.
8. **Payment and pickup.** Payment is due at pickup unless other terms are agreed. Storage for vehicles collected well after completion can be billed as listed. Ask customers to quote the invoice number and license plate with payment.
9. **Service history.** Keep the vehicle's service history, approved estimates, and past invoices in the customer's portal.
10. **Next service.** Remind regular customers when their next service is due, and follow up if a regular customer is past their usual service interval and has not booked.

## Workflow 2: Detailing

The ideal detail collects the vehicle and service details, quotes from the description and photos, books the appointment with any deposit and cancellation terms, confirms preparation and access, records the condition before and after, takes payment, and invites the customer back.

1. **Request.** The inquiry form collects the year, make, and model, the service requested, such as a basic detail, full detail, paint correction, or coating, whether the work is mobile or in the shop, and photos of the vehicle.
2. **Quote.** Send an estimate based on the vehicle, the service, and the condition shown. If the condition on the day is different, agree any change before continuing.
3. **Booking.** When the customer accepts, book the appointment. For larger jobs, invoice any deposit the shop requires, and state the cancellation or reschedule terms.
4. **Preparation details.** For mobile work, collect the address, parking instructions, gate code, and best contact method, and confirm the plan for water and power. Ask the customer to have the keys ready, the car accessible, and personal items removed.
5. **Reminders.** Send appointment reminders to customers who opted in to texts.
6. **Condition record.** Before starting, record the vehicle's condition with photos, including any existing damage. After the work, record after photos.
7. **Completion and payment.** Tell the customer the vehicle is ready, convert a new customer to a Client before the invoice is made available, and take payment as agreed, less any deposit.
8. **Follow-up.** Ask for a review, keep the photos and invoice in the portal, and offer a future detail or maintenance service.

## Workflow 3: Fleet accounts

The ideal fleet account sets up the company and its contact, agrees approval and billing terms, handles each vehicle through the repair workflow, gets approval from the authorized fleet contact, and bills on the agreed terms.

1. **Account setup.** Fleet customers are set up as Companies, with the fleet contact as the Primary Contact who acts for the company. Record who may approve work and the billing terms.
2. **Service request.** The fleet contact requests service for a vehicle and gives the vehicle details and the problem or service needed.
3. **Booking.** Book the visit and confirm it with the fleet contact.
4. **Estimate and approval.** Send the estimate, and get approval from the authorized fleet contact before work starts. Get approval again before any additional work.
5. **Ready and invoice.** When the work is done, tell the fleet contact the vehicle is ready. Invoice on the terms agreed with the fleet, unless payment is due at pickup.
6. **Fleet history.** Keep each vehicle's service history, approved estimates, and invoices in the fleet's portal.
7. **Next service.** Remind the fleet contact when vehicles are due for service.

## Circles and triggers

- **Type Circles.** Add the customer to a Type Circle for the kind of work, such as "Service", "Repair", or "Detailing". Only Prospects and Clients can be in Circles, so set the inquiry form so new customers enter as Prospects. The exact form setting for the intake role is not confirmed, so check it in the account.
- **Step Circles.** Mark where the visit is with Step Circles such as "Service Step 1: Requested", "Service Step 2: Booked", "Service Step 3: Estimate Sent", and "Service Step 4: Ready for Pickup". At each transition, remove the previous Step Circle and add the next.
- **Triggers.** Form Submitted starts the service request. Appointment Booked can start the appointment reminder. Estimate approval does not convert a Prospect to a Client, so convert the customer to a Client before the invoice is made available.

## Gates and constraints

- Do not start repair work before the customer authorizes the estimate, and do not do additional work before the customer approves it.
- Follow the estimate and authorization rules of the state where the shop operates.
- Convert the customer to a Client before the invoice is made available.
- Explain findings in plain terms.
- Send text messages only to customers who opted in.

## Configuration notes

- Shop management and parts ordering may stay in the shop's own system. SuiteDash holds the customer relationship, bookings, estimates and approvals, invoices, and service history.
- SMS needs Twilio.
- A customer with several vehicles keeps one customer record. Each vehicle can be kept as its own Project, so that vehicle's service history, estimates, files, and notes stay together. SuiteDash has ways to do this, and those ways are being enhanced.
- Sample deposits and terms in the research are examples, not a recommendation.

## What stays with a person

- Booking visits and inspecting vehicles.
- Preparing estimates and explaining findings.
- Getting approval for additional work.
- The repair, service, and detailing work.
- Agreeing fleet terms.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
