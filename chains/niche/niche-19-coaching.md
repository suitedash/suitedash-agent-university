# Niche chain 19: Coaching

- Purpose: A worked example of how to set up SuiteDash for a coach.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the coaching practice actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [course-cohort](../generic/generic-08-course-cohort.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins; amputate or reorder steps to match it.

A coach sells packaged transformation - a 12-week group program, a premium 1-on-1
engagement - and closes on a discovery call. The prospective client raises their
hand, books the free call, receives a tiered proposal, signs the coaching agreement,
pays, and moves through a milestone-tracked program to a completion certificate and
an upsell into an advanced program or monthly retainer.

## The niche delta

- **Entry point choice:** Kickoff Form (business + biggest challenges) as the front
  door, with the free discovery call (Booking Form) as the **qualification step** - 
  the appointment-led decision point grafted onto the service funnel's front half.
- **Niche-specific assets:** coaching agreement (Document Generator, eSigning),
  completion certificate (Document Generator), Week 4/8/12 **milestone Checklists**
  (each Checklist assignment generates a personal instance), welcome packet (email +
  Apply Folder Generator for the client folder).
- **TYPE Circles:** "Group Program" vs. "1-on-1 Program" - the two packages route
  different experiences (a client may later hold both).
- **STEP Circles:** shared vocabulary - "New Prospect", "Proposal Sent", then the
  program TYPE Circle carries the client after conversion, "Alumni" - plus a **cohort Circle** per group wave
  ("Cohort - 2026 Spring", the [course-cohort](../generic/generic-08-course-cohort.md) pattern).
- **Based-On Date anchors:** "Program Start Date" (Custom Field, stamped at
  onboarding) anchors the "Milestone Check-Ins" Direct Schedule at +4w/+8w/+12w;
  session reminders anchor per booking via Dynamic Schedule.
- **Compliance notes:** coaching is unlicensed, but session notes are confidential - 
  progress lives in staff-side CRM Notes, never in shared Portal content; the
  coaching agreement (scope, confidentiality, cancellation) signs before session one.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Kickoff Form Unknown-Target face brings new Targets in at
   the **Prospect Role** - Circles and Schedules are Prospect-and-up surfaces and
   everything below depends on both. Not yet confirmed: the exact form-intake Role
   setting is not yet confirmed (same caveat as [service-funnel](../generic/generic-01-service-funnel.md) link 0).
1. **TRIGGER: Form Submitted** (per-answer-choice Automations tag program interest:
   group vs. 1-on-1) → Send Email to Target (acknowledgment + discovery-call booking
   link) · Email Internal(s) · Set Coordinator (intake) · **Add to Circle(s): "New
   Prospect"** **[Circle transition - entry]**.
2. **TRIGGER: Appointment Booked** (discovery call) → confirmation · **Add to
   Schedule: "Call Reminders" (Dynamic Schedule)** **[Based-On Date anchor: the
   booking's own date/time, platform-passed per Target, NOT editable]** - -1d
   reminder kills no-shows.
3. **TRIGGER: Appointment Completed** → **[Decision point - qualified?]** the coach
   fires a 3-click Auto-Template: **"Qualified - Group"** / **"Qualified - 1-on-1"**
   → Set Salesperson · **Dynamic Proposal Generator** (the two tier options) ·
   **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Proposal Sent"** ·
   Add to Schedule: "Proposal Follow-Up" **[self-managing +3/+7/+14 pattern;
   Proposal Approved removes them]**. ("Not a Fit" → Remove from Schedule, Tags,
   Marketing Audience.)
4. **TRIGGER: Proposal Approved** → **Convert to Client** **[Role transition]** ·
   **Remove from Circle(s): "Proposal Sent"** · Send Portal Access Invitation Email · Set
   Coordinator (sales → coach handoff, staged-Coordinator pattern) · **Generate
   Document** (coaching agreement - Document Generator; NEVER the proposal
   machinery) · Add to Schedule: "Agreement Reminder".
5. **TRIGGER: Document Fully Signed (Contact)** → Remove from Schedule: "Agreement
   Reminder" · **On-Demand Invoice Generator** (program fee).
6. **TRIGGER: Invoice Generator Paid** → onboarding: Apply Folder Generator ·
   welcome-packet email · **Add to Circle(s): "Group Program" or "1-on-1 Program" +
   "Cohort - 2026 Spring"** (cohort Dashboard/Pages pre-created around the Circle) ·
   **Set Custom Field Value** ("Program Start Date") · **Add to Schedule: "Milestone
   Check-Ins" (Direct Schedule)** **[Based-On Date anchor: Program Start Date - 
   +4w/+8w/+12w Relative Date steps]**.
7. **[Delivery - weeks 1-12]** Weekly session reminders ride per-booking Dynamic
   Schedules. Each milestone step fires: **Fire Form Cannon(s)** (progress check-in)
   + **Add to Checklists** ("Week N Check-In"). **TRIGGER: Checklist Completed** →
   Create Note (milestone logged). **TRIGGER: Checklist Item Status Changed - 
   "Stuck"** → Email Internal(s) (coach reaches out).
8. **[Re-engagement - stall-rescue]** Trigger Logic daily sweep: IF "Last Activity"
   Custom Field +14 EQUALS Today → re-engagement email + Email Internal(s).
9. **[Program end - +12w step or final Checklist Completed]** → **Generate
   Document** (completion certificate - certificates are Documents, never the
   proposal machinery) · congratulations email · **Remove from Circle(s): "Cohort - 
   2026 Spring" + Add to Circle(s): "Alumni"** **[Circle transition]** · **upsell
   decision:** Click-to-Trigger Button Blocks on the Alumni Dashboard - "Advanced
   Program" fires an Auto-Template with the **Dynamic Proposal Generator**; "Monthly
   Retainer" fires the recurring-revenue variant (Checkout link or **Recurring
   Invoice Generator**).

## Gates & constraints checklist

- **No Projects before the Client Role** - no Project machinery at all; coaching
  delivery runs on Checklists, Schedules, and Circle experiences.
- **No Circles for Leads / No Portal access for Leads** - link 0 sets the
  Prospect Role first; the invitation appears at link 4 (Client).
- **Schedules are Prospect/Client-only surfaces** - every Schedule holds Targets
  past Lead per link 0.
- **Agreement AND certificate via Document Generator** - the Dynamic Proposal
  Generator produces only the sales presentation.
- **No invented triggers** - Form Submitted, Appointment Booked/Completed,
  Proposal Approved, Document Fully Signed (Contact), Invoice Generator Paid,
  Checklist Completed / Item Status Changed, Trigger Logic: all in the inventory.

## Configuration notes

- **Generator/Template-level configuration:** Proposal Approved on the blueprint
  Proposal; Document Fully Signed on the Contract Template - build once, run per
  client.
- **Open/close pairs:** every Add to Schedule has its Remove (Approved, Signed,
  program end); cohort Circle add (link 6) pairs with the link-9 remove.
- **Re-enrollment (repeat program, new wave):** remove/re-add "Milestone Check-Ins"
  and stamp a new Program Start Date - sent Schedule steps flag and never refire
  without the reset.
- **Dashboard-swap per step Circle:** Circle assignment outranks Role; individual
  assignment remains the escape hatch. The Dynamic Schedule's BoD is not editable - 
  never fake it with a Direct Schedule.

## Template Library shortcuts

- Kickoff Form design, proposal layout, **coaching agreement Document Template**,
  **certificate Document Template** (merge fields: name/program/date).
- Milestone check-in form (Form Cannon asset); +3/+7/+14 follow-up copy as Email
  Templates; cohort Dashboard layout, cloned per wave.

## Author hints (for cross-account sharing)

- **Circles:** "New Prospect", "Proposal Sent", "Group Program",
  "1-on-1 Program", "Cohort - <wave>", "Alumni".
- **Custom Fields:** "Program Start Date" + "Last Activity" (both date type - 
  load-bearing anchors).
- **Generators:** Dynamic Proposal Generator (two tiers), Document Generator ×2
  (agreement, certificate), On-Demand Invoice Generator, Recurring Invoice Generator
  (retainer), Folder Generator.
- **Schedules:** "Call Reminders" (Dynamic), "Proposal Follow-Up", "Agreement
  Reminder", "Milestone Check-Ins" (+4w/+8w/+12w). **Checklists:** Week 4/8/12.
- **Auto-Templates:** "Qualified - Group", "Qualified - 1-on-1", "Not a Fit", two
  upsell button templates. Staff fields reference roles, not named people.


## Confidentiality

Keep session notes on the staff side, not in shared portal content. The coaching agreement, covering scope, confidentiality, and cancellation, is signed before the first session.


## What stays with a person

- Discovery calls and fit decisions.
- Coaching sessions and personal feedback.
- Renewal conversations.

## Next

- [Niche chain index](index.md)
