# Generic chain 01: Service Funnel

- Purpose: A worked example of a service business that takes an inquiry, sends a proposal, signs an agreement, invoices, delivers a Project, and follows up.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

The classic service-business arc: a prospective client raises their hand (website,
email link, referral), gets qualified, receives a proposal, signs an agreement, pays,
and moves into delivery - with no staff touch between steps. Fits agencies,
consultants, freelancers, coaches, any business selling scoped services. The door is
interchangeable (synonymy principle): Staff Submit for phone/walk-ins, Import with an
Auto-Template applied inside the import wizard, or API/Zapier entry all land in the
same funnel. **Like every chain, this is a best-practice example - gravity, not
rails.** A customer's stated process always wins; shorten, reorder, or amputate
steps to match it (no contract step? drop link 5-6; qualification is human? use the
3-click Auto-Template variant in link 1).

## The daisy chain

0. **[Intake decision - before anything fires]** Configure the Kickoff Form
   Variant's Unknown-Target face to bring new Targets in at the **Prospect Role** - 
   no rule says a Target must climb every rung ([crm-model](../../satellites/crm-model.md)). This one decision
   unlocks everything downstream: Circle membership, Schedules, and the Dynamic
   Proposal Generator are all Prospect-and-up surfaces. Assign the intake Coordinator
   here. (The Known-Target face is separately configured - a returning Contact skips
   qualification and jumps to link 2.)

1. **TRIGGER: Form Submitted** (the Kickoff Form Variant; per-answer-choice
   Automations configured) → Send Email to Target (instant acknowledgment) · Email
   Internal(s) (new-inquiry alert) · Set Coordinator (the intake owner) · Add/Remove
   Tags (`source`, service line) · **Add to Circle(s): "New Prospect"**
   **[Circle transition - entry]** · Apply Follow-Up Generator(s) (the qualification
   touch series lands on the calendar) · Create Note (form answers on the record)
   → the prospective client exists in the CRM: tagged, circled, owned, followed up.
   **[Decision point - qualification]** The qualifying question(s) carry
   per-answer-choice Automations: unqualified answers fire Add to Marketing Audience
   (long-term nurture) and stop - no proposal machinery engages. Qualified answers
   fall through to link 2. (Human qualification instead? The Coordinator runs the
   Follow-Up, decides by phone, then fires the "Qualified" Auto-Template in 3 clicks
   from the Contact's Dashboard - same machinery, human trigger finger.)

2. **TRIGGER: (same Form Submitted, qualified branch - or the staff "Qualified"
   Auto-Template)** → Set Salesperson (deal owner) · **Dynamic Proposal Generator**
   fires → a **Direct Proposal** materializes, assigned to the Target, tiered content
   visible by Circle · **Remove from Circle(s): "New Prospect" + Add to Circle(s):
   "Proposal Sent"** **[Circle transition - Dashboard-swap carries their Portal home
   from welcome content to proposal content]** · Add to Schedule:
   "Proposal Follow-Up" **[Based-On Date anchor: date added to the Schedule]** ·
   Email Internal(s) (proposal out the door) → proposal delivered; the reminder
   clock starts.

3. **[Self-managing reminder - unsigned proposal]** The "Proposal Follow-Up"
   Schedule hangs steps on Relative Dates swiveling off the Based-On Date: **+3d**
   Send Email to Target (nudge) · **+7d** Send Email to Target (value-add) · **+10d**
   Email Internal(s) (Salesperson call prompt) · **+14d escalation step** → **Remove
   from Schedule: "Proposal Follow-Up" + Add to Schedule: "Proposal Escalation"**
   (tighter cadence, more direct copy) + Email Internal(s). The completion half:
   **TRIGGER: Proposal Approved** → Remove from Schedule (whichever reminder Schedule
   holds them) → silence on success. **TRIGGER: Proposal Rejected** → Remove from
   Schedule · Email Internal(s) · Add/Remove Tags (`lost`) · Add to Marketing
   Audience (long-game nurture). The structure manages itself: escalate if they
   don't act, stop the moment they do.

4. **TRIGGER: Proposal Approved** (configured once on the blueprint Proposal the
   Dynamic Proposal Generator references - the build-once surface) → **Convert to
   Client** **[Role transition - Prospect → Client; REQUIRED before any Project
   exists]** · **Remove from Circle(s): "Proposal Sent" + Add to Circle(s): "In
   Delivery"** **[Circle transition - Dashboard-swap to the client experience; a new
   Client goes straight into "In Delivery", with no in-between "client" rung]** ·
   Send Portal Access Invitation Email (skip if already granted - Prospects may hold
   Portal access from the sales step) · Set Coordinator (handoff: sales → delivery
   specialist - the staged-Coordinator pattern) → the prospective client is now a
   Client with the client-facing experience live.

5. **TRIGGER: (same Proposal Approved stack)** → **Generate Document** (the Document
   Generator merges the Target's live data into the contract/Service Agreement - 
   contracts ride the Document Generator, NEVER the proposal machinery) · Add to
   Schedule: "Contract Reminder" **[Based-On Date anchor: date added]** → agreement
   out for eSigning; the same self-managing shape as link 3 now guards the unsigned
   contract.

6. **TRIGGER: Document Fully Signed (Contact)** (configured on the Contract Template
 - covers every Document it spawns) → **Remove from Schedule: "Contract
   Reminder"** (reminders die on completion) · **On-Demand Invoice Generator** fires
   (deposit or full invoice) → invoice assigned and delivered.

7. **TRIGGER: Invoice Paid** - or **Invoice Generator Paid** at the Generator level
   so every child invoice inherits it **[build-once preference]** → **Apply Project
   Generator** (paired Task Template rides inside: Phases/Tasks with due dates as
   Relative Dates swiveling off the Based-On Date = generation date)
   **[Based-On Date anchor]** → the delivery Project materializes, fully tasked ·
   Apply Folder Generator (their file structure) · (already wearing "In Delivery"
   since link 4) · Email Internal(s) (kickoff) · Send Email to
   Target (welcome-to-delivery). **GATE: this link is exactly why link 4 converted
   first - a Project cannot exist for a Prospect.**

8. **[Delivery - mid-flight]** Project Template Phase Automations / Task Automations
   (configured inside the Project Template, replicated into every generated
   Phase/Task) carry step touches: **Phase Completed** → Send Email to Target
   (progress note); **Task Completed** → internal nudges. No new wiring per client - 
   the Template replicates it.

9. **TRIGGER: Generated Project Completed** (on the Project Generator - one
   configuration covers every Project it ever spawns) → **Remove from Circle(s):
   "In Delivery" + Add to Circle(s): "Alumni"** **[Circle transition - experience
   reverts to post-engagement content]** · Send Email to Target (wrap + review ask)
   · Apply Follow-Up Generator(s) (retention touches at +30/+60/+90) · Add to
   Marketing Audience (client newsletter / upsell Drip) · Email Internal(s)
   (closeout) → delivery ends; retention begins. Recurring-revenue variant: assign a
   **Recurring Invoice Generator** at link 6 instead of one-time billing, with
   **Recurring Invoice Paid** per cycle feeding continued delivery.

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 4) always
  precedes Apply Project Generator (link 7), and they ride different triggers, so
  ordering is guaranteed. The chain never proposes a Project for a Prospect;
  conversion is a first-class link, not an afterthought.
- **No Circles for Leads** - intake (link 0) sets the Prospect Role before the
  first Add to Circle(s) fires; no Circle transition is ever aimed at a Lead. (If a
  business insists on Lead-level intake, every Add to Circle(s), Add to Schedule,
  and the Dynamic Proposal Generator step must wait for conversion - redesign link 0
  accordingly.)
- **No Portal access for Leads** - Send Portal Access Invitation Email appears
  only at link 4 (Client), or optionally during the Prospect sales step - never at
  Lead.
- **Schedules are Prospect/Client-only surfaces** - "Proposal Follow-Up" and
  "Contract Reminder" only ever hold Targets already past Lead, per link 0.
- **Contracts via Document Generator, never the proposal machinery** - link 5
  uses Generate Document; the Dynamic Proposal Generator produces only the sales
  presentation (link 2).
- **Plan gates** - if qualified/unqualified is surfaced as Portal buttons
  (Click-to-Trigger), new Menu Items require Thrive/Pinnacle; flag it or keep
  decisions on per-answer form triggers (no plan dependency).
- **No invented triggers** - Contact Created / Role Changed are NOT in the
  documented trigger inventory; every link above anchors on a documented Automation
  Opportunity.

## Configuration notes

- **Intake-Role mechanism caveat:** the documentation covers that no ladder rung is
  mandatory ([crm-model](../../satellites/crm-model.md)) and that Convert to Client is the automation lever for
  the Prospect → Client step - but the exact form-intake Role setting is not yet
  pinned down. Confirm the mechanism before building link 0 verbatim; the fallback
  is an intake stack that converts early.
- **Generator/Template-level over instance-level:** configure Proposal Approved on
  the referenced blueprint Proposal, Document Fully Signed (Contact) on the Contract
  Template, and Generated Project Completed on the Project Generator - build once,
  run for every child.
- **Re-enrollment rule (Schedules):** a Schedule step flags once sent - to run a
  Target through "Proposal Follow-Up" a second time (new proposal next year),
  **remove and re-add** them; sends don't refire otherwise.
- **Auto-Template application is additive and degrades gracefully:** layering a
  saved Auto-Template into a Configure Automations modal never overwrites what's
  there; actions unavailable in that trigger context simply don't load. The staff
  "Qualified" template is therefore safe to reuse across surfaces.
- **Open/close pairs:** every Add to Schedule has its Remove from Schedule (links 3,
  5, 6); every Add to Circle(s) pairs with a Remove from Circle(s) at the next
  step. Enter and exit - both halves, always.
- **Dashboard-swap mechanics:** step Dashboards are Circle-assigned ("Proposal
  Sent" Circle → proposal Dashboard, etc.). Priority logic - individual >
  Circle/Team > Role > Fallback - means no Role assignment overrides the Circle
  Dashboards, and the Fallback catches anyone between wristbands.
- **Portal as a sales tool (optional):** Prospects may hold Portal access - grant it
  at "Proposal Sent" to put case studies behind login; the invitation then rides
  link 2 instead of link 4.
- **Coordinator vs. Salesperson:** both are automation-settable fields; the
  canonical split is Salesperson owns the deal (link 2), Coordinator owns the
  relationship (link 4 handoff).
- **Dual-face forms:** the Kickoff Form Variant's Known-Target face should skip
  qualification and jump straight to the proposal branch - returning Contacts don't
  re-qualify.

## Template Library shortcuts

- Pull the **Kickoff Form** design and the **Proposal** layout from the Library
  instead of styling from zero.
- **Project Generators travel through the Library - and Task Templates move with
  them.** A proven delivery Project Generator is an install, not a rebuild.
- Portal Page / Dashboard templates give the "Proposal Sent" and "In Delivery"
  experiences a designed starting point.
- Reminder email copy (the +3/+7/+14 set) starts from Email Templates, not blank
  bodies.

## Author hints (for cross-account sharing)

- **Circles expected:** "New Prospect", "Proposal Sent",
  "In Delivery", "Alumni" - recipient creates these and reconnects each
  Add/Remove action.
- **Generators expected:** Dynamic Proposal Generator (blueprint + tiers), Document
  Generator + Contract Template (the agreement), On-Demand Invoice Generator
  (deposit), Project Generator + paired Task Template (delivery).
- **Schedules expected:** "Proposal Follow-Up" (+3/+7/+10/+14 Relative Date steps),
  "Proposal Escalation", "Contract Reminder".
- **Custom Fields expected:** none required - qualification answers ride the form
  itself (per-answer triggers), not stored fields.
- **Staff fields:** Coordinator and Salesperson assignments reference roles, not
  named people - recipients re-point to their own staff.
- **Dashboards:** one per step Circle, named to match; note the priority-logic
  dependency.

## Next

- [Chain index](../index.md)
- [The architect mindset](../../satellites/architect-mindset.md)
- [Generic chain 02, Appointment-Led](generic-02-appointment-led.md)
