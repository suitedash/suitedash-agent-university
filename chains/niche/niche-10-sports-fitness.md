# Niche chain 10: Sports / Fitness

- Purpose: A worked example of how to set up SuiteDash for a gym, studio, trainer, or sports program.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [subscription-service](../generic/generic-07-subscription-service.md) + [appointment-led](../generic/generic-02-appointment-led.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins; amputate or reorder steps to match it.

A studio or coach sells physical transformation in two shapes at once: session
packages (a 12-session 1-on-1 pack, paid once) and monthly memberships (small
group, online coaching, billed recurring). The prospective client books a free
assessment, signs a liability waiver before training, pays, and moves into
recurring sessions with monthly check-ins - while renewals, dunning, and
inactivity re-engagement run themselves.

## The niche delta

- **Entry point choice:** **Booking Form** (free assessment session) - the
  appointment-led door. The assessment doubles as the qualification moment; the
  package decision happens right after.
- **Two revenue shapes, one chain:** (a) the 12-session package = a **one-time
  sale** (Checkout Form or On-Demand Invoice Generator) with session-count
  tracking; (b) monthly memberships = **Subscription Plans** + Recurring Invoice
  Generator with the full [subscription-service](../generic/generic-07-subscription-service.md) lifecycle. Both converge on the
  same onboarding and delivery machinery.
- **Session-count tracking:** not yet confirmed - the documentation covers **no
  session-counter mechanism**. The documented-safe pattern is a **12-item "Session
  Tracker" Checklist**: staff check off each completed session; **TRIGGER:
  Checklist Completed** (the 12th session) fires the renewal offer. Each Checklist
  assignment generates a personal instance, so a renewed package = a fresh
  assignment.
- **The waiver gate (compliance):** the liability waiver is a **Document
  Generator** contract with eSigning, and it gates training: **Document Fully
  Signed (Contact)** → Add to Circle(s): **"Cleared to Train"** - the wristband the
  paid-session booking links and member Dashboards are designed around.
  Health-history data is sensitive: collected via Update Form mid-workflow, stored
  on the CRM record, never exposed through shared Portal content.
- **TYPE Circles:** "1-on-1 Training", "Small Group", "Online Coaching" - package
  types route the experience (a member may hold several).
- **STEP Circles:** shared vocabulary - "New Prospect", "Proposal Sent" (if a
  proposal ships), "Waiver Due" (converted, waiver not yet signed), "Cleared to
  Train" (waiver signed - training unlocked), "Alumni / Former Members".
- **Based-On Date anchors:** "Start Date" (Custom Field, stamped at onboarding)
  anchors the +30d "Monthly Check-In" Schedule; per-booking Dynamic Schedules for
  session reminders; "Last Visit Date" feeds the 2-week inactivity sweep.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Booking Form Unknown-Target face brings new Targets in at
   the **Prospect Role** (intake-Role mechanism unpinned - same caveat as
   [service-funnel](../generic/generic-01-service-funnel.md) link 0).
1. **TRIGGER: Appointment Booked** (free assessment) → Send Email to Target
   (confirmation) · Email Internal(s) · **Add to Circle(s): "New Prospect"**
   **[Circle transition - entry]** · **Add to Schedule: "Assessment Reminders"
   (Dynamic Schedule)** **[Based-On Date anchor: the booking's own date/time,
   platform-passed per Target, NOT editable]** - -1d reminder.
2. **TRIGGER: Appointment Completed** (assessment done) → Create Note (findings) ·
   **[Decision point - package recommendation]** the coach fires the 3-click
   Auto-Template: **Dynamic Proposal Generator** (the three packages) · **Remove
   from Circle(s): "New Prospect" + Add to Circle(s): "Proposal Sent"** · Add to
   Schedule: "Proposal Follow-Up" **[self-managing +3/+7/+14 pattern]**.
   (Straight-to-checkout variant: the recommendation email carries the Checkout
   link and skips the proposal entirely - gravity, not rails.)
3. **TRIGGER: Item Purchased** (12-pack via Checkout) **or Subscription Paid**
   (membership) → **Convert to Client** **[Role transition - MUST precede the
   Circle/Checklist/Schedule stack below, even in the checkout path]** · **Remove
   from Circle(s): "Proposal Sent" + Add to Circle(s): "Waiver Due"** ·
   **Generate Document** (the liability waiver - Document Generator merge +
   eSigning; NEVER the proposal machinery) · Add to Schedule: "Waiver Reminder"
   (self-managing: the signed document kills it).
4. **TRIGGER: Document Fully Signed (Contact)** → Remove from Schedule: "Waiver
   Reminder" · **Remove from Circle(s): "Waiver Due" + Add to Circle(s): "Cleared
   to Train" + the package TYPE Circle**
   **[Circle transition - the training experience unlocks]** · Send Portal Access
   Invitation Email · onboarding set: **Fire Form Cannon(s)** (fitness assessment,
   health history, nutrition questionnaire - Update Forms, mid-workflow for Known
   Targets) · **Set Custom Field Value** (baseline measurements + "Start Date" - 
   the anchor) · paid-session booking links (recurring Appointments off the
   Appointment Generator for 1-on-1) · **Add to Checklists: "Session Tracker"**
   (12-pack only) · **Add to Schedule: "Monthly Check-In" (Direct Schedule)**
   **[Based-On Date anchor: Start Date - +30d steps]**.
5. **[Ongoing sessions]** **TRIGGER: Appointment Booked** → "Session Reminders"
   Dynamic Schedule (-1d email, -2h **Send SMS** - the no-show killer).
   **TRIGGER: Appointment Completed** → Create Note (visit log) · staff checks the
   next "Session Tracker" item (12-pack) · **Set Custom Field Value** ("Last Visit
   Date" + measurement updates).
6. **[Monthly Check-In Schedule - +30d steps]** → **Fire Form Cannon(s)** (check-in
   Update Form - per-answer-choice Automations: "interested in 1-on-1?" fires the
   **upsell Auto-Template**: group → 1-on-1 offer) · **Send File Request**
   (progress photos) → **TRIGGER: Form Submitted** → Create Note (progress
   logged).
7. **[Re-engagement - inactive 2+ weeks]** Trigger Logic daily sweep: IF "Last
   Visit Date" +14 EQUALS Today → Send Email to Target (we-miss-you + booking
   link) + Email Internal(s) (trainer reaches out).
8. **[Renewal]** 12-pack: **TRIGGER: Checklist Completed** (12th session) → Send
   Email to Target - renewal offer with a **Click-to-Trigger personalized link**
   ("Buy your next 12-pack") firing the renewal Auto-Template (Checkout link or
   On-Demand Invoice Generator) · Add/Remove Tags (`renewal-due`). Memberships
   renew themselves: **TRIGGER: Recurring Invoice Generated** → optional
   thank-you touch.
9. **[Dunning & cancel - subscription machinery, verbatim]** **TRIGGER:
   Subscription Unpaid** → Email Internal(s) + Add to Schedule: "Payment Recovery"
   (+1/+3/+7 escalating) - **TRIGGER: Subscription Paid** re-fires → Remove from
   Schedule (self-managing). **TRIGGER: Subscription Canceled** → the close pairs:
   Remove from Circle(s): TYPE Circle(s) + "Cleared to Train" ·
   Remove LMS Product (online content, if any) · Fire Form Cannon(s) (exit survey)
   · **Add to Circle(s): "Alumni / Former Members"** - former members are still
   prospective clients for the next challenge or New-Year push.

## Gates & constraints checklist

- **No Projects before the Client Role** - no Project machinery; delivery runs
  on Appointments, Checklists, and Schedules.
- **No Circles for Leads / No Portal access for Leads** - link 0 sets Prospect;
  Convert to Client (link 3) precedes the "Waiver Due"/"Cleared to Train" adds;
  the invitation rides link 4.
- **Schedules are Prospect/Client-only surfaces** - "Assessment Reminders" holds
  a Prospect; everything else holds Clients per link 3.
- **Waiver via Document Generator** - the Dynamic Proposal Generator produces
  only the package presentation.
- **Update Forms only mid-workflow** - assessment/health/nutrition/check-in
  forms fire via Form Cannon at Known Targets.
- **No invented triggers** - the session counter is explicitly unpinned and
  uses the documented Checklist pattern instead; every trigger used is in the
  inventory.
- **Plan gate:** Send SMS requires Twilio - flag it or keep reminders email-only.

## Configuration notes

- **Convert-before-Circle ordering inside the purchase stack** - the checkout
  creates the Target; order the Automation set so Convert to Client lands before
  any Add to Circle(s), Add to Checklists, or Add to Schedule.
- **A fresh 12-pack = a fresh "Session Tracker" assignment** - each Checklist
  assignment generates a personal instance; renewal re-assigns rather than reusing.
- **Open/close pairs:** every Circle add (links 1, 3, 4) has its remove at cancel
  (link 9); "Waiver Reminder" add/remove at links 3-4; dunning add/remove at link 9.
- **Recurring session bookings stay linked to the Appointment Generator.** 
  Reschedule re-anchoring of a held Dynamic Schedule is unpinned; the
  remove/re-add pair is the documented-certain reset.
- **Remove/re-add for Schedule re-enrollment** - a member restarting after a pause
  re-enters "Monthly Check-In" via the reset pair; sent steps never refire
  otherwise.

## Template Library shortcuts

- **Liability waiver Document Template** for the Document Generator blueprint.
- Proposal layout (three-package tiered content) and the member Dashboard design.
- Fitness-assessment / health-history / nutrition / check-in Update Forms; the
  progress-photo File Request.
- Session reminder email/SMS set, renewal offer copy, we-miss-you re-engagement
  copy as Email Templates.

## Author hints (for cross-account sharing)

- **Circles:** "New Prospect", "Proposal Sent", "Waiver Due", "Cleared to
  Train", "1-on-1 Training", "Small Group", "Online Coaching", "Alumni / Former
  Members".
- **Custom Fields:** the measurement set (baseline + updates), "Start Date", "Last
  Visit Date" (both date type - load-bearing anchors).
- **Subscription Plans:** Small Group ($150/mo), Online Coaching ($99/mo) - 
  annotate that Plan event Automations carry the lifecycle.
- **Generators:** Dynamic Proposal Generator (packages), Document Generator +
  waiver Template, On-Demand Invoice Generator (12-pack), Recurring Invoice
  Generator (memberships).
- **Checklists:** "Session Tracker" (12 items - annotate the Checklist-as-counter
  pattern and the renewal trigger on completion).
- **Schedules:** "Assessment Reminders" + "Session Reminders" (Dynamic), "Proposal
  Follow-Up", "Waiver Reminder", "Monthly Check-In" (+30d off Start Date),
  "Payment Recovery" (+1/+3/+7).
- **Forms/files:** 3 onboarding Update Forms, check-in Update Form (with the
  upsell per-answer branch), progress-photo File Request, exit survey.
- **Trigger Logic:** Last Visit +14 inactivity sweep. **Auto-Templates:**
  package-recommendation, upsell (group → 1-on-1), renewal (next 12-pack).


## What stays with a person

- Consults, coaching, and teaching classes.
- Recommending a package.
- Safety decisions for youth athletes.

## Next

- [Niche chain index](index.md)
