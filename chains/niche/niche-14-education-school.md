# Niche chain 14: Education / School

- Purpose: A worked example of how to set up SuiteDash for a tutoring business, school, or training provider.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the organization actually works.

> **Based on:** [course-cohort](../generic/generic-08-course-cohort.md) + [appointment-led](../generic/generic-02-appointment-led.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins; amputate or reorder steps to match it.

A tutoring business enrolls students whose **parents** are the buyers: the parent
inquires, the student takes a free assessment session, the parent accepts a
recommended program (1x/2x/3x weekly), signs the enrollment agreement, and pays a
monthly subscription - while delivery runs on recurring sessions, attendance
logging, monthly progress reports, and semester re-enrollment.

## The niche delta

- **The parent/student split (this niche's defining structural decision):** the
  parent is the buyer - agreement, invoices, progress reports all belong to them.
  **Documented-safe default:** the **parent is the CRM Contact**; the student's
  details (name, grade, subjects) ride **Contact Custom Fields**, so Documents merge
  student data while the money trail stays with the parent. *Alternative:* the
  family as a **Company** with the parent as Primary Contact and the student as an
  additional Contact - Not yet confirmed: whether Company Circle membership passes to
  Associated Contacts is an open [circles](../../satellites/circles.md) question; hold Circles at the parent
  Contact level until confirmed. Multiple children = multiple student Custom Field
  sets (or per-child Contacts, same caveat).
- **Entry point choice:** enrollment-inquiry Kickoff Form (grade level, subjects,
  goals) + free assessment session via Booking Form - the appointment-led
  qualification pattern.
- **Niche-specific assets:** enrollment agreement (Document Generator), three
  Subscription Plans ($200/$350/$500 per month), monthly progress report (Document
  Generator merge), student-profile + learning-style Update Forms, report-card File
  Request.
- **TYPE Circles (optional):** per program intensity - "Tutoring - 1x/week",
  "Tutoring - 2x/week", "Tutoring - Intensive" - when frequency should route
  different reminder cadences or content.
- **STEP Circles:** shared vocabulary - "New Prospect", "Proposal Sent", "Enrolled"
  (post-conversion - named for the step the family is in), plus "Alumni / Former Families" for win-back.
- **Based-On Date anchors:** **Semester Start Date** (Custom Field) anchors
  re-enrollment drips with *negative* Relative Dates (-14d before each semester);
  enrollment date anchors the +30d progress-report and +90d parent-conference
  cadences; per-booking Dynamic Schedules for session reminders.
- **Industry note - attendance:** no documented attendance-counter mechanism
  exists; the documented-safe pattern is **Appointment Completed → Create Note**
  per session (no-shows surface via Appointment Canceled + staff marking).
- **Compliance notes:** minors' educational records are sensitive - progress
  reports and report cards live behind Circle-permissioned Folders, visible only to
  the parent Contact; session notes stay staff-side.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Kickoff Form Unknown-Target face brings the **parent** in
   at the **Prospect Role** (intake-Role mechanism unpinned - same caveat as
   [service-funnel](../generic/generic-01-service-funnel.md) link 0). Student details land in Custom Fields on the
   parent's record.
1. **TRIGGER: Form Submitted** → Send Email to Target (acknowledgment +
   assessment-session booking link) · Email Internal(s) · Set Coordinator ·
   Add/Remove Tags (subjects, grade band) · **Add to Circle(s): "New Prospect"**
   **[Circle transition - entry]**.
2. **TRIGGER: Appointment Booked** (assessment session) → **Add to Schedule:
   "Assessment Reminders" (Dynamic Schedule)** **[Based-On Date anchor: the
   booking's own date/time, platform-passed per Target, NOT editable]** - -1d
   reminder to the parent.
3. **TRIGGER: Appointment Completed** → Create Note (assessment observations) ·
   **[Decision point]** the tutor fires the 3-click Auto-Template: **"Qualified - 
   Recommend Program"** → Set Salesperson · **Dynamic Proposal Generator** (the
   recommended plan with the three frequency tiers) · **Remove from Circle(s): "New
   Prospect" + Add to Circle(s): "Proposal Sent"** · Add to Schedule: "Proposal
   Follow-Up" **[self-managing +3/+7/+14 pattern; Proposal Approved removes]**.
   ("Not a Fit" → Remove from Schedule, Tags, Marketing Audience.)
4. **TRIGGER: Proposal Approved** → **Convert to Client** **[Role transition]** ·
   **"Proposal Sent" → "Enrolled"** · Send Portal Access Invitation Email ·
   **Generate Document** (enrollment agreement - Document Generator; NEVER the
   proposal machinery).
5. **TRIGGER: Document Fully Signed (Contact)** → the Subscription Plan (chosen
   tier) activates → **TRIGGER: Subscription Paid** → **Recurring Invoice
   Generator** bills monthly · onboarding: **Fire Form Cannon(s)** (student profile
   + learning-style Update Forms - mid-workflow, Known Target) · **Send File
   Request** (recent report cards) · **Set Custom Field Value** ("Semester Start
   Date" + enrollment date - the anchors) · recurring session Appointments booked
   per tier (1x/2x/3x weekly, off the Appointment Generator - bookings stay linked
   to it).
6. **[Ongoing sessions]** **TRIGGER: Appointment Booked** → "Session Reminders"
   Dynamic Schedule (-1d email, -2h **Send SMS** - the no-show killer).
   **TRIGGER: Appointment Completed** → **Create Note** (the attendance/session
   log) · **Set Custom Field Value** ("Last Session Date" - feeds link 8's sweep).
7. **[Progress cadence - "Monthly Report" Direct Schedule, Based-On Date =
   enrollment date]** +30d steps → Email Internal(s) (tutor writes the report) →
   **Generate Document** (monthly progress report - merges the student Custom
   Fields) → Send Email to Target (report to the parent). The +90d step sends the
   quarterly parent-conference booking link.
8. **[Re-engagement]** Trigger Logic daily sweep: IF "Last Session Date" +14
   EQUALS Today → check-in email to the parent + Email Internal(s).
9. **[Semester re-enrollment - date-anchored]** -14d off "Semester Start Date" →
   re-enrollment drip steps (or a Drip Sequence on the parent Audience). Each new
   semester is the [date-anchored-event](../generic/generic-06-date-anchored-event.md) **Re-Enroll pattern**: **Set Custom
   Field Value** (new semester date - the anchor re-swivels) → **Remove from
   Schedule** → **Add to Schedule** (sent steps flag once and never refire without
   the reset). **April:** a Trigger Logic date sweep fires the summer-program
   upsell email (Click-to-Trigger → upsell Auto-Template).
10. **TRIGGER: Subscription Canceled** → the close pairs: Remove from Circle(s):
    "Enrolled" + Add to Circle(s): "Alumni / Former Families" · Fire Form
    Cannon(s) (exit survey) · the family stays reachable for next-semester
    win-back - former families are still prospective clients.

## Gates & constraints checklist

- **No Projects before the Client Role** - no Project machinery; tutoring
  delivery runs on Appointments, Schedules, and Documents.
- **No Circles for Leads / No Portal access for Leads** - link 0 sets Prospect
  first; the invitation rides link 4 (the parent, at Client).
- **Schedules are Prospect/Client-only surfaces** - every Schedule holds the
  parent Contact past Lead per link 0.
- **Agreement AND progress reports via Document Generator** - the Dynamic
  Proposal Generator produces only the plan recommendation.
- **Update Forms only mid-workflow** - student profile and learning-style forms
  fire via Form Cannon at a Known Target, never as entry points.
- **No invented triggers** - attendance counting and Company/Contact Circle
  inheritance are explicitly unpinned (see delta); every trigger used is in the
  inventory.
- **Plan gate:** Send SMS requires Twilio - flag it or keep reminders email-only.

## Configuration notes

- **Recurring sessions stay linked to the Appointment Generator** - availability
  changes propagate. Reschedule re-anchoring of a held Dynamic Schedule is
  unpinned; the remove/re-add pair is the documented-certain reset (per
  [appointment-led](../generic/generic-02-appointment-led.md)).
- **Open/close pairs:** Schedule add/remove at links 3-4; "Enrolled" add pairs
  with the link-10 remove; Follow-Ups, if applied, pair with Cancel Remaining
  Follow-Ups.
- **The Re-Enroll remove/re-add rule MUST be written into staff notes** - silent
  non-resending is the classic failure of semester-based businesses.
- **Generator/Template-level configuration:** Document Fully Signed on the
  agreement Contract Template; Subscription Automations on the Plan (covers every
  family on that tier).
- **Reports merge parent-record data** - keep student Custom Fields on the parent's
  record so the Document Generator merges in one pass.

## Template Library shortcuts

- Proposal layout; **enrollment agreement Document Template**; **progress report
  Document Template** (merge fields: student name, subject, attendance, comments).
- Student-profile / learning-style Update Forms; report-card File Request design.
- Session reminder email/SMS copy; re-enrollment Drip Sequence Template.

## Author hints (for cross-account sharing)

- **Contact structure:** parent = CRM Contact (the buyer); student Custom Fields
  annotated one by one (name, grade, subjects) + "Semester Start Date" and "Last
  Session Date" (both date type - load-bearing anchors).
- **Circles:** "New Prospect", "Proposal Sent", "Enrolled", "Alumni / Former
  Families" (+ optional per-tier TYPE Circles).
- **Subscription Plans:** three tiers with prices - annotate that Plan event
  Automations carry the billing lifecycle.
- **Appointment Generators:** the assessment session + recurring session type(s)
  per tier.
- **Schedules:** "Assessment Reminders" + "Session Reminders" (Dynamic), "Proposal
  Follow-Up", "Monthly Report" (+30d off enrollment date), semester re-enrollment
  (-14d off Semester Start Date).
- **Generators:** Dynamic Proposal Generator, Document Generator ×2 (agreement,
  progress report), Recurring Invoice Generator.
- **Forms/files:** student profile + learning-style Update Forms, report-card File
  Request, exit survey. **Trigger Logic:** +14 inactivity sweep; April summer
  sweep - annotate target date and recipient.


## Privacy

Students' records are sensitive. Keep progress reports and report cards in folders that only the parent can see, and keep session notes on the staff side.


## What stays with a person

- Assessments, tours, and admission decisions.
- Teaching and writing progress reports.

## Next

- [Niche chain index](index.md)
