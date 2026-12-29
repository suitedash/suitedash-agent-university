# Niche chain 32: Course Creator

- Purpose: A worked example of how to set up SuiteDash for an online course creator, from the architect library. This niche is not one of the 29 signup niches.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [course-cohort](../generic/generic-08-course-cohort.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins; amputate or reorder steps to match it.

A creator sells a signature course through a launch funnel: webinar registration,
a follow-up drip carrying the course offer, a checkout purchase, instant LMS access
with weekly module releases - then a mastermind subscription upsell mid-course, a
completion certificate, and testimonial capture at graduation.

## The niche delta

- **Entry point choice:** a **launch funnel**, not a straight purchase. Webinar
  registration via Kickoff Form (the prospective client enters at Lead level), then
  the launch sequence runs on a **Marketing Audience** with a **Drip Sequence
  Template** - the documented engine that is legal at every Role, no Circle or
  Schedule required. The Checkout Form purchase is what converts the learner into
  Circle/Schedule-eligible territory.
- **Niche-specific assets:** signature-course LMS Product, mastermind LMS Product +
  Subscription Plan ($197/mo), completion certificate (Document Generator), launch
  Drip Sequence Template, testimonial Form Cannon.
- **TYPE Circles:** "Signature Course" learners vs. "Mastermind Members" - the two
  products route different Dashboards, Pages, and content.
- **STEP Circles:** cohort Circle per launch wave ("Cohort - 2026 Spring", reused
  from [course-cohort](../generic/generic-08-course-cohort.md)) → "Alumni" at graduation.
- **Based-On Date anchors:** "Enrollment Date" (Custom Field, stamped at purchase)
  anchors the weekly module-release Schedule (+7d steps); "Last Activity" feeds the
  stall-rescue sweep.
- **not yet confirmed - drip-fed content:** the niche template asks for "8 Modules
  released weekly via Drip Sequence." The documentation covers **no native LMS
  module-release scheduling mechanism**. The documented-safe pattern is a **"Module
  Release" Direct Schedule** (Based-On Date = Enrollment Date) with weekly Relative
  Date steps, each sending that module's release notice/link email. Confirm before
  promising in-LMS content dripping; the Schedule pattern is what this chain asserts.
- **Compliance notes:** none sector-specific; testimonials use per-answer branching
  so critiques route to staff, raves to the public-testimonial ask.

## The daisy chain (niche-adapted)

1. **LAUNCH ENTRY - webinar registration.** **TRIGGER: Form Submitted** (webinar
   Kickoff Form Variant) → Send Email to Target (confirmation + join link) ·
   Add/Remove Tags (webinar topic) · **Add to Marketing Audience** (the launch
   list) → the **Drip Sequence Template** loaded in that list generates the
   follow-up drips (replay, proof, the course offer) at Relative Date intervals;
   **TRIGGER: Drip Sequence Step Fires** marks each send. **⛔ Lead-level fence:**
   no Circles, no Schedules, no Portal here - the Audience drip is the whole engine
   until the purchase.
2. **PURCHASE - Checkout Form (payment first).** **TRIGGER: Item Purchased** →
   **Grant LMS Product** (instant access - the "Learn" menu builds itself) · **Add
   to Circle(s): "Cohort - 2026 Spring"** **[Circle transition - cohort
   Dashboard/Pages pre-created around the Circle]** · Send Portal Access Invitation
   Email · Send Email to Target (welcome + how weekly releases work) · **Set Custom
   Field Value** ("Enrollment Date" - the anchor) · **Add to Schedule: "Module
   Release" (Direct Schedule)** **[Based-On Date anchor: Enrollment Date - +7d
   weekly steps, each emailing that module's release notice]** · Add to Checklists
   (orientation checklist). **⛔ the buyer must land at Prospect-or-higher for this
   set** - Circle/Schedule steps silently waste on a Lead; design the checkout
   accordingly (same caveat as [course-cohort](../generic/generic-08-course-cohort.md)).
3. **In-course momentum** (configured once on the LMS structure): **TRIGGER: Module
   Completed** → Send Email to Target (encouragement + what the next module
   unlocks). **TRIGGER: Module Completed on Module 4** → the **mastermind upsell
   email** with a Click-to-Trigger personalized link → fires the "Join Mastermind"
   Auto-Template → the prospective member buys the Subscription Plan.
4. **TRIGGER: Subscription Paid** (mastermind - 1 of the 4 Plan events) → **Add to
   Circle(s): "Mastermind Members"** (the TYPE wristband) · **Grant LMS Product**
   (mastermind content) · **Recurring Invoice Generator** bills $197/mo per cycle ·
   Send Email to Target (mastermind welcome).
5. **Stall rescue - "reminder emails if students fall behind":** Trigger Logic
   daily sweep - IF "Last Activity" Custom Field +14 EQUALS Today → Send Email to
   Target (where they left off + the next module). Staff hear nothing unless it
   persists.
6. **TRIGGER: Course Completed** → **Generate Document** (completion certificate - 
   Document Generator; certificates are Documents, never the proposal machinery) ·
   Send Email to Target (congratulations + certificate) · **Add/Remove Tags**
   ("Completed: Signature Course" - completion-status segmentation for targeted
   marketing) · Email Internal(s).
7. **TRIGGER: Product Completed** → **graduation:** Remove from Circle(s): "Cohort
 - 2026 Spring" + **Add to Circle(s): "Alumni"** **[Circle transition - 
   Dashboard-swap]** · Remove from Schedule: "Module Release" (the
   completion-cancels half) · **Fire Form Cannon(s)** (testimonial/review request)
   → **TRIGGER: Form Submitted (per answer choice)** - rave → public-testimonial
   ask; critique → Email Internal(s) for staff follow-up.
8. **Mastermind lifecycle (subscription machinery, verbatim):** **TRIGGER:
   Subscription Unpaid** → Add to Schedule: "Payment Recovery" (+1/+3/+7 escalating
   dunning) - **TRIGGER: Subscription Paid** re-fires → Remove from Schedule
   (self-managing). **TRIGGER: Subscription Canceled** → the close pairs: Remove
   from Circle(s): "Mastermind Members" · Remove LMS Product (mastermind) · Add to
   Circle(s): "Alumni" (they keep the course alumni experience) · win-back Audience.

## Gates & constraints checklist

- **No Circles for Leads** - the launch portion (link 1) uses only the Marketing
  Audience, Tags, and email; the first Add to Circle(s) fires at purchase (link 2),
  gated on the buyer landing at Prospect-or-higher.
- **No Portal access for Leads** - the Portal invitation rides the purchase set.
- **Schedules are Prospect/Client-only surfaces** - "Module Release" and
  "Payment Recovery" only ever hold post-purchase Targets; the pre-purchase nurture
  is a Drip Sequence, not a Schedule.
- **No Projects before the Client Role** - no Project machinery in this chain.
- **Certificate via Document Generator** - never the proposal machinery.
- **No Subscriber Form proposed** - entry is a Kickoff Form Variant; the
  Audience add is an action, not the Subscriber Form.
- **No invented triggers** - every trigger used is in the documented inventory.

## Configuration notes

- **Configure LMS triggers at the structure level** - Module/Course/Product
  Completed set once on the LMS Product cover every learner in every launch wave.
  The Module 4 upsell hangs on Module 4's own Module Completed, not the
  whole-course trigger.
- **Open/close pairs:** cohort Circle add (link 2) ↔ remove (link 7); "Module
  Release" add ↔ remove at graduation; mastermind Grant LMS Product ↔ Remove on
  cancel; dunning add ↔ remove on recovery.
- **Re-enrollment (a buyer repeating the course):** remove/re-add the "Module
  Release" Schedule - sent steps flag and never refire without the reset.
- **The "Learn" menu follows LMS Product assignment** - Circle Menus govern the
  rest of the navigation. Dashboard priority: cohort Dashboard wins via Circle;
  individual assignment is the escape hatch.

## Template Library shortcuts

- **Launch Drip Sequence Template** (replay → proof → offer arc) loaded into the
  Marketing List rather than hand-written drips.
- Module-release email set and stall-rescue copy as Email Templates.
- **Certificate Document Template** (merge fields: name/course/date); testimonial
  request form (Form Cannon asset); cohort Dashboard layout, cloned per wave.

## Author hints (for cross-account sharing)

- **LMS Products:** the signature course (8 Modules - annotate that Module 4
  carries the upsell trigger) and the mastermind product.
- **Circles:** "Cohort - <wave>", "Mastermind Members", "Alumni".
- **Subscription Plan:** mastermind at $197/mo - annotate that its 4 event
  Automations carry the whole mastermind lifecycle.
- **Custom Fields:** "Enrollment Date" + "Last Activity" (both date type).
- **Schedules:** "Module Release" (+7d weekly off Enrollment Date), "Payment
  Recovery" (+1/+3/+7).
- **Generators:** Document Generator + certificate Template, Recurring Invoice
  Generator, Drip Sequence Template (launch).
- **Tags:** the completion-status segmentation set. **Auto-Templates:** "Join
  Mastermind" (behind the Click-to-Trigger link), win-back for canceled members.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
