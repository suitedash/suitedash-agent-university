# Generic chain 01: Service Funnel

- Purpose: A worked example of a service business that takes an inquiry, sends a proposal, signs an agreement, invoices, delivers a Project, and follows up.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A business that sells scoped services: agencies, consultants, freelancers, coaches. A prospective client raises a hand through a website, an email link, or a referral, is qualified, receives a proposal, signs an agreement, pays, and moves into delivery. The door can be a Kickoff Form, Staff Submit for calls and walk-ins, an Import with an Auto-Template, or API or Zapier entry. All of them lead into the same funnel.

## Example setup

1. **Intake.** Set up the Kickoff Form so new people enter as Prospects. That makes Circles, Schedules, and Proposals available. Set the intake Coordinator. A returning Contact uses the known-Target side of the form and can skip qualification.
2. **Form submitted.** Send an acknowledgment, alert staff, set the Coordinator, add the person to a "New Prospect" Circle, apply a Follow-up Generator for qualification touches, and save the answers as a Note.
3. **Qualification.** If the form asks a qualifying question, use per-answer automations. Unqualified answers add the person to a nurture Marketing Audience and stop. Qualified answers continue. If a person qualifies instead, staff apply a "Qualified" Auto-Template from the Contact's Dashboard in a few clicks.
4. **Proposal.** Set the Salesperson, start the Dynamic Proposal Generator to create a Direct Proposal, move the person from "New Prospect" to "Proposal Sent", and add them to a "Proposal Follow-Up" Schedule. If the proposal shows tiers, Circle controls on rows, columns, and blocks can show different content to different Circles.
5. **Reminders that manage themselves.** The Schedule sends nudges a few days apart, prompts the Salesperson to call, and then moves the person to a firmer escalation Schedule. When the proposal is approved or rejected, remove them from whichever Schedule holds them.
6. **Approved.** Approving the proposal converts the Prospect to a Client. Move them from "Proposal Sent" to "Proposal Signed", send the portal invitation if they do not have access yet, and hand the Coordinator from sales to delivery.
7. **Agreement.** Generate the service agreement with the Document Generator and add the person to a "Contract Reminder" Schedule.
8. **Signed.** When the agreement is fully signed, remove the contract reminders and start the On-Demand Invoice Generator for the deposit or full amount.
9. **Paid.** When the invoice is paid, start the Project Generator with its Task Template, apply the Folder Generator, move the client from "Proposal Signed" to "In Delivery", and tell the client and staff. The Project is allowed because the person became a Client at approval.
10. **During delivery.** Phase and Task automations set in the Project Template send progress notes and internal nudges for every generated Project.
11. **Completed.** When a generated Project completes, move the client from "In Delivery" to "Alumni", ask for a review, apply retention Follow-ups, and add them to a client newsletter Audience. For recurring work, use a Recurring Invoice Generator instead of one invoice.

## Rules this example respects

- No Project before the Client Role.
- No Circles, portal access, or Schedules for Leads.
- Agreements use the Document Generator. The proposal is the sales presentation.
- Tags only label. Circles and automations carry the function.

## Setup notes

- Set Proposal Approved on the blueprint Proposal, Document Fully Signed on the Contract Template, and Generated Project Completed on the Project Generator, so each setup covers every record created.
- To run a reminder Schedule again for the same person, remove and re-add them.
- Give each step Circle its own Dashboard. Circle assignment outranks Role assignment.
- The exact form setting for the intake Role is not confirmed. Check it in the account.

## Next

- [Chain index](../index.md)
- [The architect mindset](../../satellites/architect-mindset.md)
- [Generic chain 02, Appointment-Led](generic-02-appointment-led.md)
