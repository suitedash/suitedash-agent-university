# Niche chain 08: Real Estate

- Purpose: A worked example of how to set up SuiteDash for a real estate agent or agency.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the agency actually works.

> **Based on:** [date-anchored-event](../generic/generic-06-date-anchored-event.md) + [service-funnel](../generic/generic-01-service-funnel.md)

## When this chain fits

Like every chain, this is a best-practice example - gravity, not rails. An agency's stated transaction process always wins; shorten, reorder, or amputate links to match it.

Fits buyer/seller representation: a prospective client inquires on one of two doors, signs a representation agreement, and the transaction runs against a closing date with hard contractual deadlines (inspection, financing contingency, walkthrough) in between - then years of past-client nurture after the keys change hands.

## The niche delta

- **Entry point:** **two Kickoff Form Variants** - a buyer inquiry and a seller inquiry (the niche's separate-doors reality). Each form assigns its TYPE Circle at entry (Kickoff Forms can assign Circles directly, multiple allowed): "Buyers" / "Sellers". A client selling AND buying holds both - additive Circles fit perfectly. Initial consultations ride the Appointment Generator (Booking Form Variants are the alternative doors; either converges at link 1).
- **Niche assets:** the listing agreement / buyer representation agreement via **Generate Document** (eSigned); **Send File Request** for pre-approval letters, financial documents, disclosures; Apply Folder Generator for the transaction file structure; **Email External(s)** - the documented action for people OUTSIDE the platform - for lender, title company, and inspector coordination.
- **TYPE Circles:** "Buyers", "Sellers" (routing which agreement, which Project Generator, which content each side gets).
- **STEP Circles:** the shared ladder - "New Prospect" (inquiry), "Representation Signed" (the step before a transaction: the buyer searches, the seller prepares to list), "In Delivery" (active transaction), "Alumni" (closed → past-client nurture). "Representation Signed" is the service's first step Circle, named for the step.
- **Based-On Date anchors:** (1) the "Closing Date" Custom Field (date type) - THE anchor: stamped when an offer is accepted; the contract-to-close Project's Task Template hangs **-30d inspection, -21d financing contingency, -7d final walkthrough, 0 closing day, +7d post-close** off it as Relative Dates. (2) date-of-generation for the pre-contract Projects (listing prep / home search - negative Relative Dates make no sense there). (3) The same "Closing Date" field does double duty post-close: **Custom Field Date Each Year** Trigger Logic = the home-anniversary check-in engine.
- **Industry triggers/actions:** Document Fully Signed (Contact) on the representation-agreement Contract Template; the offer-accepted moment is a staff decision with no platform event - the documented 3-click Auto-Template carries it; Phase Completed for client status notes; Generated Project Completed for the post-closing fork.
- **Deadline discipline:** contractual deadlines ride the "Contingency Watch" Direct Schedule (Based-On Date = the Closing Date Custom Field) AND the Project's Relative-Date Tasks - Schedule for people-facing reminders, Tasks for staff-facing work. **Closing dates MOVE** - Set Custom Field Value re-anchors the Tasks, but the Schedule needs the remove/re-add pair (package as one "Closing Moved" Auto-Template; Dynamic-Schedule re-anchoring is unpinned - treat the Direct-Schedule reset as the safe path).

## The daisy chain (niche-adapted)

0. **[Intake decision]** Both Kickoff Form Variants' Unknown-Target faces bring inquiries in at the **Prospect Role** - Circles, Schedules, and the Document machinery unlock immediately. The exact form-intake Role setting is not yet confirmed; confirm the mechanism before building link 0 verbatim. Each form's built-in Circle assignment adds its TYPE Circle ("Buyers" / "Sellers") at the door.
1. **TRIGGER: Form Submitted (either form)** → Send Email to Target (received + consultation booking link) · Email Internal(s) (agent on duty) · Set Coordinator (the agent) · **Add to Circle(s): "New Prospect"** **[Circle transition - entry]** · Apply Follow-Up Generator(s) (consultation chase +2d/+5d) · Create Note (which door, what they want).
2. **Consultation → agreement:** the consultation books and runs (Appointment Booked → Dynamic Schedule reminders: -2d prep, day-of) → qualified → **Generate Document** (listing agreement for Sellers / buyer representation agreement for Buyers - merged data, eSigning) · Add to Schedule: "Agreement Reminder" **[Based-On Date anchor: date added]** (+3d/+7d - the self-managing shape). (Agencies that present services first insert a Dynamic Proposal Generator + the shared "Proposal Sent" Circle here - optional, no other redesign.)
3. **TRIGGER: Document Fully Signed (Contact)** (once on the Contract Template - build-once) → **Convert to Client** **[Role transition - REQUIRED before any Project]** · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Representation Signed"** **[Circle transition]** · Remove from Schedule: "Agreement Reminder" (close pair) · Send Portal Access Invitation Email · Apply Folder Generator (the transaction file structure).
4. **Pre-contract phase (forks by TYPE Circle):** **Apply Project Generator** - Sellers: "Listing Prep" (Phases: Pre-Listing Prep → Active Listing → Showings & Offers); Buyers: "Home Search" (Phases: Needs Assessment → Property Showings → Offer & Negotiation). Based-On Date = date of generation · Send File Request (pre-approval / financial documents) · **Phase Completed** → Send Email to Target (status note - built once in the Project Template, replicated per client).
5. **Offer accepted (a human moment - no platform event for it):** the agent fires the 3-click "Under Contract" Auto-Template → **Set Custom Field Value** ("Closing Date" - THE Based-On Date anchor) · **Apply Project Generator: "Contract-to-Close"** (Task Template Relative Dates swiveling off the Closing Date: **-30d** inspection window · **-21d** financing contingency · **-7d** final walkthrough · **0** closing day · **+7d** post-close) **[Based-On Date anchor]** · **Remove from Circle(s): "Representation Signed" + Add to Circle(s): "In Delivery"** **[Circle transition]** · **Add to Schedule: "Contingency Watch"** (BoD = the same Custom Field - people-facing deadline reminders) · **Email External(s)** (title company + lender: transaction opened).
6. **The deadline engine runs:** Schedule steps fire (financing-contingency alert, appraisal nudge, walkthrough reminder - Send Email to Target + Email Internal(s)); Task Completed / Phase Completed drive internal nudges and client status emails; interim Documents (amendments, addenda) via Generate Document as needed.
7. **The closing moved (it always does):** staff fires the "Closing Moved" Auto-Template → **Set Custom Field Value** (new Closing Date - Tasks re-anchor instantly) → **Remove from Schedule → Add to Schedule** ("Contingency Watch" - the reset pair; scheduled steps flag once sent and never refire otherwise).
8. **TRIGGER: Generated Project Completed** (on the Contract-to-Close Generator - covers every transaction) → **Remove from Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** **[Circle transition - the past-client surface]** · Send Email to Target (congratulations + the review ask) · Apply Follow-Up Generator(s) (+7d settling-in check-in, +30d) · **Add to Marketing Audience: "Past Client Nurture"** (the niche's post-closing drip - reviews, referrals) · Email Internal(s) (closeout).
9. **The long game (annual engine):** Trigger Logic - IF Today's Date EQUALS **Custom Field Date Each Year** ("Closing Date") → the home-anniversary Auto-Template: Send Email to Target (anniversary check-in + referral ask). Referrals re-enter through link 1's two doors - the chain re-feeds itself; identity resolution keeps one record per person.

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 3) strictly precedes every Apply Project Generator (links 4, 5).
- **No Circles for Leads · no Portal for Leads · Schedules Prospect/Client-only** - Prospect-at-intake design; the TYPE Circle assignment happens on the form at the Prospect Role; the Portal invitation waits for Client (link 3).
- **Agreements via Document Generator** - representation agreements are signed Documents; a proposal, if used, is a Dynamic Proposal Generator presentation only.
- **No invented triggers** - "offer accepted" and "closing moved" are not Automation Opportunities; both are documented 3-click Auto-Template moments. "Anniversary" runs on documented Trigger Logic date conditions.
- **Plan gates** - Send SMS deadline alerts require Twilio; no Custom Menu dependency in the base chain.

## Configuration notes

- **One Custom Field, two engines:** the "Closing Date" field anchors the transaction (Relative-Date Tasks + the Contingency Watch Schedule) AND the post-close anniversary (Custom Field Date Each Year). Never create a second anniversary field - stamp once, reference everywhere.
- **Two Projects per side, by design:** pre-contract work hangs off the date of generation; contract-to-close hangs off the Closing Date Custom Field. One Generator can't swivel off two anchors - splitting is the documented-correct build, not redundancy.
- **The remove/re-add rule governs every reschedule** - write it into the "Closing Moved" Auto-Template and the recipient notes; silent non-resending is the classic failure.
- **Build once, at the right surface:** Document Fully Signed (Contact) on the Contract Template; Generated Project Completed on each Project Generator; Phase/Task Automations inside the Project Templates replicate per transaction.
- **Open/close pairs:** "Agreement Reminder" add ↔ remove on signature; "Contingency Watch" add ↔ remove/reset on completion or move; every Circle add names its later removal.
- **Dual-face forms:** both Kickoff Form Variants' Known-Target faces skip re-qualification - a past client referred back in jumps to the agreement step.

## Template Library shortcuts

- The **three Project Generators + their paired Task Templates travel together** through the Library ("Listing Prep", "Home Search", "Contract-to-Close") - the Relative-Date skeletons install instead of rebuilding. The chain's biggest shortcut.
- The **buyer/seller Kickoff Forms** and the **representation-agreement Contract Templates** start from Library designs; re-map each form's Circle assignment to the account's TYPE Circles.
- The **post-closing Drip Sequence Template** loads into the "Past Client Nurture" List rather than writing drips one by one.

## Author hints (for cross-account sharing)

- **Custom Field REQUIRED:** "Closing Date" - Contact Custom Field, **date type**. Re-point (a) the Contract-to-Close Project Generator's Based-On Date, (b) the "Contingency Watch" Schedule's Based-On Date, (c) the anniversary Auto-Template's Trigger Logic condition, and (d) the "Under Contract"/"Closing Moved" templates' Set Custom Field Value at it. The chain's load-bearing hint.
- **Circles expected:** the shared ladder ("New Prospect", "Representation Signed", "In Delivery", "Alumni") + TYPE ("Buyers", "Sellers") - annotate which form assigns which TYPE Circle and the Dashboard pairings.
- **Generators expected:** Document Generator + listing/buyer-agreement Contract Templates, three Project Generators + Task Templates (annotate each one's Based-On Date source), Follow-Up Generator (consultation chase), Drip Sequence Template (past-client nurture).
- **Schedules expected:** "Agreement Reminder", "Contingency Watch" - annotate the negative Relative Dates and the remove/re-add reset rule.
- **Auto-Templates expected:** "Under Contract" (stamps the Closing Date + fires the contract-to-close stack), "Closing Moved" (the remove/re-add pair), the home-anniversary template behind the Each-Year condition.
- **File Requests + External email list expected:** the document-collection requests; annotate which Externals (title, lender) the Email External(s) steps target - recipients re-point to their own partners.


## What stays with a person

- Consultations, showings, and negotiation.
- Deciding when an offer is accepted and updating dates that move.
- Following the agency's own rules on agreements, disclosures, and wire safety.

## Next

- [Niche chain index](index.md)
