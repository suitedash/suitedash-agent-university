# Niche chain 03: Consulting

- Purpose: A worked example of how to set up SuiteDash for a consulting firm.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the firm actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins; amputate or reorder steps to match it.

A consulting firm sells scoped, high-value engagements ($15k-$50k) to businesses:
the prospective client describes their challenge, a 60-minute discovery session
qualifies them, the engagement closes on a Statement of Work, and delivery runs
through multi-month engagement Phases with milestone payments - ending in a
post-engagement referral motion.

## The niche delta

- **Entry point choice:** Kickoff Form (business challenges) + Booking Form for the
  discovery session - appointment-qualified intake, as in [appointment-led](../generic/generic-02-appointment-led.md)'s
  front half. Qualification is human (the consultant fires the 3-click
  Auto-Template after the call).
- **The close compresses:** this niche closes on the **SOW**, not a proposal deck.
  The Dynamic Proposal Generator is an optional pre-SOW step (engagement options);
  the load-bearing artifact is the SOW via **Document Generator** (merge +
  eSigning). **Stated deviation from shared Circle vocabulary:** the
  sales-artifact step Circle is **"SOW Sent"** rather than "Proposal Sent" - the
  niche's decision artifact is the SOW; keep "Proposal Sent" only if the optional
  proposal step ships.
- **B2B structure:** the client is a **Company** with a **Primary Contact** - the
  money trail is company-to-company, so Invoices, Documents, and the Project assign
  to the Company; stakeholders are additional Contacts. Not yet confirmed: whether Company
  Circle membership passes to Associated Contacts is an open [circles](../../satellites/circles.md) question - 
  design Circles at the Company level until confirmed.
- **TYPE Circles:** engagement-type routing - e.g., "Strategy Engagement",
  "Implementation Support" - each type's Project Generator, deliverable templates,
  and Shared Folders differ.
- **Milestone billing - two documented shapes (decide before building):**
  (a) **per-Phase On-Demand Invoice Generators** - each engagement Phase's milestone
  payment fired by **Phase Completed** (Project Template Phase Automations,
  replicated into every generated Phase); fixed-fee engagements.
  (b) **Accumulating Invoice Generator** - the running tab: items added as work
  happens, rolled into one invoice per cycle; time-and-materials engagements.
  "Timers" / time-tracking is **not a documented mechanism** - the
  Accumulating Generator's "add items as you work" is the documented-adjacent
  pattern; confirm how staff log time before promising timer-driven automation.
- **Based-On Date anchors:** "Engagement Kickoff Date" (Custom Field) anchors the
  Task Template's Relative Dates across the 5 Phases; completion date anchors the
  3-month referral Follow-Up.
- **Compliance notes:** NDAs ride in the client's Shared Folder (Apply Folder
  Generator with NDA Documents); engagement data is confidential - status updates go
  to the Primary Contact, deliverables live behind Circle-permissioned Folders.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Kickoff Form Unknown-Target face brings new Targets in at
   the **Prospect Role** (intake-Role mechanism unpinned - same caveat as
   [service-funnel](../generic/generic-01-service-funnel.md) link 0). Company vs. Contact decided here: B2B → create the
   Company with its Primary Contact.
1. **TRIGGER: Form Submitted** → Send Email to Target (acknowledgment +
   discovery-session booking link) · Email Internal(s) · Set Coordinator (intake) ·
   Add/Remove Tags (service line) · **Add to Circle(s): "New Prospect"** **[Circle
   transition - entry]**.
2. **TRIGGER: Appointment Booked** (discovery session) → **Add to Schedule:
   "Discovery Call Reminders" (Dynamic Schedule)** **[Based-On Date anchor: the
   booking's own date/time, platform-passed, NOT editable]** - -1d reminder.
3. **TRIGGER: Appointment Completed** → **[Decision point - qualified?]** the
   consultant fires the 3-click Auto-Template: **"Qualified - Scope SOW"** → Set
   Salesperson · (optional: **Dynamic Proposal Generator** → "Proposal Sent"
   Circle) · **Generate Document** (the SOW - Document Generator merge + eSigning;
   a contract, NEVER proposal machinery) · **Remove from Circle(s): "New Prospect"
   + Add to Circle(s): "SOW Sent"** · Add to Schedule: "SOW Follow-Up"
   **[self-managing +3/+7/+14 pattern]**. ("Not a Fit" → Remove from Schedule,
   Tags, Marketing Audience.)
4. **TRIGGER: Document Fully Signed (Contact)** → Remove from Schedule: "SOW
   Follow-Up" · **Convert to Client** **[Role transition - REQUIRED before the
   Project exists; if the optional proposal in link 3 ships, the conversion moves to its
   Proposal Approved instead, because a proposal is where conversion is enforced
   ([architect-mindset](../../satellites/architect-mindset.md) §19)]** · **"SOW Sent" → "In Delivery"** · Send Portal Access
   Invitation Email · **On-Demand Invoice Generator** (first milestone /
   mobilization payment).
5. **TRIGGER: Invoice Generator Paid** → **Apply Project Generator** (the
   engagement Project: Assessment → Strategy Development → Implementation Planning
   → Execution Support → Review - Phases whose Task due dates are Relative Dates
   swiveling off the Engagement Kickoff Date) **[Based-On Date anchor: the Custom
   Field]** · Apply Folder Generator (Shared Folder incl. NDA Documents) · **Fire
   Form Cannon(s)** (assessment questionnaire - Update Form, mid-workflow for a
   Known Target) · Send Email to Target (stakeholder-interview booking link) ·
   **Add to Circle(s): engagement TYPE Circle** (already wearing "In Delivery"
   since link 4).
6. **[Delivery - milestone loop]** Project Template Phase Automations carry the
   rhythm: **Phase Completed** → Send Email to Target (phase summary) · **On-Demand
   Invoice Generator** (that Phase's milestone payment - shape a) · **TRIGGER:
   Invoice Generator Paid** → Create Note (milestone settled) → next Phase begins.
   (Shape b: the Accumulating Invoice Generator runs its cycle instead;
   **Accumulating Invoice Paid** marks each settled cycle.)
7. **TRIGGER: Generated Project Completed** (on the Project Generator - covers
   every engagement it spawns) → **Remove from Circle(s): "In Delivery" + Add to
   Circle(s): "Alumni"** · Send Email to Target (wrap + results summary) · **Apply
   Follow-Up Generator(s)** - the 3-month referral check-in **[Based-On Date
   anchor: completion date - a +90d Follow-Up]** · Add to Marketing Audience ·
   Email Internal(s) (closeout).

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 4) precedes
  Apply Project Generator (link 5) on a separate documented trigger.
- **No Circles for Leads / No Portal access for Leads** - link 0 sets Prospect
  first; the invitation rides link 4 (Client).
- **Schedules are Prospect/Client-only surfaces** - "SOW Follow-Up" only holds
  Prospects; nothing here touches a Lead.
- **SOW via Document Generator, never the proposal machinery.**
- **No invented triggers** - no Timer/time-tracking mechanism is documented
  (see the delta); every trigger used is in the inventory.
- **Update Form only mid-workflow** - the assessment questionnaire fires via
  Form Cannon at a Known Target, never as an entry point.

## Configuration notes

- **Decide the milestone-billing shape before building link 6** - per-Phase
  On-Demand Generators (fixed-fee, Phase-Completed-fired) vs. Accumulating (T&M).
  Mixing both in one engagement double-bills.
- **Generator/Template-level configuration:** Document Fully Signed on the SOW
  Contract Template; Phase Automations inside the Project Template; Generated
  Project Completed on the Project Generator.
- **Open/close pairs:** Schedule add/remove at links 3-4; Circle adds at links 1/5
  pair with removes at 4/7; Follow-Ups (link 7) pair with Cancel Remaining
  Follow-Ups when the referral conversation starts.
- **Re-enrollment (returning client, new engagement):** remove/re-add any re-run
  Schedule; stamp a new Engagement Kickoff Date and the Task Template re-anchors.
- **Company-level assignment discipline:** Invoices/Documents/Project to the
  Company; the Primary Contact receives emails and signs - swap in a new Primary
  Contact and the money trail stays with the Company.

## Template Library shortcuts

- **SOW Document Template** (scope/deliverables/payment-schedule blocks); proposal
  layout if the optional proposal ships.
- **The engagement Project Generator + paired Task Template travel together
  through the Library** - the 5-Phase Relative-Date skeleton installs whole.
- Assessment questionnaire form (Form Cannon asset); phase-summary and
  milestone-invoice email copy as Email Templates.

## Author hints (for cross-account sharing)

- **Circles:** "New Prospect", "SOW Sent" (+ optional "Proposal Sent"),
  "In Delivery", "Alumni", plus engagement TYPE Circles.
- **Custom Fields:** "Engagement Kickoff Date" (date type) - the load-bearing
  Based-On Date source.
- **Generators:** Document Generator + SOW Contract Template, On-Demand Invoice
  Generators per milestone (shape a) OR Accumulating Invoice Generator (shape b),
  Project Generator + Task Template (5 Phases), Folder Generator, Follow-Up
  Generator (referral), optional Dynamic Proposal Generator.
- **Schedules:** "Discovery Call Reminders" (Dynamic), "SOW Follow-Up".
- **Structure:** Company + Primary Contact - annotate which assets assign to the
  Company; stakeholders as additional Contacts.
- **Auto-Templates:** "Qualified - Scope SOW", "Not a Fit". Staff fields reference
  roles, not named people.


## What stays with a person

- Judging fit after discovery.
- Scoping, pricing, and writing the statement of work.
- The consulting work itself and approving change orders.

## Next

- [Niche chain index](index.md)
