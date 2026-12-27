# Niche chain 16: Health Care / Therapy

- Purpose: A worked example of how to set up SuiteDash for a therapy, counseling, or clinic practice.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the practice actually works.

## When this chain fits

A therapy or clinical practice that takes inquiries, completes confidential intake, delivers care as recurring appointments, and bills per visit, by package, or on a care plan. Examples include self-pay therapy by video, cash-pay physical therapy, and skills groups.

## How this kind of business usually runs

- Intake collects contact details, insurance if relevant, presenting concerns, and practitioner preference.
- Consent for treatment is signed before care begins.
- The appointment is the unit of delivery.
- Patients must never see or learn about other patients.

## Example setup

1. **Inquiry.** An intake form collects contact details, insurance if relevant, presenting concerns, and practitioner preference. Assign the practitioner based on the preference answer. Add the person to "New Prospect" and to a care Circle such as "Care: Individual" or "Care: Couples". Create the patient folder.
2. **Intake paperwork.** Send the portal invitation, because the intake forms are delivered in the portal. Send the intake forms, such as a clinical assessment and a privacy acknowledgment, and a file request for an insurance card if needed. The welcome message includes a link to book the initial consultation.
3. **Consent.** Send the consent for treatment for e-signature. Practices that want consent first can put the booking link in the message sent after consent is signed.
4. **Appointments.** When an appointment is booked, send reminders, for example an email 48 hours before and a text 2 hours before where texting is set up. SMS needs Twilio.
5. **First payment.** Convert the person to a Client before sending the visit invoice. After the first appointment, send the visit invoice, or add the visit to a monthly statement. Assign a treatment plan checklist for between-session homework and resources.
6. **Ongoing care.** Each new booking repeats the reminders. If an appointment is cancelled or missed, staff mark it cancelled, stop its reminders, and start a short rebooking follow-up. SuiteDash has no dedicated no-show trigger, so staff marking is the signal.
7. **Progress checks.** Track sessions completed in a number field. When it reaches a set number, for example 6, send a progress form, reset the count, and alert the practitioner to review. Decide how the count is updated, for example by staff after each visit.
8. **Billing.** Per-visit charges can roll into one monthly statement with an accumulating invoice. A care plan can bill on a recurring invoice or subscription. If a payment fails, alert staff and start payment reminders, which stop when payment is received.
9. **Packages and groups.** For visit packages, sell the package up front and track visits used. For a skills group, an interest form leads to a screening call, a group agreement, payment before the first session, weekly reminders, and completion.
10. **Superbills.** Where clients submit their own insurance claims, provide superbills through the portal.
11. **Discharge.** When the clinician decides care is complete, they run a "Discharge" Auto-Template that moves the client to "Alumni", stops open follow-ups, and optionally adds them to a wellness newsletter if they consented. A returning patient can re-enter through the original intake form. Remove and re-add a returning patient to any Schedule being reused, or its sent reminders will not fire again.

## Privacy

Members of the same Circle cannot see or message each other. Limit messaging by Circle, and tie clinical custom fields to Circles so they appear only for the right patients. Do not put clinical content in email or text messages. Use portal documents and folders for sensitive material. SuiteDash provides these isolation features, but meeting any regulatory duty, such as HIPAA, remains the practice's own responsibility.

## What stays with a person

- Clinical screening, consent conversations, and care.
- Marking missed appointments.
- Discharge decisions.

## Next

- [Niche chain index](index.md)
