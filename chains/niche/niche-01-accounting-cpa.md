# Niche chain 01: Accounting / CPA

- Purpose: A worked example of how to set up SuiteDash for an accounting or CPA practice.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the practice actually works.

> **Based on:** [date-anchored-event](../generic/generic-06-date-anchored-event.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

Like every chain, this is a best-practice example - gravity, not rails. A firm's stated season process always wins; shorten, reorder, or amputate links to match it.

Fits CPA / tax / bookkeeping practices: seasonal deadline-driven work (the canonical wedding pattern aimed at April 15), annual re-enrollment of the same client base, plus ongoing monthly engagements billed on a cycle. B2B-heavy: one owner with several entities - the canonical Company + Primary Contact + Profile Switcher account.

## The niche delta

- **Entry point:** Kickoff Form ("what services do you need?"). Per-answer-choice TYPE Circle assignment at the door - Mike's canonical accountant example: a "Tax Prep" Circle, a "Bookkeeping" Circle, a "Payroll" Circle; **the same client may be in all three**, each TYPE Circle carrying its own Dashboard, Pages, and Generators.
- **Entity structure (crm-model.md's CPA use case, verbatim shape):** business clients are **Companies** - Invoices and Projects assigned to the Company, paid from a Company bank account; the **Primary Contact** interacts AS the Company ("companies don't have fingers"); one person can be Primary Contact for **many** Companies and flips between entities - and their own personal return - via the **Profile Switcher**, under the encapsulation guarantee (no crossing of assets, no data leakage between profiles). The personal 1040 lives on the individual Contact record.
- **Based-On Date anchors:** (1) the "Filing Deadline" Custom Field (date type - March 15 vs. April 15 per entity) - the negative-Relative-Date engine for the document chase and the prep timeline. (2) Trigger Logic **Specific Date Each Year** (e.g., January 15) - the firm-wide season-kickoff sweep. (3) date-added for engagement-letter reminders.
- **Industry triggers/actions:** Proposal Approved on the blueprint Proposal (the conversion - enforced on a proposal, [architect-mindset](../../satellites/architect-mindset.md) §19); Document Fully Signed (Contact) on the engagement-letter Contract Template (onboarding starts - it does not convert); **Send File Request** (W-2s, 1099s, receipts, prior returns); Phase Completed per prep step (drives client updates AND the internal season board); Recurring Invoice Generated/Paid for monthly engagements; Trigger Logic daily sweeps for the annual cycle.
- **STEP Circles (season position):** "Tax Prep Step 1 - Documents", "Tax Prep Step 2 - Preparation", "Tax Prep Step 3 - Review", "Tax Prep Step 4 - Client Approval", "Tax Prep Step 5 - Filing" - the circles.md "Payroll Step 1" naming model. Phase Completed triggers swap the wristband; a staff Dashboard with one **CRM Filter Block per step Circle** is the firm's live season workload board (the pipeline-dashboard pattern).
- **Shared ladder (funnel side):** "New Prospect" → "Proposal Sent" → the service's own step Circles → "Alumni". A new Client goes straight from "Proposal Sent" into the first step Circle of their service; there is no in-between "client" rung, and no Circle name is ever built on the word Active ([architect-mindset](../../satellites/architect-mindset.md) §18 - Active and Inactive are a Client status in the platform). **Stated deviation:** the five named "Tax Prep Step N" Circles replace a single "In Delivery" wristband during season - season position needs per-step granularity, and the pipeline-dashboard pattern requires one Circle per step.
- **Compliance notes:** engagement letters are Documents (an eSigned audit trail via Document Fully Signed triggers); File Requests keep sensitive documents out of email; Circle isolation means no client ever sees another client - members are invisible to each other by design.

## The daisy chain (niche-adapted)

0. **[Intake decision]** The Kickoff Form Variant's Unknown-Target face brings the prospective client in at the **Prospect Role** - Circles, Schedules, and the proposal machinery unlock immediately. The exact form-intake Role setting is not yet confirmed; confirm the mechanism before building link 0 verbatim. The services question (Individual Tax / Business Tax / Bookkeeping) carries per-answer-choice Automations.
1. **TRIGGER: Form Submitted** → Send Email to Target (received + consultation booking link) · Email Internal(s) (new-inquiry alert) · Set Coordinator (intake) · **Add to Circle(s): "New Prospect"** **[Circle transition - entry]** · per-answer **Add to Circle(s): TYPE Circle(s)** · Apply Follow-Up Generator(s) (consultation chase).
2. **Consultation → proposal:** qualified → **Dynamic Proposal Generator** → a Direct Proposal with the service tiers · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Proposal Sent"** **[Circle transition - Dashboard-swap]** · Add to Schedule: "Proposal Follow-Up" **[Based-On Date anchor: date added]** (+3/+7/+14 self-managing cadence). **TRIGGER: Proposal Rejected** → Add/Remove Tags, Email Internal(s), Add to Marketing Audience (next-season nurture).
3. **TRIGGER: Proposal Approved** (on the blueprint Proposal - build-once) → **Convert to Client** **[Role transition - enforced on a proposal, because a proposal can become an invoice the person pays at once, and only a Client sees invoicing ([architect-mindset](../../satellites/architect-mindset.md) §19); REQUIRED before any Project]** · **Remove from Circle(s): "Proposal Sent"** · Send Portal Access Invitation Email · Set Coordinator (the assigned CPA - staged handoff) · **Generate Document** (the engagement letter - merged data, eSigning) · Add to Schedule: "Engagement Letter Reminder" (the same self-managing shape).
4. **TRIGGER: Document Fully Signed (Contact)** (once on the Contract Template) → Remove from Schedule: "Engagement Letter Reminder" (close pair) · Email Internal(s) (letter signed - work can start) → link 5's onboarding fires in the same stack. **No Convert to Client here:** the person has been a Client since link 3. A Convert to Client on the engagement letter belongs only in a design with no proposal before it, or where the firm asks for it ([architect-mindset](../../satellites/architect-mindset.md) §19).
5. **Onboarding forks by TYPE Circle:**
   - **Tax Prep:** **Set Custom Field Value** ("Filing Deadline") · **Add to Schedule: "Tax Season Chase"** **[Based-On Date anchor: the Custom Field]** - **-90d** document request · **-60d** nudge · **-30d** firm reminder · **-7d** final call · **Send File Request** (W-2s, 1099s, receipts, prior returns) · **Apply Project Generator: "Tax Prep"** (Phases: Document Collection → Preparation → Review → Client Approval → Filing; Task due dates as negative Relative Dates swiveling off the Filing Deadline) · **Add to Circle(s): "Tax Prep Step 1 - Documents"**.
   - **Bookkeeping (the subscription-service half):** **Recurring Invoice Generator** assigned to the Target - or to the "Bookkeeping" TYPE Circle so one blueprint bills every member per cycle · **Recurring Task Generator** ("Blueprint Tasks") spawns each month's close Tasks, advancing itself · Apply Folder Generator (the client's file structure).
   - **Entities:** Invoices and Projects assigned to the **Company**; the Primary Contact works AS each Company via the Profile Switcher; personal returns ride the individual Contact.
6. **[Season in flight]** **TRIGGER: Phase Completed** (Document Collection) → **Remove from Schedule: "Tax Season Chase"** (documents in - the chase stops itself - the self-managing pattern) · STEP Circle swap to "Tax Prep Step 2 - Preparation" · Send Email to Target (status note). Each later Phase Completed swaps the wristband again; the staff season board (CRM Filter Blocks) tracks every return live.
7. **Filed:** final Phase Completed → Send Email to Target (filed confirmation + copy delivered to the Shared Folder) · **TRIGGER: Generated Project Completed** (on the Generator) → all "Tax Prep Step N" Circles off · Add/Remove Tags ("filed-20XX").
8. **The annual cycle (two documented engines - pick per firm):**
   - **Trigger Logic sweep:** IF Today's Date EQUALS **Specific Date Each Year** (e.g., January 15), scoped to the "Tax Prep" Circle → fires the **"New Season Re-Enroll" Auto-Template** on every member: **Set Custom Field Value** (the new Filing Deadline - the Based-On Date re-anchors) → **Remove from Schedule → Add to Schedule** (the remove/re-add rule - scheduled steps flag once sent and never refire unless reset) → **Apply Project Generator** (a fresh, correctly-dated season Project; the blueprint never changes).
   - **Renewal drip:** a "Tax Clients" Marketing Audience + Drip Sequence Template timed toward season (the niche's annual renewal drip); the bite re-enters through link 1's Known-Target face - identity resolution keeps one record.
9. **Bookkeeping ongoing:** **TRIGGER: Recurring Invoice Generated** → Send Email to Target ("invoice ready") · **Recurring Invoice Paid** → receipt / quiet Create Note. Offboarding: Remove from Circle(s): "Bookkeeping" - if the Generator targets the Circle, future cycles stop with the wristband (verify the coupling is intended - one action closing two loops).

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 3, Proposal Approved) precedes every Apply Project Generator (links 5, 8).
- **No Circles for Leads · no Portal for Leads · Schedules Prospect/Client-only** - Prospect-at-intake design; the Portal invitation waits for Client (link 3).
- **Engagement letters via Document Generator** - the proposal machinery presents only.
- **No invented triggers** - "tax season approaching" is not an Automation Opportunity; the annual engine is documented Trigger Logic (Specific Date Each Year, daily sweep) plus Schedules. The inventory has **no recurring-invoice-failed trigger** - if monthly-engagement dunning is required, ride the documented Subscription Plan events instead of asserting one.
- **Plan gates** - Send SMS chase steps require Twilio; no Custom Menu dependency in the base chain.

## Configuration notes

- **The remove/re-add rule is this chain's load-bearing note** - the client base re-enrolls *every year*: Set Custom Field Value alone does NOT reset a Schedule; the remove/re-add pair does. Write it into the recipient-facing notes - silent non-resending is the classic failure.
- **Firm-wide anchor vs. per-client anchor:** Specific Date Each Year (Trigger Logic) suits the season-kickoff sweep; the "Filing Deadline" Custom Field suits per-entity deadlines (March 15 vs. April 15) and the chase Schedule. Both are documented date sources - use each where it fits.
- **Trigger Logic sweeps run daily** - day-granularity, correct for deadlines, not for hour-precise work.
- **Profile Switcher discipline:** never merge entities to "simplify" - encapsulation is what makes owner-plus-entities safe. Add each Company separately; assign the same person as Primary Contact of each.
- **Build once, at the right surface:** Proposal Approved (the conversion) on the blueprint Proposal; Document Fully Signed on the Contract Template; Generated Project Completed on the Project Generator; Phase Automations inside the Project Template replicate into every season's Project.
- **Open/close pairs:** chase Schedule add ↔ remove at Document-Collection-complete; Proposal Follow-Up add ↔ remove at Approved/Rejected; every STEP Circle add names its removal at the next Phase transition.

## Template Library shortcuts

- The **"Tax Prep" Project Generator + paired Task Template travel together** through the Library - the five-Phase, negative-Relative-Date skeleton installs whole. The chain's biggest shortcut.
- The **engagement-letter Contract Template** and the **intake Kickoff Form** start from Library designs; re-map the services question to the account's TYPE Circles.
- The **renewal Drip Sequence Template** loads into the Marketing List rather than writing drips one by one.

## Author hints (for cross-account sharing)

- **Custom Field REQUIRED:** "Filing Deadline" - Contact or Company Public Custom Field, **date type**. Re-point (a) the chase Schedule's Based-On Date, (b) the Project Generator's Based-On Date, and (c) the re-enroll Auto-Template's Set Custom Field Value at it. The chain's load-bearing hint.
- **Circles expected:** the shared ladder ("New Prospect", "Proposal Sent", "Alumni") + TYPE Circles per the firm's services + the five "Tax Prep Step N" Circles - annotate the Dashboard / CRM Filter Block pairing for each.
- **Generators expected:** Dynamic Proposal Generator (service tiers), Document Generator + engagement-letter Contract Template, Project Generator + Task Template, Recurring Invoice Generator (annotate whether it targets individuals or the "Bookkeeping" Circle), Recurring Task Generator (monthly close), Drip Sequence Template (renewal), Follow-Up Generator (consultation chase).
- **Schedules expected:** "Proposal Follow-Up", "Engagement Letter Reminder", "Tax Season Chase" - annotate the -90/-60/-30/-7 Relative Dates.
- **Auto-Templates expected:** "New Season Re-Enroll" - the four moves (Set Custom Field Value → Remove from Schedule → Add to Schedule → Apply Project Generator) with the remove/re-add rule spelled out for recipients.
- **Entity note:** annotate the assumed Company / Primary Contact structure; recipients re-map to their own client base.


## What stays with a person

- Deciding whether to take on a client.
- Preparing, reviewing, and filing the return.
- Answering tax questions and notices.

## Next

- [Niche chain index](index.md)
- Related: [niche chain 21, Tax Preparation](niche-21-tax-preparation.md) and [niche chain 06, Bookkeeping](niche-06-bookkeeping.md)
