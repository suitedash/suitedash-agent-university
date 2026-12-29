# Niche chain 04: Financial Advisors

- Purpose: A worked example of how to set up SuiteDash for a financial advisory practice.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the practice actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [date-anchored-event](../generic/generic-06-date-anchored-event.md)

## When this chain fits

Like every chain, this is a best-practice example - gravity, not rails. An advisory firm's stated process always wins; shorten, reorder, or amputate links to match it.

Fits financial advisory / wealth management practices: a prospective client inquires, meets a complimentary planning session, signs an advisory agreement under compliance discipline, receives a built financial plan - and then the relationship runs on a calendar: quarterly portfolio reviews, annual comprehensive reviews, birthday and anniversary touches, disclosure renewals.

## The niche delta

- **Entry point:** the niche's door is a session booking - a **Booking Form Variant** (complimentary planning session + Kickoff machinery in one submission), or a plain Kickoff Form whose acknowledgment email carries the booking link. Either converges at link 1.
- **Qualification is human by design** - suitability is advisor judgment in a regulated industry; the "Qualified" transition rides a staff-fired 3-click Auto-Template, not per-answer automation. Stated reason: compliance.
- **Niche assets:** advisory agreement + compliance disclosures via **Generate Document** (an eSigned audit trail - Document Fully Signed (Contact) gates everything downstream); the comprehensive financial questionnaire as an **Update Form** (assets, liabilities, income, goals, risk tolerance - mid-workflow, Known Target, the documented-safe mechanism); **Send File Request** for account statements; the plan itself delivered as a merged Document plus Circle-gated planning Portal Pages.
- **TYPE Circles (service level):** "Wealth Management", "Retirement Planning", "AUM Tier 2" style - tiered Dashboards, Pages, and fee Generators per level; a household can hold several.
- **STEP Circles:** the shared ladder - "New Prospect" → "Proposal Sent" → "In Delivery" (the plan build) → and then no STEP Circle at all: the client rests in their TYPE service Circle ("Wealth Management", "Retirement Planning"), whose Dashboard is the ongoing-service experience. **Stated deviation:** "Alumni" fires only on termination (then it runs the offboarding close-set) - an advisory relationship is designed NOT to end, so the TYPE Circle is the resting wristband, and a temporary STEP Circle "Annual Review - Due" marks the review window. No Circle name is ever built on the word Active ([architect-mindset](../../satellites/architect-mindset.md) §18 - Active and Inactive are a Client status in the platform).
- **Based-On Date anchors:** (1) the "Review Anniversary" Custom Field (date type) - stamped at conversion; Trigger Logic **Custom Field Date Each Year** fires the annual review per client. (2) Trigger Logic **Specific Date Each Year** for firm-wide compliance dates (disclosure renewal day, form-filing deadlines). (3) The "Client Since" / birthdate Custom Fields with **Custom Field Date Each Year** for anniversary and birthday touches. (4) date-added for the proposal/agreement reminders.
- **Industry triggers/actions:** Proposal Approved on the blueprint Proposal (the conversion - enforced on a proposal, [architect-mindset](../../satellites/architect-mindset.md) §19); Document Fully Signed (Contact) on the advisory Contract Template (onboarding starts - it does not convert); Appointment Booked/Completed (reviews are meetings - Dynamic Schedules hang reminders off each booking); Recurring Invoice Generated/Paid for quarterly advisory fees; per-answer-choice Form Submitted on the satisfaction Form for the referral fork.
- **Compliance notes:** every advice artifact rides the Document Generator (signed, dated, auditable); disclosures re-deliver on Each-Year Trigger Logic conditions; Circle isolation (members invisible to each other) matches the industry's confidentiality posture. There are no compliance-specific triggers in the inventory - renewals are Schedule/Trigger-Logic driven, never asserted as platform "compliance features."

## The daisy chain (niche-adapted)

0. **[Intake decision]** The Booking Form Variant's Unknown-Target face brings the prospective client in at the **Prospect Role** - Circles, Schedules, and the proposal machinery unlock immediately. The exact form-intake Role setting is not yet confirmed; confirm the mechanism before building link 0 verbatim.
1. **TRIGGER: Form Submitted / Appointment Booked** → Dynamic Schedule reminders (BoD + Time Zone passed per booking, not editable): -3d prep email (what to bring) · -1d reminder · +1d thank-you · Email Internal(s) (advisor alert) · Set Coordinator (advisor) · **Add to Circle(s): "New Prospect"** **[Circle transition - entry]**.
2. **TRIGGER: Appointment Completed** → the advisor's suitability decision: the 3-click "Qualified - Proposal" Auto-Template → **Dynamic Proposal Generator** (service tiers as Circle-tiered content) · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Proposal Sent"** **[Circle transition - Dashboard-swap]** · Add to Schedule: "Proposal Follow-Up" **[Based-On Date anchor: date added]** (+3/+7/+14 self-managing cadence). Declined → Tags + a graceful email.
3. **TRIGGER: Proposal Approved** (on the blueprint Proposal - build-once) → **Convert to Client** **[Role transition - enforced on a proposal, because a proposal can become an invoice the person pays at once, and only a Client sees invoicing ([architect-mindset](../../satellites/architect-mindset.md) §19); REQUIRED before any Project]** · **Remove from Circle(s): "Proposal Sent"** · Send Portal Access Invitation Email · **Set Custom Field Value** ("Client Since" and "Review Anniversary" - stamping the Based-On Date fields) · Set Coordinator (service-team handoff) · **Generate Document** (the advisory agreement + compliance disclosures - merged data, eSigning) · Add to Schedule: "Agreement Reminder" (same self-managing shape). **TRIGGER: Proposal Rejected** → salvage: Email Internal(s), Tags, Add to Marketing Audience (long-game nurture).
4. **TRIGGER: Document Fully Signed (Contact)** (once on the Contract Template) → Remove from Schedule: "Agreement Reminder" (close pair) · Email Internal(s) (agreement signed - onboarding can start) → link 5 fires in the same stack. **No Convert to Client here:** the person has been a Client since link 3 ([architect-mindset](../../satellites/architect-mindset.md) §19).
5. **Onboarding:** **Fire Form Cannon(s)** → the financial-questionnaire Update Form · **Send File Request** (account statements) · Apply Folder Generator · per-service **Add to Circle(s): TYPE Circle(s)** · **Apply Project Generator: "Plan Build"** (Phases: Data Gathering → Analysis → Plan Draft → Presentation → Implementation) · **Add to Circle(s): "In Delivery"**.
6. **Plan delivery:** **TRIGGER: Phase Completed** (Plan Draft) → Email Internal(s) (schedule the presentation meeting) - the meeting books onto the Appointment Generator, its Dynamic Schedule handles reminders; the plan Document (Generate Document, their merged data) presents; the TYPE Circle reveals the planning Portal Pages. **TRIGGER: Generated Project Completed** → **Remove from Circle(s): "In Delivery"** - the TYPE service Circle's ongoing-service Dashboard takes over as the resting experience.
7. **The ongoing-service engine (the date-anchored half):**
   - **Annual comprehensive review:** Trigger Logic - IF Today's Date EQUALS **Custom Field Date Each Year** ("Review Anniversary") → the "Annual Review" Auto-Template fires: **Add to Circle(s): "Annual Review - Due"** (temporary STEP Circle) · Send Email to Target (book your review) · Email Internal(s) (advisor book-work) · **Add to Schedule: "Review Prep"** **[Based-On Date anchor: the anniversary Custom Field]** - **-14d** Fire Form Cannon(s) (updated questionnaire Update Form) · **-7d** Send File Request (current statements). **TRIGGER: Appointment Completed** (the review) → **Remove from Circle(s): "Annual Review - Due"** + Fire Form Cannon(s) (the satisfaction Form).
   - **Quarterly portfolio reviews:** staff-booked Appointments with their Dynamic Schedules, or a Trigger Logic **EVERY** cadence (every 3 Months) re-firing the review-prep set.
   - **Birthday & milestone greetings:** Trigger Logic - Custom Field Date Each Year (birthdate / "Client Since") → Send Email to Target.
   - **Compliance renewal:** Trigger Logic - Specific Date Each Year (the firm's disclosure day) → Generate Document (this year's disclosure) for every member of the TYPE service Circles - re-signed, re-audited.
8. **Feedback → referral:** **TRIGGER: Form Submitted (per answer choice)** on the satisfaction Form → *delighted branch:* the referral ask + **Add to Marketing Audience: "Referral Nurture"** (the niche's referral drip) + Add/Remove Tags ("advocate") · *unhappy branch:* Email Internal(s) (escalation) + Apply Follow-Up Generator(s) (personal recovery) - the client stays out of every referral surface until recovery completes.
9. **Fees:** the **Recurring Invoice Generator** (quarterly advisory billing, assigned per Target or per TYPE Circle) → **TRIGGER: Recurring Invoice Generated** → "invoice ready" · **Recurring Invoice Paid** → receipt. Termination runs the close-set: TYPE Circles off → "Alumni" + exit-survey Form Cannon + Email Internal(s).

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 3, Proposal Approved) strictly precedes Apply Project Generator (link 5).
- **No Circles for Leads · no Portal for Leads · Schedules Prospect/Client-only** - Prospect-at-intake design; the Portal invitation waits for Client (link 3).
- **Agreements and disclosures via Document Generator** - the Dynamic Proposal Generator only ever presents service tiers (link 2).
- **No invented triggers** - "anniversary arrived" and "review due" are not standalone Automation Opportunities; they run on documented Trigger Logic date conditions (Custom Field Date Each Year / Specific Date Each Year) and Schedule Relative Dates.
- **Plan gates** - Send SMS steps require Twilio; Custom Menu Items (if used as extra booking surfaces) require Thrive/Pinnacle - Button Blocks are the plan-safe alternative.

## Configuration notes

- **Each-Year sources are the canonical annual engine:** Custom Field Date Each Year = per-client dates (review anniversary, birthday); Specific Date Each Year = firm-wide dates (disclosure day). Both are documented Trigger Logic date sources - and the sweeps run **daily**, so timing is day-granular (correct for anniversaries).
- **The re-anchor habit:** if a "Review Prep" Schedule must re-run within the same year (rescheduled review), apply the remove/re-add pair - scheduled steps flag once sent and never refire otherwise. Dynamic-Schedule re-anchoring on appointment reschedule is not yet confirmed; staff re-booking + Schedule reset is the documented-safe path.
- **Stamp the anniversary fields at conversion** (link 3's Set Custom Field Value) - every Each-Year condition downstream depends on those fields existing and being filled.
- **Build once, at the right surface:** Proposal Approved (the conversion) on the blueprint Proposal; Document Fully Signed (Contact) on the Contract Template; Generated Project Completed on the Project Generator; the 4 subscription-style billing triggers on the Recurring Invoice Generator cover every child invoice.
- **Open/close pairs:** "Annual Review - Due" add ↔ remove at Appointment Completed; "Proposal Follow-Up" add ↔ remove at Approved/Rejected; questionnaire/statement requests re-issued each cycle, never assumed persistent.
- **Dashboard-swap:** the "Proposal Sent" → "In Delivery" transition swaps the sales-proof experience for the client experience at next login (priority logic: individual > Circle/Team > Role > Fallback).

## Template Library shortcuts

- The **"Plan Build" Project Generator + paired Task Template travel together** through the Library - the five-Phase skeleton installs whole.
- The **advisory-agreement Contract Template** and the **questionnaire Update Form** start from Library designs; re-map fields to the account's Custom Fields.
- The **review-meeting Appointment Generator** (reminders built in) and the **referral Drip Sequence Template** install rather than rebuild.

## Author hints (for cross-account sharing)

- **Custom Fields REQUIRED:** "Review Anniversary", "Client Since", birthdate - Contact Custom Fields, **date type**. Every Each-Year condition re-points at them; note which link-3 action stamps which field. The chain's load-bearing hint.
- **Circles expected:** the shared ladder ("New Prospect", "Proposal Sent", "In Delivery", "Alumni") + the firm's TYPE service-level Circles (the resting wristband) + the temporary "Annual Review - Due" - annotate Dashboard pairings.
- **Generators expected:** Dynamic Proposal Generator (service tiers), Document Generator + advisory Contract Template (+ the disclosure Document), Project Generator + Task Template (Plan Build), Recurring Invoice Generator (quarterly fees), Appointment Generator (review meetings), Follow-Up Generator (recovery), Drip Sequence Template (referral nurture).
- **Schedules expected:** "Proposal Follow-Up", "Agreement Reminder", "Review Prep" - annotate each step's Relative Date and that the Based-On Date is the "Review Anniversary" Custom Field.
- **Auto-Templates expected:** "Qualified - Proposal" (staff 3-click), "Annual Review" (Trigger-Logic-fired), plus the compliance-renewal template behind the Specific-Date-Each-Year condition.
- **Update Forms + File Requests expected:** the questionnaire and the statement requests - recipients rebuild both against their own Custom Fields.


## What stays with a person

- Suitability and the decision to take on a client.
- Advice, plan recommendations, and compliance review.

## Next

- [Niche chain index](index.md)
