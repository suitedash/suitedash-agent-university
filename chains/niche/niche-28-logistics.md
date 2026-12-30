# Niche chain 28: Logistics

- Purpose: A worked example of how to set up SuiteDash for a logistics or freight business.
- Last updated: Wednesday, December 30, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [staff-mediated-intake](../generic/generic-09-staff-mediated-intake.md) + [support-to-success](../generic/generic-05-support-to-success.md)

## When this chain fits

This fits a logistics business that moves freight for shippers who need it picked up and delivered on time: truckload and less-than-truckload, regular lanes, spot loads, and warehousing. It fits both asset carriers and freight brokers that arrange carriers. Customers want an accurate quote, a confirmed pickup, and a clear answer on where their shipment is.

The overall journey is a quote request with pickup, delivery, and freight details, a quote, a booking and pickup confirmation, a carrier or driver assigned, updates in transit, delivery with proof of delivery, invoicing with any accessorial charges, and the next load.

Three workflows cover that journey. A spot load from quote to delivery is the core path, and it creates the quote request form, Company setup, quote, booking confirmation, shipment status, document folders, and invoicing that the other two reuse, so it is the recommended first build. New shipper account setup differs in the entry, an account and credit setup before regular shipping, and in the decision, which includes agreeing terms. Regular lanes differ in the entry, a repeating schedule for an established shipper, and in the follow-up, which watches lane volume and recurring paperwork.

## How this kind of business usually runs

- A shipper requests a quote with pickup, delivery, and freight details. Rates depend on origin, destination, freight details, and dates, and quotes may be valid for a short time, for example 7 days.
- Each load record usually carries the shipper and consignee with addresses and contacts, the commodity and weight, the equipment type, the pickup and delivery windows, the rate, any accessorial budget such as detention, lumper, layover, or truck ordered not used, and the assigned carrier or driver.
- A load moves through quote, booked, covered by a carrier, in transit, delivered, and closed. Loads often stall between booked and covered, when no truck is found, and between delivered and closed, when proof of delivery does not come back.
- The shipper often does not pay until the bill of lading and proof of delivery reach their accounts payable.
- The documents that settle billing questions are the rate confirmation with the agreed linehaul, fuel surcharge, and accessorial terms, the bill of lading signed at pickup, and the proof of delivery signed at delivery with a timestamp and any receiver notes. Accessorial backup includes lumper receipts, detention logs or gate timestamps, written cancellation notices, and temperature logs for refrigerated loads.
- Accessorial charges are best priced before the load moves and listed in the rate confirmation or quote.
- Missing paperwork holds up the invoice.
- Brokers screen carriers before dispatch, checking operating authority, insurance, and carrier paperwork. That screening happens in the broker's own systems.
- Transit times are estimates.

## Workflow 1: Spot load from quote to delivery

The ideal spot load collects complete freight details, quotes a rate with accessorial charges listed, confirms the pickup when the shipper accepts, assigns a carrier or driver before pickup, shares updates in transit, collects the signed bill of lading and proof of delivery, invoices after delivery with agreed accessorial charges, and invites the next load.

1. **Quote request.** An inquiry form collects the pickup, delivery, freight details, and dates, and asks the shipper to say if the load is time-sensitive. The confirmation says the business will review the details and reply with a quote. The inquiry enters as a Prospect.
2. **Account setup.** Business shippers are set up as Companies, with the shipper contact as the Primary Contact.
3. **Quote.** Send an estimate with the rate, lane, and dates. Note that transit times are estimates, and list detention, extra stops, and other accessorial charges separately if they apply. Set the estimate's validity period. If details change, confirm a revised rate before booking.
4. **Booking.** When the shipper accepts, confirm the pickup. Convert a new shipper to a Client and send the portal invitation. Send a pickup confirmation to customers who opted in to texts. SMS needs Twilio.
5. **Carrier or driver.** Before pickup, confirm a carrier or driver is assigned. Alert staff if a booked shipment is close to its pickup time without one. For a broker, carrier screening and the carrier rate confirmation stay in the broker's own process.
6. **Pickup.** Record that the load was picked up, and keep the signed bill of lading with the shipment documents.
7. **In transit.** Share delivery updates with customers who opted in, and keep the shipment status in the portal. Tell customers early when something on the road changes the plan. Staff record in-transit and delivery updates.
8. **Delivery and proof of delivery.** When the shipment is delivered, send a delivery notice to customers who opted in, and place the bill of lading and proof of delivery in the portal. Alert staff if a delivered load has no proof of delivery on file. If proof of delivery has not arrived, follow up with the carrier or driver.
9. **Accessorial charges.** If detention, lumper fees, or other accessorial charges apply, collect the backup, such as timestamps or signed receipts, before adding them to the invoice, and check them against what was agreed when the load was booked.
10. **Invoicing.** Invoice after delivery on the agreed terms, often within 30 days, once the bill of lading and proof of delivery are on file. List accessorial charges and fuel surcharges as agreed when the load was booked. Ask customers to quote the invoice number and load reference with payment.
11. **Next load.** Let customers send details for their next load through the portal, and follow up with shippers who have regular lanes.

## Workflow 2: New shipper account setup

The ideal new shipper setup collects the shipper's details once, agrees the service terms and payment terms, sets up the Company and contacts, and makes the first load easy to book.

1. **Account request.** A new shipper asks to set up an account, or staff start the setup after a first quote. Collect the legal business name, addresses, contacts, billing contact, lanes of interest, and expected volume.
2. **Company setup.** Set the shipper up as a Company, with the shipper contact as the Primary Contact.
3. **Service agreement.** Where the business uses one, send the service agreement or terms for signature, and keep the signed copy in the shipper's folder.
4. **Payment terms.** Decide whether the shipper pays per load or on terms, and record the terms on the Company. Credit decisions stay with a person.
5. **Portal invitation.** Convert the shipper to a Client and send the portal invitation, so quotes, shipment status, and documents are in one place.
6. **First load.** The first load follows Workflow 1 from the quote request. Check that the billing contact and references are correct before the first invoice.
7. **Account review.** After the first loads, review paperwork, payment timing, and lane needs with the shipper.

## Workflow 3: Regular lanes

The ideal regular lane keeps a repeating schedule for an established shipper, confirms each pickup, keeps each load's documents together, invoices on the agreed terms, and watches for changes in lane volume.

1. **Lane agreement.** Record the lanes, frequency, equipment, rates, and accessorial terms agreed with the shipper.
2. **Load requests.** The shipper sends details for upcoming loads through the portal, or staff record them from a schedule.
3. **Pickup confirmation.** Confirm each pickup, and send pickup confirmations to customers who opted in to texts.
4. **Carrier or driver.** Confirm a carrier or driver is assigned before each pickup, and alert staff if one is missing close to pickup.
5. **Status and changes.** Keep each load's status in the portal, and tell the shipper early when something changes the plan.
6. **Documents per load.** Place each load's bill of lading and proof of delivery in the shipment folder. Alert staff if a delivered load has no proof of delivery on file.
7. **Invoicing.** Invoice on the agreed terms, per load or on the agreed billing cycle, with accessorial charges listed as agreed.
8. **Lane review.** Follow up with shippers who have regular lanes, and check in if lane volume drops from its usual pattern.

## Circles and triggers

- **Type Circles.** Add the shipper to a Type Circle for the kind of work, such as "Truckload", "Less-Than-Truckload", or "Warehousing". Only Prospects and Clients can be in Circles, so set the inquiry form so new shippers enter as Prospects. The exact form setting for the intake role is not confirmed, so check it in the account.
- **Step Circles.** Mark where the shipment is with Step Circles such as "Logistics Step 1: Quote Requested", "Logistics Step 2: Booked", "Logistics Step 3: In Transit", and "Logistics Step 4: Delivered". At each transition, remove the previous Step Circle and add the next.
- **Triggers.** Form Submitted starts the quote request. When the shipper accepts, convert a new shipper to a Client before invoicing, because an invoice needs the Client role. Staff record in-transit and delivery updates.

## Gates and constraints

- Confirm a revised rate before booking if the details change.
- Convert a new shipper to a Client before invoicing.
- Do not invoice a delivered load until the bill of lading and proof of delivery are on file, unless the business agrees otherwise.
- Add accessorial charges only as agreed when the load was booked, with backup.
- Tell customers early when something on the road changes the plan.
- Send text messages only to customers who opted in.

## Configuration notes

- Dispatch, tracking, and carrier management usually stay in the transportation management system. SuiteDash holds the shipper relationship, quotes, shipment status shared with the customer, documents, and billing.
- SMS needs Twilio.
- Warehousing customers can use the same account setup, documents, and billing pattern, with storage details recorded on the Company.
- Sample terms and validity periods in the research are examples, not a recommendation.

## What stays with a person

- Quoting and confirming rates.
- Assigning carriers or drivers and handling changes on the road.
- Screening carriers, for a broker.
- Collecting and checking delivery paperwork and accessorial backup.
- Agreeing account and payment terms.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
