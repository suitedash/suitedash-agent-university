# Niche chain 12: Construction / Property

- Purpose: A worked example of how to set up SuiteDash for a contractor, remodeler, or property manager.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [date-anchored-event](../generic/generic-06-date-anchored-event.md)

## When this chain fits

**Gravity, not rails** - a best-practice example, never an override; a contractor's stated process always wins. A trades or home-services business sells quoted, multi-week jobs: a homeowner describes the work, gets an on-site Estimate visit, signs a contract, pays a deposit, and the job runs Phase-by-Phase with milestone billing (30/30/30/10) - then a one-year warranty tail carries reviews, referrals, and the next job.

## The niche delta

- **Entry point:** the **Kickoff Form** ("describe the work" + photos + "Desired Start Date") at the **Prospect Role** - the Estimate visit is booked downstream from the acknowledgment email. (Single-door variant: the **Booking Form** folds intake + visit booking into one submission.)
- **The Estimate is the sales asset:** the **OD Estimate Generator** (On-Demand) is the automation path - line items for materials and labor, and **TRIGGER: Estimate Converted** (approved + converted to invoice) is the documented close signal. A good/better/best presentation may use the Dynamic Proposal Generator instead; both doors converge at the contract link.
- **TYPE Circles (industry client types):** "Job: Kitchen", "Job: Bath", "Job: Addition", "Job: General/Repair" - the job-type wristband routes the homeowner to the matching per-type Project Generator (each carries its own Phase skeleton). The same homeowner collects several over the years.
- **STEP Circles:** shared ladder - "New Prospect" → **"Estimate Sent"** (stated deviation from "Proposal Sent": the industry's sales asset is the Estimate; naming the wristband after the real asset keeps the staff pipeline Dashboard truthful) → "Deposit Due" (contract signed, deposit not yet paid - the step, named for what it waits on) → "In Delivery" (job in production) → "Alumni" (warranty audience).
- **Based-On Date anchors (two):** (1) **"Desired Start Date"** Custom Field (date type), collected at intake - the Project Generator's Based-On Date, so Permits/Demo/Rough-In Tasks land as Relative Dates swiveling off the real start. (2) **"Warranty Start Date"**, stamped at completion - feeds the warranty Schedule and the anniversary Trigger Logic.
- **Industry triggers/actions:** Estimate Converted (#3); Appointment Booked/Completed (the site visit, Dynamic Schedule reminders); **Phase Completed** inside Project Template Phase Automations = the milestone-billing surface (configured once, replicated into every generated Phase); Generated Project Completed (warranty onboarding); **Trigger Logic date sources** - Custom Field Date Each Year (warranty anniversary) and Custom Field date plus/minus offset (expiry warning); **Email External(s)** for subs/vendors (people outside the platform); Send File Request for job photos.
- **Compliance notes:** the contract rides **Generate Document** (Document Generator, merged data + eSigning) after Estimate approval - never the proposal machinery; lien waivers and change orders are Documents too. Deposit money lands before any Project exists (the gate).

## The daisy chain (niche-adapted)

0. **[Intake decision]** Kickoff Form, Unknown-Target face → **Prospect Role** (intake-Role mechanism caveat, as in [service-funnel](../generic/generic-01-service-funnel.md)). The form's date question writes "Desired Start Date" - the Based-On Date is stamped before anything fires. Known-Target face: a returning homeowner skips qualification and jumps to link 2.
1. **TRIGGER: Form Submitted** (per-answer-choice on job type) → Send Email to Target (acknowledgment + site-visit booking link) · Email Internal(s) · Set Coordinator (estimator) · **Add to Circle(s): "New Prospect"** + job-type TYPE Circle **[Circle transition - entry]** · Apply Follow-Up Generator(s) (book-the-visit chase) · Create Note (work description + photos on the record).
2. **[Site visit]** **TRIGGER: Appointment Booked** → **Add to Schedule: "Site Visit Reminders" (Dynamic Schedule)** **[Based-On Date anchor: the platform passes the booking's date/time - BoD + Time Zone dynamically applied, not editable]** (-1d confirm, day-of Send SMS - Twilio plan gate). **TRIGGER: Appointment Completed** → the estimator's 3-click **"Send Estimate" Auto-Template** → **OD Estimate Generator** fires → **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Estimate Sent"** · **Add to Schedule: "Estimate Follow-Up"** **[Based-On Date anchor: date added - +3d/+7d/+14d self-managing; Estimate Converted removes them]**.
3. **TRIGGER: Estimate Converted** (approved + converted to invoice - the documented close) → **Remove from Schedule: "Estimate Follow-Up"** (silence on success) · **Generate Document** (the contract + scope, merged Target data, eSigning) · **Add to Schedule: "Contract Reminder"** (same self-managing shape).
4. **TRIGGER: Document Fully Signed (Contact)** (on the Contract Template - build-once) → **Convert to Client** **[Role transition - REQUIRED before any Project exists]** · Remove from Schedule: "Contract Reminder" · **Remove from Circle(s): "Estimate Sent" + Add to Circle(s): "Deposit Due"** · Send Portal Access Invitation Email · Set Coordinator (handoff: estimator → production lead - the staged-Coordinator pattern) · **On-Demand Invoice Generator** (30% deposit).
5. **TRIGGER: Invoice Paid** (the deposit - money confirmed on a LATER documented trigger than link 4's conversion, so the gate can't be crossed by stack-ordering accidents) → **Apply Project Generator** **[Based-On Date anchor: "Desired Start Date" Custom Field]** - the paired Task Template carries the niche Phases (Permits & Planning → Demo → Rough-In → Framing → Finishes → Final Inspection → Punch List), every Task due date a Relative Date swiveling off the start date · Apply Folder Generator (job file tree) · **Remove from Circle(s): "Deposit Due" + Add to Circle(s): "In Delivery"** · Send Email to Target (what to expect) · Email Internal(s) (kickoff) · Email External(s) (subs/vendors - schedule notice).
6. **[Milestone billing - Project Template Phase Automations, build-once]** **Phase Completed (Rough-In)** → On-Demand Invoice Generator (30%) + Send Email to Target (progress note); **Phase Completed (Finishes)** → On-Demand Invoice Generator (30%); **Phase Completed (Punch List)** → On-Demand Invoice Generator (final 10%). Each invoice blueprint is a fixed amount - variable milestone math needs a staff edit on generation or per-tier Generators. **Invoice Paid** on each → Email Internal(s) (money logged).
7. **TRIGGER: Generated Project Completed** (on the Generator - covers every job) → **Set Custom Field Value** ("Warranty Start Date") date-write mechanics unpinned - staff stamps it inside the "Closeout" Auto-Template habit · **Add to Schedule: "Warranty Care"** **[Based-On Date anchor: date added = completion - the documented-certain anchor; +30d check-in, +6mo, +11mo pre-expiry touches]** · **Remove from Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** · **Fire Form Cannon(s)** (review form - **TRIGGER: Form Submitted** per answer choice: delighted → referral-ask email + Tags `advocate`; unhappy → Email Internal(s) + Apply Follow-Up Generator(s) for service recovery) · Add to Marketing Audience (seasonal-maintenance Drip).
8. **[Warranty tail - Trigger Logic daily sweeps]** IF Today's Date EQUALS "Warranty Start Date" **Custom Field Date Each Year** → "Warranty Anniversary" Auto-Template (Send Email to Target - annual check-in + maintenance offer; Email Internal(s)). IF Today's Date EQUALS "Warranty End Date" **minus 30** (Custom Field date plus/minus offset - both documented date sources) → "Warranty Expiring" Auto-Template (offer a paid maintenance plan via Checkout Form link). **Next job / re-enrollment:** the "Re-Enroll" Auto-Template - Set Custom Field Value (new start date) → **Remove from Schedule → Add to Schedule** → Apply Project Generator - the documented remove/re-add rule; write it into the recipient-facing notes, silent non-resending is this chain's classic failure.

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 4, signed contract) strictly precedes Apply Project Generator (link 5, paid deposit), on different documented triggers.
- **No Circles for Leads** - intake sets Prospect before the first Add to Circle(s); no Circle is ever aimed at a Lead.
- **No Portal access for Leads** - the invitation rides link 4 (post-signature).
- **Schedules are Prospect/Client-only surfaces** - "Estimate Follow-Up"/"Contract Reminder" hold Prospects (legal); "Site Visit Reminders" and "Warranty Care" hold Prospect-or-Client per the same intake decision.
- **Contracts via Document Generator** - the Estimate prices, the Document signs; a Dynamic Proposal Generator, if used at all, only presents.
- **No invented triggers** - Form Submitted (#53), Appointment Booked/Rescheduled/Canceled/Completed (#48-51), Estimate Converted (#3), Document Fully Signed (Contact) (#44), Invoice Paid (#1), Phase Completed (#27), Project Generated (#30), Generated Project Completed (#31), Trigger Logic (#72) - all documented.
- **Plan gates** - Send SMS (visit reminders) requires Twilio; flag it or keep reminders email-only.

## Configuration notes

- **Estimate vs. Proposal - pick per job:** line-item-accurate quotes ride the OD Estimate Generator (Estimate Converted is the documented close anchor); option-presenting pitches ride the Dynamic Proposal Generator. Both converge at link 3's contract - never let the contract ride the proposal machinery.
- **Milestone invoice amounts:** Generator blueprints are preconfigured and fixed - standard 30/30/30/10 tiers work as separate Generators; genuinely variable amounts need a staff edit before send. State this to the customer rather than promising computed billing.
- **Dynamic vs. Direct Schedules:** the site visit uses a Dynamic Schedule (BoD passed per booking); "Estimate Follow-Up"/"Contract Reminder"/"Warranty Care" use BoD = date added. Don't fake appointment-relative timing with a Direct Schedule + Custom Field.
- **Reschedule handling:** Appointment Rescheduled → the documented **Remove from Schedule + Add to Schedule** pair; whether re-adding re-captures the new date/time as BoD is unpinned ([automation-model](../../satellites/automation-model.md)).
- **"Desired Start Date" moves:** Set Custom Field Value re-anchors the Task structure automatically; already-running Schedules do NOT self-heal - same remove/re-add reset.
- **Job photos:** intake upload, or Send File Request mid-workflow (pre-inspection, progress, final walk-through).
- **Subs/vendors are Externals, not CRM Targets** - Email External(s) reaches them without creating Contact records; per-event recipient lists are a per-Automation edit habit.

## Template Library shortcuts

- Kickoff Form design (work-description + photo upload + date question) and the Estimate layout.
- **Project Generator + Task Template travel together** - the 7-Phase Relative-Date skeleton installs instead of rebuilding.
- Contract Document Template, review-form design, seasonal-maintenance Drip Sequence Template.
- Reminder email/SMS copy (-1d visit, +3/+7/+14 estimate chase, warranty set) from Email Templates.

## Author hints (for cross-account sharing)

- **Custom Fields REQUIRED:** "Desired Start Date" (date type - re-point the form question AND the Project Generator's Based-On Date at it), "Warranty Start Date" + "Warranty End Date" (re-point the two Trigger Logic sweeps).
- **Circles expected:** TYPE "Job: Kitchen/Bath/Addition/General" (+ the per-type Project Generator each routes to); STEP "New Prospect", "Estimate Sent" (stated deviation), "Deposit Due", "In Delivery", "Alumni".
- **Generators expected:** OD Estimate Generator, Document Generator + Contract Template, On-Demand Invoice Generator ×4 (deposit/rough-in/finishes/completion), Project Generator + paired Task Template per job type, Folder Generator.
- **Schedules expected:** "Site Visit Reminders" (Dynamic), "Estimate Follow-Up", "Contract Reminder", "Warranty Care" (+30d/+6mo/+11mo).
- **Auto-Templates expected:** "Send Estimate" (3-click from the completed visit), "Closeout", "Re-Enroll", "Warranty Anniversary", "Warranty Expiring".
- **Staff fields:** Coordinator/Salesperson re-point to recipient staff (estimator vs. production lead split annotated).


## What stays with a person

- Site visits, design, pricing, and change order pricing.
- The physical work and inspections.
- Choosing vendors for repairs.

## Next

- [Niche chain index](index.md)
