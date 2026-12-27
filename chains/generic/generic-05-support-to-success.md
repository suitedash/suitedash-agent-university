# Generic chain 05: Support to Success

- Purpose: A worked example of an existing client relationship where a resolved support issue leads to a check-in and, when fitting, an expansion offer.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A business with existing clients where support is a high-trust moment. After an issue is resolved, the client gets a short follow-up experience, a satisfaction check, and, if happy, a path to more services. Common for agencies, IT and managed services, and recurring service businesses.

## Example setup

1. **Support Form submitted.** Use the known-Target side for existing clients. Create the ticket, alert the right staff member, set the Coordinator, and confirm receipt to the client.
2. **Resolved, marked by staff.** There is no confirmed trigger for a ticket status change, so the staff member applies a "Resolved" Auto-Template from the client's Dashboard. It applies a Follow-up Generator for a check-in in about three days and adds "Recently Resolved".
3. **Next login.** "Recently Resolved" is tied to a Start Page, so the client lands on a "Your issue is resolved, how did we do?" page. When that window ends, an automation removes the Circle and the client returns to their Dashboard.
4. **Check-in done.** When the check-in Follow-up is marked complete, staff choose the outcome, or a feedback Form sent by a Form Cannon routes it by answer:
   - **Satisfied:** offer next steps as buttons on the page, each running its own Auto-Template, or have staff start the Dynamic Proposal Generator for the added service.
   - **Unhappy:** alert staff and apply a sooner, personal Follow-up. Keep the client away from offers until the issue is recovered.
5. **Expansion.** If a proposal is approved, generate the agreement with the Document Generator, invoice when signed, and start the new delivery Project when paid. The client is already a Client, so the Project is allowed. Move them to "In Delivery".
6. **Stop chasing when done.** If the client buys before the check-in, cancel the remaining Follow-ups.

## Rules this example respects

- The clients here are already Clients, so Projects are allowed.
- If the public Support Form is used by strangers, do not add Circles or portal actions until they are Prospects or Clients, and no Project until they are a Client.
- The Support menu is controlled in the Support module settings, not by Circle menu rules.

## Setup notes

- Use a Follow-up Generator for the check-in, because Cancel Remaining Follow-ups only reaches Follow-ups it added.
- Whether an individually assigned Dashboard overrides a Circle Start Page is not confirmed.

## Next

- [Chain index](../index.md)
- [Portal Content](../../satellites/portal-content.md)
- [Niche chain 25, Software / IT](../niche/niche-25-software-it.md)
