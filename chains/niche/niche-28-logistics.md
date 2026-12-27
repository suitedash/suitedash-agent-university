# Niche chain 28: Logistics

- Purpose: A worked example of how to set up SuiteDash for a logistics or freight business.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A logistics business that moves freight for shippers: truckload and less-than-truckload, regular lanes, spot loads, and warehousing. Customers want an accurate quote, a confirmed pickup, and a clear answer on where their shipment is.

## How this kind of business usually runs

- A shipper requests a quote with pickup, delivery, and freight details.
- Rates depend on origin, destination, freight details, and dates, and quotes may be valid for a short time.
- Customers follow pickup and delivery status, find bills of lading and proof of delivery, and send details for the next load.
- Missing paperwork can hold up the invoice.

## Example setup

1. **Quote request.** An inquiry form collects the pickup, delivery, freight details, and dates, and asks the shipper to say if the load is time-sensitive. The confirmation says the business will review the details and reply with a quote.
2. **Account setup.** Business shippers can be set up as Companies, with the shipper contact as the Primary Contact.
3. **Quote.** Send an estimate with the rate, lane, and dates. Note that transit times are estimates, and list detention, extra stops, and other accessorial charges separately if they apply. If details change, confirm a revised rate before booking.
4. **Booking.** When the shipper accepts, confirm the pickup. Convert a new shipper to a Client and send the portal invitation. Send a pickup confirmation to customers who opted in to texts. SMS needs Twilio.
5. **Carrier or driver.** Before pickup, confirm a carrier or driver is assigned. Alert staff if a booked shipment is close to its pickup time without one.
6. **In transit.** Share delivery updates with customers who opted in, and keep the shipment status in the portal. Tell customers early when something on the road changes the plan.
7. **Proof of delivery.** When the shipment is delivered, send a delivery notice and place the bill of lading and proof of delivery in the portal. Alert staff if a delivered load has no proof of delivery on file.
8. **Invoicing.** Invoice after delivery on the agreed terms, often within 30 days. List accessorial charges and fuel surcharges as agreed when the load was booked. Ask customers to quote the invoice number and load reference with payment.
9. **Next load.** Let customers send details for their next load through the portal, and follow up with shippers who have regular lanes.

## Circles and triggers

- **Type Circles.** Add the shipper to a Type Circle for the kind of work, such as "Truckload", "Less-Than-Truckload", or "Warehousing". Only Prospects and Clients can be in Circles, so set the inquiry form so new shippers enter as Prospects. The exact form setting for the intake Role is not confirmed, so check it in the account.
- **Step Circles.** Mark where the shipment is with Step Circles such as "Logistics Step 1: Quote Requested", "Logistics Step 2: Booked", "Logistics Step 3: In Transit", and "Logistics Step 4: Delivered". At each transition, remove the previous Step Circle and add the next.
- **Triggers.** Form Submitted starts the quote request. When the shipper accepts, convert a new shipper to a Client before invoicing, because an Invoice needs the Client Role. Staff record in-transit and delivery updates.

## What stays with a person

- Quoting and confirming rates.
- Assigning carriers or drivers and handling changes on the road.
- Collecting and checking delivery paperwork.

## Next

- [Niche chain index](index.md)
