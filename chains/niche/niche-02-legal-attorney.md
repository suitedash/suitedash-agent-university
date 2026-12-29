# Niche chain 02: Legal / Attorney

- Purpose: A worked example of how to set up SuiteDash for a law firm.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the firm actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [date-anchored-event](../generic/generic-06-date-anchored-event.md)

## When this chain fits

Like every chain, this is a best-practice example - gravity, not rails. A firm's stated intake and case-management process always wins; shorten, reorder, or amputate links to match it.

Fits firms selling matter-based work - personal injury, family law, estate planning - where a prospective client inquires, passes a human conflict/fit review, signs a fee agreement, and the matter runs through Phases against hard legal deadlines (statute of limitations, court dates) with heavy document flow in both directions.

## The niche delta

- **Entry point:** Kickoff Form describing the matter (the personal-injury shape: injury + circumstances). **Qualification is human by design** - conflict checks and case review are attorney judgment, so the "Accepted" transition rides a staff-fired 3-click Auto-Template, not per-answer auto-qualification. Stated reason: legal-ethics screening cannot be delegated to form answers.
- **Niche assets:** the fee agreement / engagement letter rides **Generate Document** (contracts never ride the proposal machinery); detailed-intake **Update Forms** (accident details, medical-records authorizations, insurance information) fire mid-workflow at the now-Known Target; **Send File Request** collects medical bills, police reports, and photos.
- **TYPE Circles (practice area):** "PI Cases", "Family Law", "Estate Planning" - a client with several matters may hold several at once (permissions are additive). Assigned per-answer-choice at the intake form.
- **STEP Circles:** the shared ladder - "New Prospect" (in intake review), "In Delivery" (fee agreement signed, matter open - the same signature does both), "Alumni" (matter closed). **Stated deviation:** no "Proposal Sent" - many firms run consultation → fee agreement directly; if the firm proposes engagement terms first, insert the shared "Proposal Sent" between links 1 and 3 unchanged.
- **Based-On Date anchors:** (1) the "Statute Deadline" Custom Field (date type) - the wedding pattern inverted: the anchor is a date to *never* reach, so all the weight rides on **negative Relative Dates** (-120d/-90d/-30d warnings). (2) "Court Date" Custom Field(s) - rescheduled often, so the remove/re-add rule governs them. (3) date-added-to-Schedule for the fee-agreement reminder.
- **Industry triggers/actions:** Document Fully Signed (Contact) on the fee-agreement Contract Template; Phase Completed on the matter Project (drives the niche's periodic status updates); the **Accumulating Invoice Generator** (triggers #6/#7) for hourly matters - the documented "running tab" that rolls accumulated items into one invoice per cycle and resets empty; the On-Demand Invoice Generator for contingency settlement disbursement.
- **Confidentiality (a Circle-isolation showcase):** Circle members are invisible to each other - members of the same Circle cannot message or even learn that other members exist; a Shared Folder removed with the wristband **vanishes completely**. Never design member-facing community features for a firm: the isolation default IS the confidentiality posture. Pair with Custom Field Categories linked to Circles so sensitive fields surface only under the right wristband.

## The daisy chain (niche-adapted)

0. **[Intake decision]** The Kickoff Form Variant's Unknown-Target face brings inquiries in at the **Prospect Role** - unlocking Circles, Schedules, and the sales/Document machinery immediately. The exact form-intake Role setting is not yet confirmed; confirm the mechanism before building link 0 verbatim (fallback: an intake stack that converts early). Assign the intake Coordinator here.
1. **TRIGGER: Form Submitted** → Send Email to Target (received + consultation booking link) · Email Internal(s) (intake team alert) · Set Coordinator (intake paralegal) · **Add to Circle(s): "New Prospect"** **[Circle transition - entry]** · per-answer-choice **Add to Circle(s): the TYPE practice-area Circle** · Apply Follow-Up Generator(s) (consultation chase +2d/+5d) · Create Note (matter summary on the record). **[Decision point - human]** conflict check + case review: decline → Add/Remove Tags ("declined") + a polite email; accept → the "Accepted - New Matter" Auto-Template fired in 3 clicks from the Contact Dashboard.
2. **Consultation:** booked via the form's link (a Booking Form Variant door, or staff-scheduled) → **TRIGGER: Appointment Booked** → Dynamic Schedule reminders (BoD + Time Zone passed per booking, not editable): -2d prep, day-of. **TRIGGER: Appointment Completed** → the attorney's accept/decline moment (same Auto-Template fork as link 1).
3. **"Accepted - New Matter" Auto-Template fires** → **Generate Document** (the contingency fee agreement / engagement letter - merged Target data, out for eSigning) · **Add to Schedule: "Fee Agreement Reminder"** **[Based-On Date anchor: date added]** (+3d/+7d nudges - the self-managing shape; signature will fire the removal) · Set Coordinator (the responsible attorney - the staged-Coordinator handoff) · **Set Custom Field Value** ("Statute Deadline", when known at acceptance).
4. **TRIGGER: Document Fully Signed (Contact)** (configured once on the Contract Template - build-once) → **Convert to Client** **[Role transition - REQUIRED before any matter Project exists]** · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "In Delivery"** **[Circle transition - Dashboard-swap to the client experience]** · **Remove from Schedule: "Fee Agreement Reminder"** (close pair - reminders die on signature) · Send Portal Access Invitation Email.
5. **TRIGGER: (same signature stack)** → **Apply Project Generator: "Matter Lifecycle"** (Phases: Investigation → Medical Treatment Tracking → Demand Package → Negotiation → Litigation; Task Template due dates as Relative Dates swiveling off the Based-On Date = the "Statute Deadline" Custom Field, so the -180d file-suit checkpoint lands correctly per matter) **[Based-On Date anchor]** · Apply Folder Generator (the matter file structure) · **Fire Form Cannon(s)** → the detailed-intake Update Forms · **Send File Request** (medical bills, police reports, photos).
6. **The statute watchdog:** Direct Schedule "Statute Watch" - Based-On Date = the "Statute Deadline" Custom Field: **-120d** Email Internal(s) (posture review) · **-90d** escalation to the supervising attorney · **-30d** final warning + Email Internal(s) (managing partner). Close pair: filing or resolution fires **Remove from Schedule**. Court dates ride additional Custom Field dates with their own short Direct Schedules.
7. **[Matter mid-flight]** Project Template Phase Automations (built once, replicated into every matter) carry the status updates: **Phase Completed** → Send Email to Target (a plain-language status note); **Task Completed** → internal nudges. Hourly matters: the Accumulating Invoice Generator accumulates billable work; **TRIGGER: Accumulating Invoice Generated** → Send Email to Target (statement); **Accumulating Invoice Paid** → receipt.
8. **Resolution (a human moment - no settlement trigger exists in the inventory):** staff fires the 3-click "Settlement" Auto-Template → **Generate Document** (the settlement disbursement documentation - the niche's closing paperwork) · **On-Demand Invoice Generator** (contingency fee + costs) · **TRIGGER: Invoice Generator Paid** → **Change Project Status** (Complete).
9. **TRIGGER: Generated Project Completed** (on the Generator - covers every matter it spawns) → **Remove from Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** **[Circle transition - post-engagement surface]** · Send Email to Target (wrap + review/referral ask) · Apply Follow-Up Generator(s) (+30/+90 check-ins) · Email Internal(s) (closeout).

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 4) strictly precedes Apply Project Generator (link 5), ordered inside one trigger stack.
- **No Circles for Leads · no Portal for Leads · Schedules Prospect/Client-only** - intake (link 0) sets the Prospect Role before any Circle or Schedule action; the Portal invitation waits for Client (link 4).
- **Contracts via Document Generator, never the proposal machinery** - the fee agreement and the disbursement documents are Documents; if the firm adds a proposal step it is a Dynamic Proposal Generator presentation only.
- **No invented triggers** - "settlement reached," "court date arrived," and "deadline approaching" are NOT Automation Opportunities; deadlines run on Direct Schedules + Relative Dates, and the settlement handoff is the documented 3-click manual path.
- **Plan gates** - Send SMS steps require Twilio; the base chain has no Custom Menu dependency.

## Configuration notes

- **Court dates move - the two-half rule:** Set Custom Field Value re-anchors the Project's Relative-Date Tasks instantly, but Schedules do NOT self-heal - sent steps won't refire and elapsed steps won't re-time. Whether remove/re-add re-captures a new Based-On Date on a Dynamic Schedule is not yet confirmed; the Direct-Schedule remove/re-add pair is the documented-safe reset. Package "Court Date Moved" as one Auto-Template: Set Custom Field Value → Remove from Schedule → Add to Schedule.
- **Remove/re-add re-enrollment (repeat matters):** a returning client with a new matter needs the Schedule reset pair plus a fresh Project Generator application - scheduled steps flag once sent and never refire otherwise.
- **Build once, at the right surface:** Document Fully Signed (Contact) on the Contract Template; Generated Project Completed on the Project Generator; Phase/Task Automations inside the Project Template replicate into every matter.
- **Open/close pairs:** "Fee Agreement Reminder" add ↔ remove on signature; "Statute Watch" add ↔ remove on filing/resolution; every Circle add names its later removal.
- **Dashboard-swap mechanics:** step Dashboards ride the ladder Circles; priority logic (individual > Circle/Team > Role > Fallback) means no Role assignment fights them.
- **Billing by fee model:** hourly matters → Accumulating Invoice Generator; contingency matters → nothing billed until link 8's On-Demand Invoice Generator. Both documented - pick per TYPE Circle.

## Template Library shortcuts

- The **"Matter Lifecycle" Project Generator + paired Task Template travel together** through the Library - the five-Phase skeleton installs instead of rebuilding.
- The **intake Kickoff Form** and the **fee-agreement Contract Template** start from Library designs; re-map the practice-area question to the account's TYPE Circles.
- Reminder copy (+3/+7 nudges, statute warnings) starts from Email Templates, not blank bodies.

## Author hints (for cross-account sharing)

- **Circles expected:** the shared ladder ("New Prospect", "In Delivery", "Alumni") + the firm's TYPE practice-area Circles - recipients create them and reconnect every Add/Remove action.
- **Custom Fields REQUIRED:** "Statute Deadline" and "Court Date" - Contact Custom Fields, **date type**. Re-point (a) the Project Generator's Based-On Date, (b) the "Statute Watch" Schedule's Based-On Date, and (c) any intake-form date question at them. The chain's load-bearing hint.
- **Generators expected:** Document Generator + fee-agreement Contract Template, Project Generator + Task Template (matter Phases), Accumulating Invoice Generator (hourly), On-Demand Invoice Generator (settlement), Follow-Up Generator (consultation chase).
- **Schedules expected:** "Fee Agreement Reminder", "Statute Watch" - annotate the negative Relative Dates on every step.
- **Auto-Templates expected:** "Accepted - New Matter" (staff 3-click), "Settlement", "Court Date Moved" (the remove/re-add pair written into recipient notes).
- **Update Forms + File Requests expected:** the detailed intake forms and the document-collection request list - recipients rebuild both.


## Confidentiality

Members of the same Circle cannot see or message each other. Do not build client-to-client community features for a firm. Sensitive custom fields can be tied to Circles so they appear only for the right clients.


## What stays with a person

- Conflict checks and the decision to accept a matter.
- Legal advice, filings, and court work.
- Deciding when a matter is resolved.

## Next

- [Niche chain index](index.md)
