# Generic chain 02: Appointment-Led

- Purpose: A worked example of a business that sells through a booked call, with reminders timed around the appointment and a post-call path into proposal and delivery.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A business whose sales run through a conversation: discovery calls at an agency, a first consult with a consultant, a breakthrough session with a coach. The prospective client books, reminders go out around the appointment's own date, the call happens, and the path after the call joins the usual proposal, agreement, and delivery steps.

## Example setup

1. **Intake.** The Booking Form books the appointment and runs the Kickoff machinery. New people enter as Prospects, because Circles and Schedules need Prospect or Client. The exact form setting for the intake Role is not confirmed, so check it in the account. A known Contact booking another call does not get onboarded again.
2. **Booked.** On Appointment Booked, set on the Appointment Generator, send a confirmation, alert staff, add "Call Scheduled", and add the person to an "Appointment Reminders" Dynamic Schedule. The platform supplies each booking's date and time as the Based-On Date. That Based-On Date and its Time Zone cannot be edited.
3. **Reminders around the call.** For example, 14 days before send prep material, 7 days before send an agenda and optionally an Update Form for pre-call answers, 1 day before send an email and SMS, and 1 day after send a thank-you and next step.
4. **Canceled.** Remove the reminders, add the person to a gentle "Rebooking Nurture" Schedule, and send a rebooking link.
5. **Rescheduled.** Remove and re-add the person to "Appointment Reminders" so the sent flags reset, and confirm the new time. Whether re-adding picks up the new date is not confirmed, so check it in the account.
6. **Call completed.** Alert staff, save a call summary Note, and remove "Call Scheduled".
7. **Post-call decision by staff.** The person who ran the call applies one Auto-Template:
   - **"Qualified, Send Proposal":** set the Salesperson, start the Dynamic Proposal Generator, add "Proposal Sent", and start proposal reminders.
   - **"Qualified, Straight to Agreement":** for small, high-intent work, convert to Client, generate the agreement with the Document Generator, and start agreement reminders.
   - **"Not a Fit":** remove reminder Schedules, add to a nurture Audience, and alert staff.
8. **Continue as the service funnel.** From approval onward, follow [generic chain 01](generic-01-service-funnel.md): convert to Client, agreement, invoice, Project, delivery, and Alumni.

## Rules this example respects

- No Project before the Client Role.
- No Circles or Schedules for Leads.
- Agreements use the Document Generator.

## Setup notes

- Use a Dynamic Schedule for timing around an appointment. Do not imitate it with a Custom Field date.
- Bookings stay linked to their Appointment Generator, so availability changes carry through.
- The same post-call Auto-Templates can be applied in bulk from a Circle if staff handle a day's calls together.
- SMS needs Twilio.

## Next

- [Chain index](../index.md)
- [Generic chain 01, Service Funnel](generic-01-service-funnel.md)
- [The Automation Model](../../satellites/automation-model.md)
