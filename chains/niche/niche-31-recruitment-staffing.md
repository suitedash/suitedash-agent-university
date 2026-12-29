# Niche chain 31: Recruitment / Staffing

- Purpose: A worked example of how to set up SuiteDash for a recruitment or staffing business, from the architect library. This niche is not one of the 29 signup niches.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [lead-nurture-to-client](../generic/generic-10-lead-nurture-to-client.md)

## When this chain fits

**Gravity, not rails** - a best-practice example, never an override; a firm's stated process always wins. A recruitment or staffing business is two-sided: **client companies** buy searches (the service-funnel side), and **candidates** move through a Deal Pipeline in parallel (the nurture side). Two Target populations live in the same account with different Circles, Dashboards, and Automations - and the placement's 90-day guarantee period closes the loop into repeat business.

## The niche delta

- **Two populations, two TYPE Circles:** "Hiring Client" (company side) and "Candidate" (talent side) - completely separate Dashboards, Pages, and communications per wristband. Optional discipline Circles ("Candidate: Engineering", "Candidate: Finance") aid matching. A person can hold both - additive memberships make it safe (a placed candidate who later hires).
- **Companies + Primary Contacts for client firms:** the client company is the money trail (invoice the Company; the hiring manager is the **Primary Contact** interacting AS it). **Company-creation-via-form is not yet confirmed** ([entry-points](../../satellites/entry-points.md)) - the documented-certain paths: staff links the Company + Primary Contact after the form lands, Staff Submit for phone-sourced engagements, or Import with an Auto-Template applied inside the wizard (#66).
- **Candidates ride the Prospect Role as a permission level, not a sales judgment** ([crm-model](../../satellites/crm-model.md): don't get caught up in naming - the ladder's limits are what matter). Prospect is what makes Circle membership legal. Candidates never get Projects, Proposals, or invoices; their machinery is Circles, Schedules, Checklists, Forms - and **Deals**.
- **Candidate pipeline = real Deal Stages (the niche signature):** one Pipeline ("Placement") with Stages "Sourced" → "Screening" → "Shortlisted" → "Client Interview" → "Offer" → "Placed". **Deal Moved Between Stages - separate move-in and move-out triggers per Stage** - drives every candidate touch. (Deal Stage vocabulary is legal here: these are actual Deals.)
- **Search delivery = one Project per requisition (client side):** the six search Phases (Job Brief & Strategy → Sourcing → Screening & Shortlisting → Client Interviews → Offer & Negotiation → Placement & Onboarding Support) as the Project Generator's paired Task Template - gated on the client company's Convert to Client.
- **STEP Circles:** shared ladder on the client side ("New Prospect" → "Alumni"; between them the "Hiring Client" TYPE Circle carries the client experience), plus stated deviations for the two parallel positions: **"Search Open"** (a live requisition wristband on the client - additive with "Hiring Client") and candidate-side **"Placed - In Guarantee"** / **"Talent Pool"**. Reason: recruitment tracks two positions at once; the shared ladder is single-lane.
- **Based-On Date anchors:** the **"Guarantee Period" Direct Schedule (BoD = date added = placement date)** carries the +30/+60/+90 check-ins - the documented-certain anchor; "Placement Date" Custom Field (date-write mechanics unpinned) is the display/reporting field and anniversary Trigger Logic source.

## The daisy chain (niche-adapted)

0. **[Intake decisions - TWO Kickoff Forms]** "Hiring Needs" (client side: role, requirements, salary range, timeline - Company intake caveat above; staff links Company + Primary Contact post-submission) and "Candidate Application" (talent side). Both Unknown-Target faces → **Prospect Role** (clients: sales surface; candidates: Circle legality). Known faces skip their respective intake bursts.
1. **[Client side - inquiry]** **TRIGGER: Form Submitted** (hiring-needs form) → **Add to Circle(s): "New Prospect"** + "Hiring Client" TYPE **[Circle transition - entry]** · Set Coordinator (the recruiter who owns the relationship) · Send Email to Target (acknowledgment + kickoff-call booking link) · Apply Follow-Up Generator(s) · Email Internal(s). **TRIGGER: Appointment Booked** → Add to Schedule: "Call Reminders" (Dynamic Schedule - BoD passed per booking).
2. **[Engagement]** **TRIGGER: Appointment Completed** → 3-click **"Send Engagement Agreement" Auto-Template** → **Generate Document** (fee structure - 20-25% terms, Document Generator, eSigning) · **Add to Schedule: "Agreement Follow-Up"** (self-managing; signing removes them).
3. **TRIGGER: Document Fully Signed (Contact)** → **Convert to Client** **[Role transition - the company is now a Client; REQUIRED before any Project]** · **Remove from Circle(s): "New Prospect"** (the "Hiring Client" TYPE Circle now carries the client experience) · Send Portal Access Invitation Email (client Portal: shortlists, interview feedback). **Launch:** *retained* searches - **On-Demand Invoice Generator** (retainer) → **TRIGGER: Invoice Paid** → **Apply Project Generator** ("Search: ‹Role›" - six-Phase Task Template) · Add to Circle(s): "Search Open"; *contingency* searches - the recruiter's 3-click **"Launch Search" Auto-Template** fires the same Project steps right after conversion. Both paths keep conversion on an EARLIER documented moment than the Project - never rely on in-stack ordering for a gated action (the documentation does not say action order inside one trigger stack).
4. **[Candidate side - entry]** **TRIGGER: Form Submitted** (application form) → **Add to Circle(s): "Candidate"** TYPE · **Create a New Deal** (Pipeline "Placement", Stage "Sourced" - or **Deal Generator** for a search-specific blueprint) · Send Email to Target (application received) · Email Internal(s). **Import path:** a sourced-candidate CSV with an Auto-Template applied inside the import wizard fires the same burst per row (documented #66) - the sourcing team's bulk door.
5. **[Pipeline motion - move-in/move-out per Stage]** **Deal Moved Between Stages** drives the candidate journey: move-in **"Screening"** → **Fire Form Cannon(s)** (screening questionnaire; **TRIGGER: Form Submitted** per answer choice - knockout answers → Move Deal to Stage "Nurture" + Tags + Talent Pool Audience; pass → Email Internal(s) to advance) · move-in **"Shortlisted"** → Send Email to Target (you're being presented) + Email Internal(s) (client summary task) · move-in **"Client Interview"** → Send Email to Target (prep + logistics) + Email Internal(s) (coordinate with the Primary Contact) · move-in **"Offer"** → Email Internal(s) (negotiation support) + Apply Follow-Up Generator(s) (offer chase). **Rejection at any Stage** (move-out to "Nurture") → Send Email to Target (graceful decline) + Add to Marketing Audience (Talent Pool Drip) - **salvage is a branch, not an exit** ([lead-nurture-to-client](../generic/generic-10-lead-nurture-to-client.md) doctrine).
6. **[Placement]** Move-in **"Placed"** → **Set Custom Field Value** ("Placement Date") date-write mechanics unpinned - staff stamps it in the same habit · **On-Demand Invoice Generator** (placement fee - fixed blueprint amount; fee = % of salary varies, so per-band Generators or a staff edit before send) · **Add to Schedule: "Guarantee Period"** **[Based-On Date anchor: date added = placement]** on BOTH the placed candidate AND the client's Primary Contact (two independent instances - each Target gets their own run dates, documented Schedule behavior) · **Add to Circle(s): "Placed - In Guarantee"** (candidate Portal reconfigures to onboarding-support content) · Send Email to Target (congratulations + onboarding support).
7. **[Guarantee period + the repeat-business loop]** "Guarantee Period" steps - **+30d / +60d:** Send Email to Target (check-in - both populations' instances fire their own copies) + Email Internal(s) · **+90d (guarantee expires):** **Move Deal to Stage "Guarantee Complete"** · **Remove from Circle(s): "Placed - In Guarantee" + Add to Circle(s): "Talent Pool"** (candidate side) · client side: the Primary Contact's instance fires **Add to Marketing Audience** (repeat-business / referral Drip - the lead-nurture base) + Email Internal(s) (ask for the next requisition - the chain re-feeds itself at link 1). **Guarantee claim (placement fails):** the recruiter's 3-click "Guarantee Claim" Auto-Template → Email Internal(s) + Apply Follow-Up Generator(s) (replacement search) - human judgment, machine execution.
8. **[Weekly client reporting]** **Trigger Logic** EVERY Week (documented cadence units: Day/Week/Month/Year), scoped to Circle **"Search Open"** → Email Internal(s) (the Coordinator compiles the search-status report and sends) - optionally Send Email to Target with a status template. The staff companion: a **pipeline Dashboard with a CRM Filter Block per Deal Stage** (the documented pipeline-dashboard pattern) - the live board the report is compiled from.

## Gates & constraints checklist

- **No Projects before the Client Role** - the search Project fires only after Convert to Client (retained: Invoice Paid; contingency: a later 3-click) - never same-stack ordering reliance.
- **No Circles for Leads** - both populations enter at Prospect; candidates explicitly as a permission level (naming-caveat doctrine cited, not violated).
- **No Portal access for Leads** - Portal invitations (client Portal, optional candidate Portal) ride Prospect-or-higher moments only.
- **Schedules are Prospect/Client-only surfaces** - "Guarantee Period" holds the placed candidate (Prospect) and the Primary Contact (Client); both legal.
- **Contracts via Document Generator** - the engagement agreement signs as a Document; if the firm pitches for retained work, the Dynamic Proposal Generator is the sales-presentation path, never the agreement.
- **Deal Stage vocabulary is legal** - actual Deals on an actual Pipeline; "step" used for everything else.
- **No invented triggers** - Form Submitted (#53, per-answer), Appointment Booked/Completed (#48/#51), Document Fully Signed (Contact) (#44), Invoice Paid (#1), Deal Moved Between Stages (#40), Trigger Logic (#72) - all documented.
- **Company-via-form intake unpinned** - the staff-link habit, Staff Submit, or Import (#66) are the documented-certain paths.

## Configuration notes

- **Configure Stage triggers ON the Stages (or the Deal Generator)** - build-once-run-many; every Deal moving through inherits them. Instance-level Deal Automations are for bespoke searches only.
- **Two-population hygiene:** TYPE-Circle filtering on every staff grid; the CRM Filter Block Dashboard per Stage / per "Search Open" Circle is the recruiter's home screen.
- **Two Schedule instances, one blueprint:** adding "Guarantee Period" to both populations is two independent materializations - annotate which steps make sense per audience (candidate check-in copy ≠ client check-in copy: consider two Schedules if the copy diverges).
- **Fee variability:** placement-fee invoices are fixed blueprints - per-salary-band On-Demand Invoice Generators, or staff adjusts the generated invoice before send. State it; never promise computed billing.
- **Candidate Portal is optional** - many firms keep candidates email-only (friction removal). Both are legal at Prospect; decide per firm.
- **Identity resolution across populations:** a candidate who becomes a hiring manager keeps one record and simply gains the "Hiring Client" wristband - never create a duplicate.
- **Re-enrollment:** any Schedule re-run (a second placement for the same candidate) needs the remove/re-add reset pair.
- **Candidate nurture is marketing-level:** Talent Pool = Circle (CRM side) + Marketing Audience (Drip side) - the open/close habit applies to Audiences too.

## Template Library shortcuts

- Both Kickoff Form designs (hiring-needs, candidate application) and the engagement-agreement Document Template.
- **Search Project Generator + paired Task Template** (the six-Phase skeleton travels together).
- The screening-questionnaire Form, guarantee-period email set, Talent Pool Drip Sequence Template.
- Client Portal Pages (shortlist review, interview feedback) and the staff pipeline Dashboard.

## Author hints (for cross-account sharing)

- **The TWO forms** - which is which, where each is published, and the Company-intake staff-link habit written into the client form's notes.
- **Circles expected:** TYPE "Hiring Client", "Candidate" (+ optional disciplines); STEP "New Prospect", "Search Open", "Placed - In Guarantee", "Talent Pool", "Alumni" - with the two-population deviation rationale stated.
- **Pipeline expected:** "Placement" with the six Stage list and each Stage's move-in/move-out Automations annotated.
- **Custom Fields expected:** "Placement Date" (date type - display/reporting + anniversary sweeps; the guarantee Schedule's BoD is date-added regardless).
- **Generators expected:** Deal Generator(s), Document Generator + Contract Template, On-Demand Invoice Generator ×2 (retainer / placement-fee bands), Project Generator + Task Template, Follow-Up Generator (offer chase).
- **Schedules expected:** "Call Reminders" (Dynamic), "Agreement Follow-Up", "Guarantee Period" (+30/+60/+90 - annotate the two-population targeting).
- **Auto-Templates expected:** "Send Engagement Agreement", "Launch Search", "Guarantee Claim", knockout-answer stacks.
- **Staff fields:** Coordinator (relationship owner) re-points to recipient recruiters.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
