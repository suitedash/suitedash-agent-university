# Generic chain 06: Date-Anchored Event

- Purpose: A worked example of a business whose delivery timeline hangs off one known future date, such as a wedding, tax deadline, conference, renewal, or launch.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

The whole timeline is built around one date collected at intake. Tasks, reminders, and follow-ups sit before the date for preparation and after it for follow-up, review, and referral. Each new client supplies their own date, so the structure repeats unchanged.

## Example setup

1. **Intake.** The Kickoff Form asks for the date and saves it in a date Custom Field. Use a Target Custom Field unless the date belongs only to a Company or Contact.
2. **Close.** Proposal, approval, agreement, signature, and invoice follow the usual path, ending with the person as a Client before Projects or Schedules start.
3. **Paid.** When the invoice is paid, start the Project Generator with its Task Template and add "Event In Production". Task due dates are Relative Dates from the Custom Field date, for example 30 days before, 7 days before, the day itself, and 7 days after.
4. **Client reminders.** When the Project is generated, add the client to a Direct Schedule whose Based-On Date is the same Custom Field. For example, 30 days before send what to expect, 7 days before send final confirmations, 1 day after say thank you, and 7 days after ask for a review. If the anchor is an appointment instead, use a Dynamic Schedule.
5. **Review.** The review step sends a feedback Form by Form Cannon. Happy answers get a referral ask. Unhappy answers alert staff and apply a recovery Follow-up.
6. **Completed.** When the generated Project completes, move the client from "Event In Production" to "Event Alumni".

## Repeat cycles and date changes

To run a Schedule for the same person again, remove and re-add them, because sent steps do not run again. For next year's cycle: set the new date in the Custom Field, remove from the Schedule, add back to the Schedule, and start the Project Generator again. Package those moves as one "Re-Enroll" Auto-Template so staff can run them in a few clicks. If a client changes the date, update the Custom Field and reset the Schedule the same way, because the Schedule does not reset itself.

## Rules this example respects

- Projects and CRM Schedules come after the Client Role. Schedules list only Prospects and Clients.
- Negative Relative Dates need a future Based-On Date, so use the Custom Field date, not the generation date.

## Next

- [Chain index](../index.md)
- [The Automation Model](../../satellites/automation-model.md)
- [Niche chain 24, Photography](../niche/niche-24-photography.md)
