# Niche chain 30: Interior Design

- Purpose: A worked example of how to set up SuiteDash for an interior design studio, from the architect library. This niche is not one of the 29 signup niches.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [date-anchored-event](../generic/generic-06-date-anchored-event.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A studio's
stated process always wins; shorten, reorder, or amputate steps to match it. Fits
interior designers running long Phase-based engagements (concept → procurement →
install) with design-presentation approvals, milestone billing, and a procurement
"running tab" of furniture/materials that rolls up into periodic invoices. The shape:
the service funnel through the retainer, a Phase-based design Project, an
Accumulating Invoice Generator for procurement, and the date-anchored skeleton
wrapped around ONE future date - install day.

## The niche delta

- **Entry point choice:** the pure **Kickoff Form** (the pure Kickoff Form Variant - 
  photos of the space, style preferences, dimensions, budget) with
  **per-answer-choice** budget qualification - 
  plus the niche's paid-consult nuance: a Booking Form Variant (or staff-booked
  Appointment) whose **Appointment Booked** trigger fires an **On-Demand Invoice
  Generator** for the $250 consultation (credited against the Project fee later - 
  the credit is a line-item decision, not an automation problem).
- **Niche assets:** the design **Project Generator** + paired **Task Template** with
  the six Phases (Concept Development → Space Planning → Material & Furniture
  Selection → Procurement → Installation → Final Styling); the 50% retainer
  **On-Demand Invoice Generator**; the **Accumulating Invoice Generator** - the
  procurement running tab: items added as purchasing happens, rolled into ONE
  Invoice when its cycle fires, **resetting itself empty** to accumulate again;
  design-presentation approval **Update Forms** via **Fire Form Cannon(s)**; the
  "Install Date" Custom Field (date type).
- **TYPE Circles (what kind of client):** "Concept Package", "Full Design",
  "Turnkey" - the engagement tier, set from the package answer/proposal; they route
  tier Portal content and the correct proposal/build blueprints.
- **STEP Circles (where they sit):** the shared ladder reused verbatim - "New
  Prospect" → "Proposal Sent" → "In Delivery" → "Alumni" - plus
  **"Awaiting Approval"** (same deviation as [web-design-agency](niche-18-web-design-digital-agency.md), kept identical
  for cross-niche vocabulary: a design-presentation approval is outstanding, and the
  staff CRM Filter Block board shows it).
- **Based-On Date anchors:** design-Phase Tasks anchor on the **generation date**
  (install day is unknowable at kickoff - date-of-generation is the documented
  alternate source); the client-facing **"Install Countdown" Direct Schedule**
  anchors on the **"Install Date" Custom Field value**, stamped later when install is
  scheduled; "Proposal Follow-Up" / "Contract Reminder" anchor on date added.
- **Industry-specific triggers/actions:** **Phase Completed** fires BOTH the
  milestone-billing stack and the presentation-approval checkpoint;
  **Accumulating Invoice Generated / Paid** carry procurement billing; **Set Custom
  Field Value** stamps install day; Form Submitted **per answer choice** runs the
  approve/revise decision.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Unknown-Target face of the Kickoff Form brings new Targets in
   at the **Prospect Role** (intake-Role mechanism unpinned - see configuration
   notes). Set the intake Coordinator. Known-Target face: a past client starting a
   new room skips re-qualification.
1. **TRIGGER: Form Submitted** (per-answer configured) → Send Email to Target · Email
   Internal(s) · Set Coordinator · Add/Remove Tags (style, budget band) · **Add to
   Circle(s): "New Prospect"** · Create Note (photos/preferences on the record) →
   the prospective client exists in the CRM with their space documented.
   **[Decision point - budget qualification]** per-answer: below-minimum → Add to
   Marketing Audience, stop; qualified → the consult booking (link 1a).
1a. **TRIGGER: Appointment Booked** (the paid consult) → **On-Demand Invoice
   Generator** fires the $250 consult invoice · Add to Schedule: "Appointment
   Reminders" (Dynamic Schedule - booking-passed BoD). Consult happens →
   **Appointment Completed** → the 3-click "Qualified - Send Proposal" Auto-Template.
2. **TRIGGER: (qualified branch)** → Set Salesperson · **Dynamic Proposal Generator**
   → a **Direct Proposal** with scope + fee structure (Concept / Full Design /
   Turnkey tiers, Circle-tiered content) · **Remove from Circle(s): "New Prospect" +
   Add to Circle(s): "Proposal Sent"** · Add to Schedule: "Proposal Follow-Up"
   **[Based-On Date anchor: date added]** - self-managing per [service-funnel](../generic/generic-01-service-funnel.md)
   link 3.
3. **TRIGGER: Proposal Approved** → **Convert to Client** **[Role transition - 
   REQUIRED before any Project exists]** · **Remove from Circle(s): "Proposal Sent"
   + Add to Circle(s): "In Delivery" + the package TYPE Circle** · Send Portal
   Access Invitation Email · Set Coordinator (sales → lead designer) · **Generate
   Document** (the design agreement - Document Generator, never the proposal
   machinery) · Add to Schedule: "Contract Reminder".
4. **TRIGGER: Document Fully Signed (Contact)** → Remove from Schedule: "Contract
   Reminder" · **On-Demand Invoice Generator** fires (the 50% retainer).
5. **TRIGGER: Invoice Generator Paid** (retainer confirmed) → **Apply Project
   Generator** - the six-Phase design Project materializes, Tasks dated by Relative
   Dates off the generation-date Based-On Date **[Based-On Date anchor #1]** ·
   **Apply Folder Generator** (inspiration boards, measurements) · Fire Form
   Cannon(s) (lifestyle & preferences Update Form) · **Send File Request** (space
   photos/measurements) · (already wearing "In Delivery" since link 3) · Send Email to Target
   (welcome-to-design). **GATE: link 3's conversion makes this Project legal.**
6. **[Design-phase approvals + milestone billing]** at each presentation Phase
   (Concept Development, Material & Furniture Selection): **TRIGGER: Phase
   Completed** → Fire Form Cannon(s) (the design-presentation approval Update Form)
   · **Add to Circle(s): "Awaiting Approval"** · Add to Schedule: "Approval
   Reminder" (+3d/+7d) **[Based-On Date anchor: date added]** · **On-Demand Invoice
   Generator** fires the Phase milestone invoice. **TRIGGER: Form Submitted (per
   answer choice):** *Approved* → Remove from Schedule · **Remove from Circle(s):
   "Awaiting Approval"** · Email Internal(s) (proceed); *Revisions Requested* →
   Remove from Schedule · **Remove from Circle(s): "Awaiting Approval"** · Email
   Internal(s) · Create Note (revision direction) · Apply Follow-Up Generator(s).
7. **[Procurement - the running tab]** purchasing begins → the **Accumulating
   Invoice Generator** assigned to the client collects every furniture/materials
   item as it's bought; each cycle it rolls the tab into ONE Invoice and resets
   empty. **TRIGGER: Accumulating Invoice Generated** → Send Email to Target (the
   procurement statement is ready); **TRIGGER: Accumulating Invoice Paid** →
   receipt / Create Note. The client sees one clean invoice per cycle instead of
   forty receipts.
8. **[Install day - the date-anchored graft]** when install is scheduled, staff fires
   the "Install Scheduled" Auto-Template: **Set Custom Field Value** (stamp "Install
   Date") **[Based-On Date anchor #2 - Custom Field date → Direct Schedule]** · **Add
   to Schedule: "Install Countdown"** (-7d "what install week looks like", -1d
   final confirmation, +1d thank-you) · **Apply Task Template** (install-prep Tasks
   into the EXISTING Project - receiving/warehouse check, access coordination; 
   the Based-On Date behavior of Apply Task Template into an already-generated
   Project is not yet confirmed - the Direct Schedule carries every dated CLIENT touch
   regardless, so the client experience never depends on the unpinned half).
9. **TRIGGER: Generated Project Completed** (Final Styling done) → **Remove from
   Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** · Send Email to Target
   (reveal wrap + review ask) · Apply Follow-Up Generator(s) (+30 photography
   scheduling, +60 testimonial, +90 referral ask) · Add to Marketing Audience
   (next-room Drip - the chain re-feeds itself at link 0's Known-Target face).

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 3) strictly
  precedes Apply Project Generator (link 5); the paid consult produces only an
  Invoice, never a Project.
- **No Circles for Leads / no Portal for Leads** - intake at Prospect (link 0);
  Portal invitation rides link 3.
- **Schedules are Prospect/Client-only - the binding gate** - "Install Countdown"
  is added at link 8, deep inside the converted-Client half of the chain.
- **Contracts via Document Generator** - the design agreement is a Document.
- **Approval Forms are Update Forms via Fire Form Cannon(s)** - documented
  mid-workflow collection for Known Targets; no General Form anywhere.
- **No invented triggers** - Appointment Booked/Completed, Form Submitted
  per-answer, Proposal Approved, Document Fully Signed (Contact), Invoice Generator
  Paid, Phase Completed, Accumulating Invoice Generated/Paid, Generated Project
  Completed - all documented.

## Configuration notes

- **Intake-Role mechanism caveat:** as in the skeletons - confirm the form-intake
  Role setting before building link 0 verbatim; fallback is early conversion.
- **Two anchors, two sources - by design:** design Phases anchor on generation date
  (no future date exists yet); install-week client touches anchor on the "Install
  Date" Custom Field. This is the documented discipline of picking the Based-On Date
  source that matches what you know when.
- **The Accumulating Generator resets empty after each roll-up (documented nuance)** - 
  cycle length (weekly vs monthly) is a cash-flow decision; statements read cleanly
  either way because the tab never carries over.
- **Re-anchoring an install date:** Set Custom Field Value re-stamps the field and
  the Task structure re-anchors - but the "Install Countdown" Schedule does NOT
  self-heal; the reschedule path is the same remove/re-add pair (bake it into the
  "Install Scheduled" Auto-Template).
- **Open/close pairs:** every "Awaiting Approval" add names its removal on BOTH
  answer branches; every Add to Schedule names its Remove.

## Template Library shortcuts

- **The design Project Generator + Task Template travel together** - the six-Phase
  skeleton with wired approval checkpoints installs instead of rebuilding.
- Kickoff Form, tiered Proposal, and design-agreement starting layouts.
- Lifestyle-questionnaire and presentation-approval Update Form designs; reminder
  and milestone email copy from Email Templates.

## Author hints (for cross-account sharing)

- **Custom Field REQUIRED:** "Install Date" - Contact Public Custom Field, **date
  type**; recipients re-point the Direct Schedule's Based-On Date and the "Install
  Scheduled" Auto-Template at it.
- **Circles expected:** "New Prospect", "Proposal Sent",
  "In Delivery", "Alumni" + "Awaiting Approval" (STEP) + "Concept Package" /
  "Full Design" / "Turnkey" (TYPE).
- **Generators expected:** Dynamic Proposal Generator (tiered), Document Generator +
  Contract Template, On-Demand Invoice Generator ×2 (retainer, milestones) + 1
  (consult), Accumulating Invoice Generator (procurement tab - annotate its cycle),
  Project Generator + Task Template, install-prep Task Template, Folder Generator,
  Follow-Up Generator(s).
- **Schedules expected:** "Proposal Follow-Up", "Contract Reminder", "Approval
  Reminder", "Install Countdown" (-7/-1/+1), "Appointment Reminders" (Dynamic).
- **Auto-Templates expected:** "Qualified - Send Proposal", "Install Scheduled"
  (Set Custom Field Value → Add to Schedule → Apply Task Template).
- **Staff fields:** Coordinator/Salesperson re-point to recipient staff.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
