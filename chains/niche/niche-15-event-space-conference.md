# Niche chain 15: Event Space / Conference

- Purpose: A worked example of how to set up SuiteDash for an event venue or conference space.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the venue actually works.

> **Based on:** [date-anchored-event](../generic/generic-06-date-anchored-event.md)

## When this chain fits

**Gravity, not rails** - a best-practice example, never an override; a planner's stated process always wins. Weddings, corporate events, galas, social celebrations: the entire business hangs off ONE known future date collected at inquiry. This is THE canonical expression of the Based-On-Date-from-a-Custom-Field pattern - prep Tasks and milestone billing before the date, review and referral machinery after it, and an annual rebooking loop that feeds the chain back into itself.

## The niche delta

- **Entry point:** the event-inquiry **Kickoff Form** (event type, date, guest count, budget range) at the **Prospect Role** - "What is the date of your event?" writes **"Event Date", a Custom Field (date type)**. The Based-On Date is stamped at intake, before anything fires - the canonical source pattern from [automation-model](../../satellites/automation-model.md).
- **One field, three consumers:** "Event Date" drives (1) the Project Generator's Based-On Date (prep/production Tasks), (2) the client-facing Direct Schedule "Event Countdown", and (3) the annual-rebooking Trigger Logic sweep (Custom Field Date Each Year, ± offset). Re-pointing all three is the chain's load-bearing configuration.
- **TYPE Circles (industry client types):** "Event: Wedding", "Event: Corporate", "Event: Social" - routing to per-type Project Generators (each event type's Phase skeleton differs); the same client may hold Corporate + Social for different events.
- **STEP Circles:** shared ladder, unmodified - "New Prospect" → "Proposal Sent" → "Retainer Due" (converted, retainer not yet paid) → "In Delivery" (event in production) → "Alumni". "Retainer Due" is the service's first step Circle: it names the step, so the staff board shows who still owes the retainer. (The generic chain's "Event: In-Production"/"Event: Alumni" predate the Sweep C shared-vocabulary convention; this niche uses the shared names.)
- **Milestone billing off the date (niche signature):** the countdown Schedule's **-30d step fires an On-Demand Invoice Generator (25%)** and the **-7d step fires the final 25%** - a Schedule step can fire the entire Automation Suite, Generators included (documented). The 50% retainer rides the contract-signed stack. (Contrast with [contractor](niche-12-construction-property.md): Phase-Completed milestone billing - two documented shapes of the same idea.)
- **Vendor coordination via Email External(s):** venues, caterers, florists are people OUTSIDE the platform - countdown steps and Phase/Task Automations email them at -30/-14/-7 (confirmations, run-of-show). Staff-facing "Day-Of" Checklist instances (Checklist Generator assigns to staff too - documented) carry the internal coordination list.
- **Post-event loop:** +1d thank-you, +7d review Form Cannon with per-answer branches (delighted → testimonial + referral ask - referrals re-enter through the same Kickoff Form, the chain re-feeds itself; unhappy → escalation + recovery Follow-Ups); annual rebooking via Trigger Logic.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Kickoff Form, Unknown-Target face → **Prospect Role** (intake-Role mechanism caveat, as in [service-funnel](../generic/generic-01-service-funnel.md)). The date question → "Event Date" Custom Field (date type). Known-Target face: a returning client planning next year's event skips qualification and jumps to link 3.
1. **TRIGGER: Form Submitted** (per-answer-choice on event type) → **Add to Circle(s): "New Prospect"** + event-type TYPE Circle **[Circle transition - entry]** · Set Coordinator (the planner) · Send Email to Target (acknowledgment + consultation booking link) · Apply Follow-Up Generator(s) (consultation chase) · Email Internal(s) · Create Note (guest count, budget, answers).
2. **[Consultation - optional appointment block]** **TRIGGER: Appointment Booked** → Add to Schedule: "Consult Reminders" (Dynamic Schedule - BoD passed per booking, not editable). **TRIGGER: Appointment Completed** → the planner's 3-click "Send Proposal" Auto-Template (human judgment, machine execution).
3. **[Proposal]** (the Auto-Template, or the qualified branch of link 1) → Set Salesperson · **Dynamic Proposal Generator** (package tiers via Circle-tiered content + Add-ons - **Add-on Purchased** triggers handle upgrades) · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Proposal Sent"** · **Add to Schedule: "Proposal Follow-Up"** **[Based-On Date anchor: date added - +3d/+7d/+14d self-managing; Proposal Approved removes them]**. **TRIGGER: Proposal Rejected** → salvage: Remove from Schedule, Tags `lost`, Add to Marketing Audience (next-year nurture).
4. **TRIGGER: Proposal Approved** → **Convert to Client** **[Role transition - REQUIRED before any Project exists]** · **Remove from Circle(s): "Proposal Sent" + Add to Circle(s): "Retainer Due"** · Send Portal Access Invitation Email · **Generate Document** (the event contract - Document Generator, merged data, eSigning) · **Add to Schedule: "Contract Reminder"**.
5. **TRIGGER: Document Fully Signed (Contact)** (on the Contract Template) → Remove from Schedule: "Contract Reminder" · **On-Demand Invoice Generator** (50% retainer).
6. **TRIGGER: Invoice Paid** (retainer - money on a LATER documented trigger than link 4's conversion; the gate can't be crossed by stack ordering) → **Apply Project Generator** **[Based-On Date anchor: "Event Date" Custom Field]** - Phases: Planning & Vendor Coordination → Design & Theme → Logistics & Timeline → Rehearsal/Setup → Event Day → Post-Event Wrap-Up; Tasks at -30/-14/-7/0/+1/+7 Relative Dates swiveling off the date · Apply Folder Generator (inspiration + documents Shared Folder) · **Remove from Circle(s): "Retainer Due" + Add to Circle(s): "In Delivery"** · **Add to Schedule: "Event Countdown"** (Direct Schedule - **BoD = the same "Event Date" field**) · **Fire Form Cannon(s)** (planning questionnaire Update Form - theme, dietary, vendor preferences) · Send Email to Target (welcome to planning).
7. **[The countdown runs the business - "Event Countdown" steps]** **-30d:** On-Demand Invoice Generator (25% milestone) + Send Email to Target (milestone note) + **Email External(s)** (vendor confirmations) · **-14d:** Email External(s) (run-of-show to vendors) + **Add to Checklists** (staff "Day-Of Vendor Coordination" - staff-facing instance) · **-7d:** On-Demand Invoice Generator (final 25%) + Send Email to Target (final-details form link) · **-1d:** Send SMS (day-before note - Twilio plan gate) · **+1d:** Send Email to Target (thank you) · **+7d:** **Fire Form Cannon(s)** (the review form). Each step is a **Schedule Action Fires** moment; the full Suite is available at every step.
8. **[Review branches]** **TRIGGER: Form Submitted (per answer choice)** - *delighted:* Send Email to Target (testimonial + referral ask; referrals re-enter at link 0) + Add/Remove Tags (`advocate`) · *unhappy:* Email Internal(s) (escalation) + Apply Follow-Up Generator(s) (service recovery) - **Cancel Remaining Follow-Ups** when resolved (open/close pair).
9. **TRIGGER: Generated Project Completed** (on the Generator - covers every event) → **Remove from Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** **[Circle transition]** · Add to Marketing Audience (past-client newsletter) · Email Internal(s) (closeout). **[Annual rebooking]** Trigger Logic daily sweep - IF Today's Date EQUALS "Event Date" **Custom Field Date Each Year, offset -90d** → "Annual Rebooking" Auto-Template (Send Email to Target - start planning this year's; Email Internal(s)). Execution rides the **"Re-Enroll" Auto-Template**: Set Custom Field Value (new date) → **Remove from Schedule → Add to Schedule** → Apply Project Generator - the documented remove/re-add re-enrollment rule; the blueprint never changes, it spawns a fresh correctly-dated Project.

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 4, Proposal Approved) strictly precedes Apply Project Generator (link 6, paid retainer), on different documented triggers.
- **No Circles for Leads** - intake sets Prospect before the first Add to Circle(s); nothing Circle-shaped ever aims at a Lead.
- **No Portal access for Leads** - the invitation rides link 4.
- **Schedules are Prospect/Client-only - the chain's BINDING gate** - "Event Countdown" only ever holds converted Clients; never move link 6 ahead of link 4.
- **Contracts via Document Generator** - the Dynamic Proposal Generator only presents packages; the event contract signs as a Document.
- **No invented triggers** - Form Submitted (#53), Appointment Booked/Completed (#48/#51), Proposal Approved/Rejected (#42-43), Document Fully Signed (Contact) (#44), Invoice Paid (#1), Project Generated (#30), Generated Project Completed (#31), Schedule Action Fires (#52), Trigger Logic (#72) - all documented.
- **Plan gates** - Send SMS (the -1d step) requires Twilio; the chain works email-only without it.

## Configuration notes

- **The date moves?** Set Custom Field Value ("Event Date") re-anchors every Relative-Date Task automatically - but already-running Schedules do NOT self-heal: sent steps won't refire, elapsed steps won't re-time. The reschedule path IS the "Re-Enroll" Auto-Template (remove/re-add reset) - write this into recipient-facing notes; silent non-resending is this chain's classic failure.
- **Milestone invoice amounts are fixed blueprints** - per-budget variable math needs a staff edit before send, or per-package-tier On-Demand Invoice Generators. State it; never promise computed billing.
- **Countdown vs. production separation:** the client-facing Direct Schedule and the Project's internal Tasks both swivel off the same field - client touches live in the Schedule, staff work lives in the Project Template. Don't duplicate one into the other.
- **Vendors are Externals, not CRM Targets** - Email External(s) reaches them with zero Contact records; recipient lists are per-Automation configuration (per-event vendor variation is a staff edit habit, or per-TYPE vendor templates).
- **Dual-face discipline:** the Known-Target face (repeat client) skips the qualification chase but still re-stamps "Event Date" - the Based-On Date must be fresh for every event.
- **Re-enrollment rule (boldface in the build notes):** a Schedule step flags once sent - Remove from Schedule → Add to Schedule per new event, or nothing sends.

## Template Library shortcuts

- **Project Generator + paired Task Template travel together** - the -30/-14/-7/0/+1/+7 Relative-Date skeleton per event type installs, never rebuilds.
- The Kickoff Form design ("form is a type of generator" in the portability sense) - install, re-map the date question.
- The countdown Schedule blueprint (a Schedule is itself a Generator) - pull, re-anchor, re-point the two milestone-invoice steps.
- Proposal layout with package tiers, contract Document Template, review-form design, email/SMS copy set.

## Author hints (for cross-account sharing)

- **Custom Field REQUIRED:** "Event Date" (Contact or Company Public, **date type**) - re-point (a) the form's date question, (b) the Project Generator's Based-On Date, (c) the Direct Schedule's Based-On Date, (d) the annual-rebooking Trigger Logic sweep. The chain's load-bearing hint.
- **Circles expected:** TYPE "Event: Wedding/Corporate/Social"; STEP "New Prospect", "Proposal Sent", "Retainer Due", "In Delivery", "Alumni" (shared ladder plus the "Retainer Due" step).
- **Generators expected:** Dynamic Proposal Generator (packages + Add-ons), Document Generator + Contract Template, On-Demand Invoice Generator ×3 (retainer / -30d / -7d), Project Generator + Task Template per event type, Folder Generator, Checklist Generator (staff day-of).
- **Schedules expected:** "Consult Reminders" (Dynamic), "Proposal Follow-Up", "Contract Reminder", "Event Countdown" - annotate every step's Relative Date + action set, especially the two invoice steps.
- **Auto-Templates expected:** "Send Proposal" (3-click), "Annual Rebooking", "Re-Enroll" (with the remove/re-add rule written into the notes).
- **Email External(s) recipient conventions** - annotate that vendor addresses are per-Automation edits.
- **Staff fields:** Coordinator/Salesperson re-point to recipient planners.


## What stays with a person

- Walkthroughs, date holds, and negotiation.
- Event day operations and vendor coordination.
- Inspecting the space and settling any damage deposit.

## Next

- [Niche chain index](index.md)
