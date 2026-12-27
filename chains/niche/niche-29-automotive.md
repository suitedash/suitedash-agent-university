# Niche chain 29: Automotive

- Purpose: A worked example of how to set up SuiteDash for an automotive service or repair business.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A shop that services, repairs, and details cars and light trucks for local drivers and fleet accounts, from routine maintenance to tracking down a warning light.

## How this kind of business usually runs

- A customer requests service, and the shop checks its schedule and books the visit.
- Most customers are not mechanics, so findings are explained in plain terms.
- An estimate is sent before work starts, and any additional work needs the customer's approval.
- Payment is due when the customer collects the vehicle, unless other terms are agreed.
- The shop keeps a service history for each vehicle and reminds customers when the next service is due.

## Example setup

1. **Service request.** An inquiry form collects the vehicle details and the problem or service needed. The confirmation says the shop will check its schedule and reply to book the visit, and asks the customer to say if the vehicle cannot be driven to the shop.
2. **Booking.** Book the visit and send an appointment reminder to customers who opted in to texts. SMS needs Twilio.
3. **Inspection and estimate.** After inspection, send an estimate for the parts and labor, explained in plain terms. The customer can approve it or ask questions in the portal. Alert staff if an estimate has waited for approval for more than a day.
4. **Additional work.** If the shop finds something else, contact the customer for approval before doing more work.
5. **Fleet accounts.** Fleet customers can be set up as Companies, with the fleet contact as the Primary Contact.
6. **Ready for pickup.** When the work is done, send a vehicle-ready notice to customers who opted in. Convert the customer to a Client before the invoice is made available, because an Invoice needs the Client Role, and estimate approval does not convert a Prospect. Then make the invoice available in the portal.
7. **Payment and pickup.** Payment is due at pickup unless other terms are agreed. Storage for vehicles collected well after completion can be billed as listed.
8. **Service history.** Keep the vehicle's service history, approved estimates, and past invoices in the customer's portal.
9. **Next service.** Remind regular customers when their next service is due, and follow up if a regular customer is past their usual service interval and has not booked.

## Circles and triggers

- **Type Circles.** Add the customer to a Type Circle for the kind of work, such as "Service", "Repair", or "Detailing". Only Prospects and Clients can be in Circles, so set the inquiry form so new customers enter as Prospects. The exact form setting for the intake Role is not confirmed, so check it in the account.
- **Step Circles.** Mark where the visit is with Step Circles such as "Service Step 1: Requested", "Service Step 2: Booked", "Service Step 3: Estimate Sent", and "Service Step 4: Ready for Pickup". At each transition, remove the previous Step Circle and add the next.
- **Triggers.** Form Submitted starts the service request. Appointment Booked can start the appointment reminder. Estimate approval does not convert a Prospect to a Client, so convert the customer to a Client before the invoice is made available.

## What stays with a person

- Booking visits and inspecting vehicles.
- Preparing estimates and explaining findings.
- The repair and service work.

## Next

- [Niche chain index](index.md)
