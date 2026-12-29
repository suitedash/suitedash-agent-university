# Niche chain 16: Health Care / Therapy

- Purpose: A worked example of how to set up SuiteDash for a therapy, counseling, or clinic practice.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the practice actually works.

> **Based on:** [appointment-led](../generic/generic-02-appointment-led.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

**Gravity, not rails** - a best-practice example, never an override; a practice's stated process always wins. A therapy or clinical practice onboards patients through heavy confidential intake, delivers care as recurring appointments (the appointment IS the delivery unit), bills per visit or on a care plan, and must treat privacy isolation as a first-class design constraint - patients must never perceive each other.

## The niche delta

- **Entry point:** the comprehensive **Kickoff Form** (contact, insurance, presenting concerns, therapist preference) at the **Prospect Role** - intake data first; the initial consultation is booked downstream from the welcome email via the Appointment Generator. (Single-door variant: a Booking Form, if the practice wants booking at the door.)
- **Privacy-conscious design (the defining constraint) - all documented mechanisms:** Circle isolation is real isolation - members of the same Circle **cannot message each other and don't know other members exist** ([circles](../../satellites/circles.md)); never build patient-to-patient surfaces on Circles (that's Community - out of scope). Limit **Messaging** by Circle; link clinical Custom Fields to **Custom Field Categories tied to Circles** so sensitive fields only appear under the right wristband. **Email/SMS never carry clinical content** - Portal Documents/Folders are the sensitive channel. The documentation covers platform isolation mechanics only; regulatory obligations (HIPAA etc.) remain the practice's own - never claim certification.
- **TYPE Circles (industry client types):** "Care: Individual", "Care: Couples", "Care: Family" - service-line routing (different intake forms, reminder copy, and clinician assignment per line); a patient may move between lines over time.
- **STEP Circles:** shared ladder, unmodified - "New Prospect" (in intake) → "In Delivery" (in active care) → "Alumni" (discharged). Clinical vocabulary lives in the **display labels** of the staff pipeline Dashboard's CRM Filter Blocks, not in private Circle names - zero deviation debt.
- **Therapist assignment:** Set Coordinator at intake, routed by **per-answer-choice Automations** on the therapist-preference question - the documented mechanism, no plan dependency.
- **Pre-visit paperwork:** **Fire Form Cannon(s)** delivering **Update Forms** (clinical assessment, privacy-practices acknowledgment - the documented mid-workflow path for Known Targets); consent for treatment is a **signed Document** - Generate Document, Document Fully Signed (Contact) gates the first visit.
- **Recurring care + billing:** recurring bookings re-run the reminder stack per booking; per-visit charges roll up via an **Accumulating Invoice Generator** (the documented running tab) or a care plan via Recurring Invoice Generator / Subscription Plan - the [subscription-service](../generic/generic-07-subscription-service.md) base, dunning included.
- **Cadence counters:** "every 6 sessions" progress assessments ride **Trigger Logic** IF on a "Sessions Completed" Number Custom Field (type-aware operator) scoped to "In Delivery" → Fire Form Cannon(s) + Set Custom Field Value (reset). What increments the counter (staff habit at each visit, a form) is outside what is documented here; arithmetic increments are unpinned.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Kickoff Form, Unknown-Target face → **Prospect Role** (Portal-legal for forms access, Circle-legal - both required by this chain; intake-Role mechanism caveat, as in [service-funnel](../generic/generic-01-service-funnel.md)). Known-Target face: a returning patient skips the intake burst and simply books.
1. **TRIGGER: Form Submitted** (per-answer-choice on therapist preference + service line) → **Set Coordinator** (the assigned therapist - per-answer routing) · **Send Portal Access Invitation Email** · **Add to Circle(s): "New Prospect"** + care-line TYPE Circle **[Circle transition - entry]** · **Apply Folder Generator** (secure patient file tree) · **Fire Form Cannon(s)** (intake Update Forms: clinical assessment, privacy acknowledgment) · **Send File Request** (insurance card) · Send Email to Target (welcome + booking link for the initial consultation) · Email Internal(s) (front desk).
2. **[Consent gate]** Same intake stack → **Generate Document** (Consent for Treatment - merged data, eSigning). **TRIGGER: Document Fully Signed (Contact)** → Add/Remove Tags (`cleared-for-visit`) · Email Internal(s). Practices wanting consent-first put the booking link in THIS stack's email instead of link 1's.
3. **[First appointment - Dynamic Schedule does the reminding]** **TRIGGER: Appointment Booked** → **Add to Schedule: "Appointment Reminders" (Dynamic Schedule)** **[Based-On Date anchor: the platform passes the booking's date/time per patient - BoD + Time Zone dynamically applied, not editable]** → **-48h:** Send Email to Target · **-2h:** Send SMS (Twilio plan gate) · Create Note.
4. **[First payment converts]** **TRIGGER: Appointment Completed** → On-Demand Invoice Generator (per-visit) - or the visit accrues into the Accumulating Invoice Generator. **TRIGGER: Invoice Paid** (first money) → **Convert to Client** **[Role transition]** · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "In Delivery"** **[Circle transition]** · **Add to Checklists: "Treatment Plan - First 6 Sessions"** (personal instance - between-session homework, resources, prep; **Checklist Item Status Changed** (Stuck) → gentle nudge email). (Checklists aren't Role-gated - prospect/client/staff instances are all documented - but the treatment plan reads better post-conversion.)
5. **[Recurring care + the no-show half]** Each new booking re-runs link 3 (remove/re-add on reschedule - re-anchoring unpinned; the pair is the documented-certain force). **No-show:** there is NO dedicated no-show trigger in the 72-inventory - staff marks **Appointment Canceled** → **Remove from Schedule: "Appointment Reminders"** (the countdown must die with the booking) · **Add to Schedule: "Rebooking Care"** **[Based-On Date anchor: date added - +1d/+3d outreach]** · Email Internal(s).
6. **[Progress cadence - Trigger Logic daily sweep]** IF "Sessions Completed" ≥ 6 (Number, "Greater or Equal") AND in Circle "In Delivery" → "Progress Assessment" Auto-Template: **Fire Form Cannon(s)** (progress Update Form - the every-6-sessions assessment) · **Set Custom Field Value** (reset the counter) · Email Internal(s) (therapist reviews).
7. **[Billing variants]** (a) **Per-visit:** Accumulating Invoice Generator rolls visits into one monthly statement (**Accumulating Invoice Generated/Paid** triggers → receipt). (b) **Care plan:** Recurring Invoice Generator or Subscription Plan; **TRIGGER: Recurring Invoice Paid** → receipt/Create Note. **TRIGGER: Subscription Unpaid** → Email Internal(s) · **Add to Schedule: "Payment Recovery"** **[+1d/+3d/+7d, BoD = date added]** · Tags `past-due`; recovery (**Recurring Invoice Paid**, documented) → **Remove from Schedule** + clear tag. Subscription Paid fires on every successful renewal and catch-up payment, except the last charge on a plan with a fixed number of cycles, which fires Subscription Expired instead. Recovery can still use Recurring Invoice Paid.
8. **[Discharge - human judgment, machine execution]** Clinician fires the 3-click **"Discharge" Auto-Template** from the Contact Dashboard → **Remove from Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** **[Circle transition]** · Cancel Remaining Follow-Ups · Remove from Schedule (any held) · Add to Marketing Audience (wellness newsletter - optional, consent-based) · Email Internal(s). **Return to care:** the Known-Target face of the original Kickoff Form re-enters at link 3 - with the remove/re-add reset on any Schedule re-run.

## Gates & constraints checklist

- **No Projects before the Client Role** - the chain contains no Projects at all (treatment plans are Checklists, not Projects). If a practice ever wants episode-of-care Projects, they must anchor after link 4's Convert to Client.
- **No Circles for Leads** - intake is Prospect from the first second; every Circle action lands on a Prospect or Client.
- **No Portal access for Leads** - the invitation rides the Prospect-Role intake burst (and is required - intake forms are Portal-delivered).
- **Schedules are Prospect/Client-only surfaces** - "Appointment Reminders", "Rebooking Care", "Payment Recovery" hold only Prospect-or-Client patients.
- **Contracts/consents via Document Generator** - Consent for Treatment rides Generate Document; no proposal machinery anywhere (straight-to-care practice).
- **No invented triggers** - Form Submitted (#53, per-answer-choice), Appointment Booked/Rescheduled/Canceled/Completed (#48-51), Document Fully Signed (Contact) (#44), Invoice Paid (#1), Accumulating/Recurring Invoice Generated/Paid (#4-7), Subscription Unpaid (#11), Checklist Item Status Changed (#58), Trigger Logic (#72) - all documented. The no-show gap is flagged, not invented around.
- **Privacy isolation respected** - no Community/Space actions for patients; Circle members are invisible sideways by design.
- **Plan gates** - Send SMS (the -2h reminder) requires Twilio; the chain works email-only without it.

## Configuration notes

- **Update Forms via Fire Form Cannon(s)** are the documented mid-workflow data-collection path for Known Targets; General Forms mid-workflow remain not yet confirmed - never as an entry point either way.
- **The Dynamic Schedule is the mechanism of record** for appointment-relative timing - BoD + Time Zone are passed per booking and not editable; don't fake it with a Direct Schedule on a Custom Field.
- **Clinical content discipline:** email/SMS bodies carry logistics only; assessments, documents, and files live behind Portal login (Folders, Documents). This is a design rule the Workflow Designer must state, not a platform enforcement.
- **Custom Field Category ↔ Circle linking** declutters the record: clinical fields appear only while the patient wears the matching care-line wristband (documented touchpoint).
- **Three documented invoice patterns - pick deliberately:** per-visit On-Demand, monthly Accumulating (running tab), or Recurring/Subscription (care plan). Mixing per-visit + care-plan patients is fine - the TYPE Circle says which machinery applies.
- **Checklist instances are personal** - one treatment-plan instance per patient, per-patient progress and completion triggers.
- **Re-enrollment (returning patient):** remove/re-add any Schedule being re-run - sent steps flag and never refire without the reset.

## Template Library shortcuts

- Intake Kickoff Form design + the Update Form set (clinical assessment, privacy acknowledgment) and consent Document Template.
- Reminder copy (-48h email / -2h SMS), rebooking-care sequence, dunning email set from Email Templates.
- Treatment-plan Checklist content (homework/resources) and the patient Dashboard + Start Page designs per care-line Circle.
- Wellness-newsletter Drip Sequence Template for the Alumni audience.

## Author hints (for cross-account sharing)

- **Custom Fields expected:** "Sessions Completed" (Number) + the threshold; clinical fields with their **Category ↔ Circle links annotated**; insurance fields.
- **Circles expected:** TYPE "Care: Individual/Couples/Family"; STEP "New Prospect", "In Delivery", "Alumni" (shared ladder - annotate that clinical vocabulary lives in CRM Filter Block labels on the staff Dashboard).
- **Generators expected:** Folder Generator (patient file tree), Document Generator + consent Contract Template, Checklist Generator ("Treatment Plan"), On-Demand/Accumulating/Recurring Invoice Generators per the billing mix.
- **Appointment Generator expected:** the initial-consultation type (duration, provider, staff assignment) with Generator-level Automations.
- **Schedules expected:** "Appointment Reminders" (Dynamic, -48h/-2h), "Rebooking Care", "Payment Recovery".
- **Auto-Templates expected:** "Progress Assessment", "Discharge"; the per-answer Coordinator map (which answer → which therapist).
- **Privacy annotation REQUIRED:** the email/SMS content rule and the regulatory-disclaimer line must travel with the template.
- **Staff fields:** Coordinator assignments re-point to recipient clinicians.


## Privacy

Members of the same Circle cannot see or message each other. Limit messaging by Circle, and tie clinical custom fields to Circles so they appear only for the right patients. Do not put clinical content in email or text messages. Use portal documents and folders for sensitive material. SuiteDash provides these isolation features, but meeting any regulatory duty, such as HIPAA, remains the practice's own responsibility.


## What stays with a person

- Clinical screening, consent conversations, and care.
- Marking missed appointments.
- Discharge decisions.

## Next

- [Niche chain index](index.md)
