# Generic chain 06: Date-Anchored Event

- Purpose: A worked example of a business whose delivery timeline hangs off one known future date, such as a wedding, tax deadline, conference, renewal, or launch.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

*Best-practice example - gravity, not rails. A customer's specific, deterministic
workflow always wins; this chain informs gaps and demonstrates the pattern.*

## When this chain fits

The business's entire delivery timeline hangs off ONE known future date: weddings, tax
deadlines, conferences, renewals, product launches. One date collected at intake
anchors every Task, reminder, and follow-up - BEFORE the event (prep) and AFTER it
(follow-ups, review, referral) - and the whole structure replicates untouched for
every new client, because each client simply supplies their own date.

## The daisy chain

1. **ENTRY - Kickoff Form submitted** (Kickoff Form Variant). The form asks "What is
   the date of your event?" and writes the answer into a **Custom Field (date
   type)**. The prospective client enters the CRM with the future **Based-On Date
   already stamped** - this is the canonical Based-On Date source: *the value of a
   Custom Field*, collected by a form early in the workflow.
2. **The close compresses here** (standard funnel: Dynamic Proposal Generator →
   Proposal Approved → Generate Document → Document Fully Signed (Contact) →
   On-Demand Invoice Generator → Invoice Generator Paid) ending in **Convert to
   Client** - **ROLE TRANSITION: Prospect → Client**. This conversion must land
   before anything below fires, because everything downstream is Project- and
   Schedule-shaped. **BASED-ON DATE ANCHOR: the Custom Field value - set once at
   step 1, referenced everywhere below.**
3. **TRIGGER - Invoice Generator Paid** (documented trigger #2 - the legal anchor;
   Convert to Client is an ACTION, not a trigger in the 72-inventory - and any
   staff-performed conversion happens before this fires) →
   **Apply Project Generator** with its paired **Task Template** · **Add to Circle(s):
   "Event: In-Production"** (the open half of the step-6 swap - pairs enter AND exit) → a complete Project
   materializes with **every Task due date as a Relative Date swiveling off the
   Based-On Date**: **-30d prep Tasks, -7d final-check Tasks, day-of Tasks at 0, +7d
   follow-up Tasks.** The negative/positive Relative Date structure is built ONCE in
   the Task Template and sets down on top of whatever date each client supplied - it
   functions identically regardless of where the date sits. **GATE: the Client Role
   from step 2 is what makes this Project legal.**
4. **TRIGGER - Project Generated** (configured once on the Generator - fires for every
   child it creates) → **Add to Schedule**: the client-facing reminder **Direct
   Schedule**, whose **Based-On Date = the same Custom Field (date type) value** → the
   client receives timed touchpoints: **-30d** "what to expect / what we need from
   you," **-7d** "final confirmations," **+1d** "thank you," **+7d** review request.
   Each step is a **Schedule Action Fires** moment, and the entire Automation Suite
   is available at every step - **Send Email to Target**, **Send SMS**, Documents for
   signature, even Forms.
   - *Dynamic Schedule variant:* if the anchor date arrives as an **appointment
     booking** rather than a collected date, use a **Dynamic Schedule** instead - the
     platform passes the booking's date/time per Target as the Based-On Date (BoD and
     Time Zone dynamically applied, not editable). Custom Field date → Direct
     Schedule; booking-passed date → Dynamic Schedule.
5. **Post-event review + referral ask:** the **+7d Schedule step** fires **Fire Form
   Cannon(s)** → the review/feedback Form lands with the client automatically →
   **TRIGGER - Form Submitted (per answer choice):**
   - *Delighted branch:* **Send Email to Target** with the **referral ask** (their
     referrals enter later through the same Kickoff Form at step 1 - the chain
     re-feeds itself) → **Add/Remove Tags** ("advocate").
   - *Unhappy branch:* **Email Internal(s)** (escalation) → **Apply Follow-Up
     Generator(s)** for personal service recovery.
6. **TRIGGER - Generated Project Completed** (once on the Generator - covers every
   child Project) → Circle swap "Event: In-Production" → "Event: Alumni" (**CIRCLE
   TRANSITION**), closing the experience and opening the alumni/referral surface.

**Repeat events (annual tax clients, repeat conferences) - the remove/re-add
re-enrollment rule:** to apply a Schedule to a Target MORE THAN ONCE you must **Remove
from Schedule, then Add to Schedule** for each new instance - scheduled steps are
flagged once sent and **will not send again unless reset**. Next year's cycle is four
moves: **Set Custom Field Value** (stamp the new date - the Based-On Date re-anchors
and every Relative Date swivels with it) → **Remove from Schedule** → **Add to
Schedule** → **Apply Project Generator** (the blueprint never changes; it spawns a
fresh, correctly-dated Project every time). Package the four moves as one
"Re-Enroll" Auto-Template and re-enrollment is a staff 3-click.

## Gates & constraints checklist

- **No Projects before the Client Role - RESPECTED.** Convert to Client (step 2)
  strictly precedes Apply Project Generator (step 3). The date-collecting Kickoff
  Form itself creates no Projects - intake and anchoring are gate-neutral.
- **No Circles for Leads - RESPECTED.** The lifecycle Circles ("Event:
  In-Production", "Event: Alumni") only ever receive converted Clients. (A
  pre-production Circle is legal from the Prospect Role up - Leads are the only
  excluded Role; if intake assigns Lead, hold all Circle actions until conversion.)
- **No Portal access for Leads - RESPECTED.** Nothing in the chain requires a
  login before conversion; all pre-close contact runs over email/SMS/direct links.
- **CRM-Target Schedules list only Prospect and Client Roles - RESPECTED, and this
  is the chain's BINDING gate.** Add to Schedule fires after Convert to Client. A
  Lead cannot be the target of the client-facing reminder Schedule - never move step
  4 ahead of step 2.
- **Plan gates - FLAG.** **Send SMS** steps require Twilio. The base chain has no
  custom-menu dependency (no Thrive/Pinnacle requirement).

## Configuration notes

- **The Based-On Date can move - even into the future - and Relative Dates can be
  negative as well as positive.** If the client reschedules, update the ONE Custom
  Field (**Set Custom Field Value**) and the Task structure re-anchors. But the
  Schedule does NOT self-heal: already-sent steps won't re-fire and already-elapsed
  steps won't re-time without the **Remove from Schedule → Add to Schedule** reset
  pair - make the reschedule path the same "Re-Enroll" Auto-Template as repeat events.
- **Based-On Date source discipline:** *date of generation* is a valid alternate
  source, but negatives make no sense there (you'd build accordingly) - the **Custom
  Field** source is what makes pre-event (-30d/-7d) Tasks possible. Custom Field date
  → **Direct Schedule**; appointment-passed date → **Dynamic Schedule** (BoD + Time
  Zone applied dynamically, not editable).
- **Build the Relative Date skeleton once:** the -30 / -7 / 0 / +7 Task Template
  structure is packaged and replicable - reuse it for every event type by pairing it
  with a different Project Generator; never rebuild dates per client.
- **Generator-level triggers are the build-once habit:** Project Generated and
  Generated Project Completed configured ON the Generator cover every child Project - 
  instance-level triggers are for bespoke handling only.
- **Form Cannon delivery** means the +7d review request needs no staff send; the
  per-answer-choice branches are wired on that Form's own Form Submitted trigger.
- **Open/close pairs:** Add to Schedule ↔ Remove from Schedule; Apply Follow-Up
  Generator(s) ↔ Cancel Remaining Follow-Ups (fire the cancel when the client
  completes the review form, so the delighted branch stops any pending chase).

## Template Library shortcuts

- **The Project Generator + paired Task Template travel TOGETHER through the
  Library** - the entire -30/-7/0/+7 Relative-Date skeleton installs instead of
  rebuilding. This is the chain's biggest shortcut.
- **The Kickoff Form travels** ("form is a type of generator" in the portability
  sense) - install the intake design, re-map its date question to the account's
  Custom Field.
- **Schedule blueprints** (a Schedule is itself a Generator - a blueprint of timed
  actions) - pull a reminder-sequence starting point and re-anchor it.
- **The review Form** - install and re-wire the two per-answer branches.

## Author hints (for cross-account sharing)

- **Custom Field REQUIRED:** "Event Date" - Contact or Company Public Custom Field,
  **date type**. Everything downstream references this exact field: the recipient
  account must create it, then re-point (a) the Kickoff Form's date question, (b) the
  Project Generator's Based-On Date, and (c) the Direct Schedule's Based-On Date at
  it. This is the chain's load-bearing hint.
- **Generators expected:** Project Generator + Task Template (Relative-Date
  skeleton), Document Generator (contract), On-Demand Invoice Generator, Dynamic
  Proposal Generator (if the close uses one), Follow-Up Generator (recovery),
  Fire Form Cannon(s) target Form.
- **Schedule expected:** the Direct Schedule with -30 / -7 / +1 / +7 client-facing
  steps - annotate each step's Relative Date and action set.
- **Circles expected:** "Event: In-Production", "Event: Alumni".
- **Auto-Templates expected:** the "Re-Enroll" template (Set Custom Field Value →
  Remove from Schedule → Add to Schedule → Apply Project Generator) plus the
  review-form branch stacks (delighted/unhappy). **The remove/re-add rule MUST be
  written into the recipient-facing notes** - silent non-resending is the classic
  failure of this chain.
- **Role sequencing note:** recipients must keep Convert to Client before the Project
  and Schedule steps (the binding gates above).

## Next

- [Chain index](../index.md)
- [The Automation Model](../../satellites/automation-model.md)
- [Niche chain 24, Photography](../niche/niche-24-photography.md)
