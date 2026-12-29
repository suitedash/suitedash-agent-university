# Generic chain 02: Appointment-Led

- Purpose: A worked example of a business that sells through a booked call, with reminders timed around the appointment and a post-call path into proposal and delivery.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

For businesses whose sales motion runs through a call: agencies doing discovery
calls, coaches booking breakthrough sessions, consultants offering a first consult,
any firm that closes on a conversation. The prospective client self-schedules, the
platform runs the reminder sequence around the appointment's own date, the call
happens, and the post-call path converges into the standard proposal → contract →
delivery funnel. **Gravity, not rails** - a business that goes straight from call to
invoice amputates the proposal links; one with a two-call process duplicates the
appointment block; one that qualifies before allowing booking adds the Quiz Form
Variant upstream.

## The daisy chain

0. **[Intake decision]** The Booking Form is a Kickoff Form Variant - appointment
   booking + the shared Kickoff machinery in one submission, separately configurable
   for Unknown vs. Known Targets. Unknown-Target face: bring new Targets in at the
   **Prospect Role** - Circle membership and Schedules are Prospect-and-up surfaces,
   and the reminder architecture below depends on both. Set the intake Coordinator
   here. Known-Target face: an existing Contact booking a new call skips intake and
   simply hangs a new appointment on their record - no re-onboarding.

1. **TRIGGER: Appointment Booked** (on the Appointment Generator - every booking it
   spawns inherits the configuration) → Send Email to Target (booking confirmation)
   · Email Internal(s) (new-call alert) · **Add to Circle(s): "Call Scheduled"**
   **[Circle transition - entry]** · **Add to Schedule: "Appointment Reminders"
   (Dynamic Schedule)** **[Based-On Date anchor: the platform passes the
   appointment's own date/time as the Based-On Date, per Target - BoD and Time Zone
   are dynamically applied and NOT editable]** → the prospective client is
   confirmed, circled, and pinned to a countdown anchored to THEIR booking.

2. **[The Dynamic Schedule does the reminding]** Steps hang on Relative Dates
   swiveling off the appointment's Based-On Date - negative before, positive after:
   - **-14d:** Send Email to Target (prep material / what to expect)
   - **-7d:** Send Email to Target (agenda + pre-work; optionally Fire Form
     Cannon(s) - deliver an Update Form, the mid-workflow data-collection form for
     Known Targets, to collect pre-call answers)
   - **-1d:** Send Email to Target + Send SMS (final reminder - the no-show killer)
   - **+1d:** Send Email to Target (thank-you + recap + the next step)

   Each step can carry the full Automation Suite, and **Schedule Action Fires** is
   itself a trigger if further chaining is needed at any step.

3. **[Canceled / Rescheduled - both halves handled]**
   - **TRIGGER: Appointment Canceled** → **Remove from Schedule: "Appointment
     Reminders"** (the countdown must die with the booking - reminders for a
     canceled call are the worst look in the platform) · Add to Schedule:
     "Rebooking Nurture" **[Based-On Date anchor: date added]** (a gentle re-book
     sequence) · Send Email to Target (rebooking link) · Email Internal(s).
   - **TRIGGER: Appointment Rescheduled** → **Remove from Schedule + Add to
     Schedule: "Appointment Reminders"** - the documented remove/re-add pair: sent
     Schedule steps flag and never refire, and the new booking is a new instance;
     Not yet confirmed: re-adding is EXPECTED to re-anchor every Relative Date off the new
     date/time the platform now passes - the documentation covers the send-flag reset,
     but BoD re-capture on reschedule awaits Mike's confirmation ([automation-model](../../satellites/automation-model.md)) · Send Email to Target (new-time confirmation).

4. **TRIGGER: Appointment Completed** (staff marks the call done) → Email
   Internal(s) (log the outcome) · Create Note (call summary) · **Remove from
   Circle(s): "Call Scheduled"** → ready for the post-call decision.
   **[Decision point - qualified?]** Human judgment, machine execution - the
   canonical 3-click pattern: the call owner hangs up, opens the Contact's
   Dashboard, "Trigger Automations Template", picks the Auto-Template:
   - **"Qualified - Send Proposal"** → Set Salesperson · **Dynamic Proposal
     Generator** (a Direct Proposal assigned on the fly) · **Add to Circle(s):
     "Proposal Sent"** **[Circle transition]** · Add to Schedule: "Proposal
     Follow-Up" **[Based-On Date anchor: date added - the self-managing reminder
     pattern, identical in shape to [service-funnel](generic-01-service-funnel.md) link 3: Relative Date nudge
     steps, escalation Schedule-swap, Proposal Approved removes them]**
   - **"Qualified - Straight to Contract"** (high-intent, small engagements) →
     **Convert to Client** **[Role transition - before any Project exists]** ·
     **Generate Document** (agreement out for eSigning - Document Generator, never
     the proposal machinery) · Add to Schedule: "Contract Reminder"
   - **"Not a Fit"** → Remove from Schedule: "Appointment Reminders" / "Rebooking
     Nurture" (whichever holds them) · Add/Remove Tags (`not-a-fit`) · Add to
     Marketing Audience (nurture Drip) · Email Internal(s)

   (Alternative decision surfaces: per-answer-choice Automations on a post-call
   Form, or Click-to-Trigger buttons - same machinery, different trigger finger.)

5. **[Convergence]** From here the chain IS the service funnel - reuse its links
   verbatim: **Proposal Approved** → Remove from Schedule + Convert to Client
   **[Role transition]** + Circle swap + Generate Document → **Document Fully
   Signed (Contact)** → On-Demand Invoice Generator → **Invoice Paid** → **Apply
   Project Generator** (Task Template inside, Relative Dates off the
   generation-date Based-On Date) → delivery via Project Template Phase/Task
   Automations → **Generated Project Completed** → "Alumni" Circle + retention
   Follow-Ups. (See [service-funnel](generic-01-service-funnel.md) links 4-9 - the synonymy principle: the
   workflow doesn't care which door the prospective client used.)

## Gates & constraints checklist

- **No Projects before the Client Role** - every Project Generator sits
  downstream of Convert to Client (the straight-to-contract branch in link 4, or
  the service-funnel Proposal Approved stack via link 5). The call itself creates
  nothing project-shaped.
- **No Circles for Leads** - intake (link 0) brings the prospective client in at
  the Prospect Role before "Call Scheduled" membership is ever added. If a business
  insists on Lead intake, every Add to Circle(s) and Add to Schedule in this chain
  must hold until conversion.
- **No Portal access for Leads** - the entire pre-call journey runs on
  email/SMS/non-logged-in surfaces; no Portal invitation appears before conversion
  (Prospects MAY receive one, but this chain doesn't need it - friction removal).
- **Schedules are Prospect/Client-only surfaces** - the Dynamic Schedule and both
  reminder Schedules only ever hold Prospect-or-higher Targets, per link 0.
- **Contracts via Document Generator** - the straight-to-contract branch uses
  Generate Document; the Dynamic Proposal Generator is only the sales-presentation
  path.
- **Appointment bookings stay linked to their Generator** - availability/settings
  changes propagate; the canceled/rescheduled triggers are the documented handling
  points, not polling.
- **No invented triggers** - every anchor (Appointment Booked / Rescheduled /
  Canceled / Completed, Schedule Action Fires, the downstream funnel triggers) is
  in the documented inventory.

## Configuration notes

- **The Dynamic Schedule is the mechanism of record for appointment-relative
  timing:** its Based-On Date is assigned from the scheduled item - the platform
  passes each booking's date/time per Target, and BoD + Time Zone are NOT editable.
  Don't fake this with a Direct Schedule on a Custom Field; the Dynamic Schedule
  exists precisely for this.
- **Reschedule re-anchor caveat:** the documentation does not yet state whether a
  reschedule auto-re-anchors a held Schedule instance - the remove/re-add pair
  (link 3) is the documented-certain way to force it.
- **Remove/re-add is the re-enrollment rule everywhere:** reschedule, re-book after
  cancel, second call next quarter - each new instance needs the pair.
- **Negative Relative Dates are the whole point:** -14/-7/-1 swiveling off a future
  Based-On Date is the canonical wedding-date pattern; the appointment supplies the
  anchor.
- **Intake-Role mechanism caveat:** as in [service-funnel](generic-01-service-funnel.md) - no ladder rung is
  mandatory (documented), but the exact form-intake Role setting isn't pinned down;
  confirm before building link 0 verbatim.
- **Auto-Template application is additive + degrades gracefully:** the post-call
  templates can bundle actions unavailable in some trigger contexts; only the
  available ones load - safe to fire the same templates from the Dashboard, bulk
  grids, or Circle headers (batch-disposition a day's calls from CRM → Circles
  three-dot menu).
- **Dashboard-swap for the call step:** "Call Scheduled" Circle → a Dashboard with
  booking details and prep links; priority logic (individual > Circle/Team > Role >
  Fallback) keeps Role assignments from overriding it.
- **Menu plan gate:** if the post-call decision is built as staff-side Menu Items,
  new Menu Items need Thrive/Pinnacle - otherwise keep the decision on
  Auto-Templates fired from the Dashboard (no plan dependency).

## Template Library shortcuts

- Booking Form design + confirmation/reminder email copy from the Library rather
  than from scratch (the -14/-7/-1 set).
- The **Project Generator (with its Task Template riding along)** for the delivery
  half - install, re-point, done.
- Proposal + agreement starting layouts for the post-call Auto-Templates.
- Update Form design for the -7d pre-call questionnaire.

## Author hints (for cross-account sharing)

- **Appointment Generator expected:** the bookable Appointment Type (duration,
  availability, staff assignment, meeting provider) with Automations configured at
  Generator level.
- **Dynamic Schedule expected:** "Appointment Reminders" with Relative Date steps at
  -14d / -7d / -1d / +1d.
- **Schedules expected:** "Rebooking Nurture", "Proposal Follow-Up", "Contract
  Reminder".
- **Auto-Templates expected:** "Qualified - Send Proposal", "Qualified - Straight to
  Contract", "Not a Fit".
- **Circles expected:** "Call Scheduled", "Proposal Sent" (plus the full
  service-funnel set if the convergence links ship too).
- **Generators expected:** Dynamic Proposal Generator, Document Generator +
  Contract Template, On-Demand Invoice Generator, Project Generator + Task
  Template.
- **Staff fields:** Coordinator/Salesperson re-point to recipient staff.

## Next

- [Chain index](../index.md)
- [Generic chain 01, Service Funnel](generic-01-service-funnel.md)
- [The Automation Model](../../satellites/automation-model.md)
