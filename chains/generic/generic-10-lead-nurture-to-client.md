# Generic chain 10: Lead Nurture to Client

- Purpose: A worked example of a business that builds an audience, nurtures it, and moves people up the Role ladder one qualification at a time.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A business that plays the long game: collect an audience, warm it with marketing, and qualify people step by step instead of selling at the door. It shows the Role limits at each level. No level is required, and businesses skip levels often.

## Example setup

1. **Audience.** People join a Marketing Audience as Subscribers, outside the CRM. A Drip Sequence sends timed emails that teach, show proof, and invite the next step. The Subscriber Form that collects them is not part of the workflow. If the Audience is standalone, list a Subscriber Form as something to build so people can join.
2. **First real interest.** The Subscriber submits a Kickoff Form, Quiz Form, or Booking Form linked from a drip or Landing Page, and enters the CRM as a Lead. They stay a Subscriber too.
3. **Lead level.** Apply a Follow-up Generator, send the promised resource, set the Coordinator, and save a Note. Leads cannot have portal access, Circles, Estimates, Proposals, Documents, or Projects. Cancel remaining Follow-ups when they reply or book.
4. **Qualified as a Prospect.** A completed call, a quiz result, or a staff decision leads to the move from Lead to Prospect. This move is done by staff. The only Role action in the Automation Suite is Convert to Client. A daily Trigger Logic sweep can alert staff, but it cannot make this move. As a Prospect, the person can get the portal invitation and join "Open Opportunities", whose pages show case studies. A Prospect cannot receive an Invoice, a deposit included, until converted to a Client. When a Prospect first logs in, alert the Salesperson, and optionally create a Deal.
5. **Proposal.** Start the Dynamic Proposal Generator. If rejected, alert staff and move the person into longer nurture. They keep the progress they made.
6. **Approved.** Convert to Client, start the Project Generator, invoice, and move from "Open Opportunities" to "Client Onboarding". Optionally move them from a prospect Audience to a client newsletter Audience.

## Rules this example respects

- No Projects before the Client Role.
- No Circles, portal access, or Schedules for Leads. Lead nurture uses Follow-ups.
- Agreements use the Document Generator.

## Setup notes

- Prospect Confirms Account and Logs In and Client Confirms Account and Logs In are separate triggers.
- Design each level's automations within that level's limits.

## Next

- [Chain index](../index.md)
- [The CRM model](../../satellites/crm-model.md)
- [Entry Points](../../satellites/entry-points.md)
