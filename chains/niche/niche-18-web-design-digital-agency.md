# Niche chain 18: Web Design / Digital Agency

- Purpose: A worked example of how to set up SuiteDash for a web design or digital agency.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the studio actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A studio's
stated process always wins; shorten, reorder, or amputate steps to match it. Fits web
design/development studios selling scoped site builds (fixed packages, deposit-first)
that convert launch clients into monthly hosting/maintenance revenue. The shape: the
standard service funnel through launch, plus two niche additions - per-answer
design-approval checkpoints inside the delivery Project, and a recurring-billing tail
billed to a "Hosting Clients" Circle.

## The niche delta

- **Entry point choice:** the pure **Kickoff Form** (Kickoff Form Variant) carrying
  budget range, timeline, and site type. Budget and site-type answers are the
  qualification surface - **per-answer-choice Automations** on Form Submitted:
  below-minimum budgets route to Add to Marketing Audience (long-term nurture) and
  stop; qualified answers fall through to the proposal machinery. The discovery call
  stays human (the 3-click "Qualified" **Auto-Template** from the Contact's
  Dashboard); a studio that books discovery calls inserts the Booking Form Variant
  upstream ([appointment-led](../generic/generic-02-appointment-led.md) - synonymy: the funnel doesn't care which door).
- **Niche assets:** the site-build **Project Generator** + paired **Task Template**
  with the five build Phases (Discovery & Wireframes → Design Mockups → Development →
  Content Integration → QA & Launch); the 50% deposit **On-Demand Invoice Generator**;
  the monthly **Recurring Invoice Generator** for hosting/maintenance; design-approval
  **Update Forms** delivered mid-workflow by **Fire Form Cannon(s)**; a brand-
  questionnaire Update Form; **Send File Request** for logos/assets.
- **TYPE Circles (what kind of client):** "Basic Site", "Business Site", "E-Commerce"
 - set at intake from the site-type answer; they route package-tier content and the
  correct build Generator. **"Hosting Clients"** - the recurring-revenue type: hosting
  Portal Pages, a hosting Dashboard, and the Circle-billed Recurring Invoice Generator.
- **STEP Circles (where they sit):** the shared ladder reused verbatim - "New
  Prospect" → "Proposal Sent" → "In Delivery" → "Alumni" - plus one
  stated deviation: **"Awaiting Approval"**, held while a design-approval Form is
  outstanding. Reason: stalled approvals are this industry's #1 delivery killer, and a
  step Circle + CRM Filter Block gives staff a live stuck-approvals board.
- **Based-On Date anchors:** "Proposal Follow-Up" / "Contract Reminder" anchor on date
  added (skeleton default); build Tasks anchor on the generation date; the "Approval
  Reminder" Schedule anchors on the date the approval Form was fired.
- **Industry-specific triggers/actions:** **Phase Completed** fires each client
  approval checkpoint (Design Mockups, QA & Launch); Form Submitted **per answer
  choice** is the approval decision mechanism (Approved / Revisions Requested);
  **Recurring Invoice Paid** per cycle confirms the hosting relationship is alive.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Unknown-Target face of the Kickoff Form brings new Targets in
   at the **Prospect Role** - unlocks Circles, Schedules, and the Dynamic Proposal
   Generator (intake-Role mechanism unpinned - see configuration notes). Set the
   intake Coordinator. Known-Target face: a returning client commissioning another
   site skips re-qualification and jumps to link 2.
1. **TRIGGER: Form Submitted** (per-answer-choice Automations configured) → Send Email
   to Target · Email Internal(s) · Set Coordinator · Add/Remove Tags (`source`,
   site-type) · **Add to Circle(s): "New Prospect"** · Apply Follow-Up Generator(s)
   (qualification touches) · Create Note → the prospective client exists in the
   CRM: tagged, circled, owned, followed up. **[Decision point - qualification]** the
   budget answer's per-answer Automations: unqualified → Add to Marketing Audience,
   stop; qualified → fall through. (Human qualification: the Coordinator fires the
   "Qualified" Auto-Template in 3 clicks - same machinery, human trigger finger.)
2. **TRIGGER: (qualified branch)** → Set Salesperson · **Dynamic Proposal Generator**
   fires → a **Direct Proposal** with the Basic / Business / E-Commerce tiers
   (Circle-based tiered content: the site-type TYPE Circle set at intake controls
   which tier block they see) · **Remove from Circle(s): "New Prospect" + Add to
   Circle(s): "Proposal Sent"** · Add to Schedule: "Proposal Follow-Up"
   **[Based-On Date anchor: date added]** · Email Internal(s).
3. **[Self-managing proposal reminder]** - reused verbatim from [service-funnel](../generic/generic-01-service-funnel.md)
   link 3: +3d/+7d/+10d steps, +14d escalation Schedule-swap; Proposal Approved or
   Proposal Rejected removes them from whichever Schedule holds them.
4. **TRIGGER: Proposal Approved** (on the blueprint Proposal) → **Convert to Client**
   **[Role transition - REQUIRED before any Project exists]** · **Remove from
   Circle(s): "Proposal Sent" + Add to Circle(s): "In Delivery"** · Send Portal
   Access Invitation Email · Set Coordinator (handoff: sales → project manager).
5. **TRIGGER: (same stack)** → **Generate Document** (the web development agreement - 
   Document Generator, NEVER the proposal machinery) · Add to Schedule: "Contract
   Reminder" **[Based-On Date anchor: date added]**.
6. **TRIGGER: Document Fully Signed (Contact)** (on the Contract Template) → **Remove
   from Schedule: "Contract Reminder"** · **On-Demand Invoice Generator** fires (the
   50% deposit) → invoice assigned and delivered.
7. **TRIGGER: Invoice Generator Paid** (on the deposit Generator - build once) →
   **Apply Project Generator** (the five-Phase build, Task Template inside, Relative
   Dates swiveling off the generation-date Based-On Date) · **Apply Folder Generator**
   (client file tree) · Fire Form Cannon(s) (brand-questionnaire Update Form) · **Send
   File Request** (logos/assets) · (already wearing "In Delivery" since link 4) · Email
   Internal(s) (kickoff) · Send Email to Target (welcome-to-build).
   **GATE: link 4's conversion is what makes this Project legal.**
8. **[Delivery - the approval checkpoint]** Project Template Phase Automations carry
   mid-flight touches; at Design Mockups and QA & Launch: **TRIGGER: Phase Completed**
   → Fire Form Cannon(s) (the design-approval Update Form) · **Add to Circle(s):
   "Awaiting Approval"** · Add to Schedule: "Approval Reminder" (+3d/+7d nudges - the
   niche's "automated follow-ups for overdue approvals") **[Based-On Date anchor: date
   added]**. **TRIGGER: Form Submitted (per answer choice)** on the approval Form:
   - *Approved* → Remove from Schedule: "Approval Reminder" · **Remove from Circle(s):
     "Awaiting Approval"** · Email Internal(s) (proceed to next Phase).
   - *Revisions Requested* → Remove from Schedule · **Remove from Circle(s):
     "Awaiting Approval"** · Email Internal(s) · Create Note (revision notes on the
     record) · Apply Follow-Up Generator(s) (revision call lands on the calendar).
9. **TRIGGER: Generated Project Completed** (launch, on the Generator) → **Remove from
   Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** · Send Email to Target
   (launch wrap + review ask) · Apply Follow-Up Generator(s) (+30/+60/+90) ·
   **[Decision point - the hosting tail]** the wrap email's Click-to-Trigger button
   (or a staff Auto-Template) offers the care plan: **Dynamic Proposal Generator**
   (hosting/maintenance) → **Proposal Approved** (or **Item Purchased** if sold via
   Checkout Form) → **Add to Circle(s): "Hosting Clients"** [TYPE Circle - hosting
   Dashboard and Pages appear at next login] · **Recurring Invoice Generator**
   assigned (to the client, or to the "Hosting Clients" Circle so one blueprint bills
   every hosting client per cycle). **TRIGGER: Recurring Invoice Paid** → quiet
   receipt / Create Note per cycle.

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 4) strictly
  precedes Apply Project Generator (link 7); the build Project never fires at a
  Prospect.
- **No Circles for Leads / no Portal for Leads** - intake (link 0) sets Prospect
  before the first Add to Circle(s); Portal invitation rides link 4.
- **Schedules are Prospect/Client-only** - "Proposal Follow-Up", "Contract
  Reminder", "Approval Reminder" only ever hold converted-or-Prospect Targets.
- **Contracts via Document Generator** - the agreement is a Document (link 5); the
  Dynamic Proposal Generator only sells.
- **Approval Forms are Update Forms delivered by Fire Form Cannon(s)** - the
  documented mid-workflow data-collection path for Known Targets; a General Form is
  never used as an entry point, and its mid-workflow status is open ([entry-points](../../satellites/entry-points.md)).
- **No invented triggers** - every anchor (Form Submitted per-answer, Proposal
  Approved/Rejected, Document Fully Signed (Contact), Invoice Generator Paid, Phase
  Completed, Generated Project Completed, Item Purchased, Recurring Invoice Paid) is
  in the documented inventory.

## Configuration notes

- **Intake-Role mechanism caveat:** as in [service-funnel](../generic/generic-01-service-funnel.md) - no ladder rung is
  mandatory (documented), but the exact form-intake Role setting isn't pinned down;
  the fallback is an intake stack that converts early.
- **Build the checkpoint at Template level:** Phase Completed configured inside the
  Project Template replicates into every generated Phase - the approval machinery
  ships with every build, no per-client wiring.
- **Open/close pairs:** every "Approval Reminder" Add to Schedule has its Remove on
  EITHER answer branch - a client is never nagged after responding; every "Awaiting
  Approval" add names its removal on both branches.
- **Circle billing coupling (documented):** assigning the Recurring Invoice Generator
  to the "Hosting Clients" Circle means Remove from Circle(s) also stops future
  billing cycles - one action closing two loops; verify the coupling is intended.
- **Re-enrollment rule:** a client entering a second approval round needs the
  remove/re-add pair on "Approval Reminder" - sent steps never refire otherwise.

## Template Library shortcuts

- Kickoff Form design and the tiered Proposal layout from the Library.
- **The build Project Generator + Task Template travel together** - the five-Phase
  skeleton with wired approval checkpoints installs instead of rebuilding.
- Approval Update Form and brand-questionnaire Update Form designs; reminder and
  care-plan email copy from Email Templates.

## Author hints (for cross-account sharing)

- **Circles expected:** "New Prospect", "Proposal Sent",
  "In Delivery", "Alumni", plus "Awaiting Approval" (STEP) and "Basic Site" /
  "Business Site" / "E-Commerce" / "Hosting Clients" (TYPE).
- **Generators expected:** Dynamic Proposal Generator (3 tiers, Circle-tiered
  content), Document Generator + Contract Template, On-Demand Invoice Generator
  (deposit), Project Generator + Task Template (5 Phases with approval checkpoints),
  Folder Generator, Recurring Invoice Generator (hosting), Follow-Up Generator(s).
- **Schedules expected:** "Proposal Follow-Up", "Proposal Escalation", "Contract
  Reminder", "Approval Reminder" (+3d/+7d).
- **Forms expected:** brand-questionnaire Update Form, design-approval Update Form - 
  annotate which answer choices carry which branch Automations.
- **Staff fields:** Coordinator/Salesperson re-point to recipient staff.


## What stays with a person

- Discovery calls and qualification.
- Design, development, and content work.
- Judging revision requests.

## Next

- [Niche chain index](index.md)
- Related: [niche chain 23, Graphic Design](niche-23-graphic-design.md)
