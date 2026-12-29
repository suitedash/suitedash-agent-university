# Niche chain 09: Non-Profit

- Purpose: A worked example of how to set up SuiteDash for a non-profit organization.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the organization actually works.

> **Based on:** [lead-nurture-to-client](../generic/generic-10-lead-nurture-to-client.md) + [date-anchored-event](../generic/generic-06-date-anchored-event.md)

## When this chain fits

Like every chain, this is a best-practice example - gravity, not rails. An organization's stated donor/volunteer/program process always wins; shorten, reorder, or amputate links to match it.

Fits nonprofits running three relationships at once: **donors** (nurtured up a giving ladder, billed on cycles), **volunteers** (screened, oriented, assigned), and **program participants** (applied, enrolled, delivered in cohorts) - plus date-anchored fundraising events (the gala) and the year-end giving calendar. One person commonly holds several relationships; additive TYPE Circles are the model.

## The niche delta

- **Entry points (three doors, per the niche):** a program-application **Kickoff Form** (participants), a volunteer-interest **Kickoff Form** (volunteers), and a **Checkout Form** (donors give - payment first). Each door assigns its TYPE Circle at entry: "Program Participants", "Volunteers", "Donors". The donor ladder's *top* of funnel stays a Marketing Audience - the newsletter Subscriber base this chain warms up (Subscribers are NOT in the CRM; identity resolution merges the bite into one record).
- **Voice:** narrative says donor / volunteer / participant / supporter; the capitalized Role names appear only at the mechanism points (Convert to Client, Prospect-Role gates). The ladder underneath is the standard one - a "committed supporter" IS the Client Role.
- **TYPE Circles:** "Donors" (optionally tiered: "Monthly Donors", "Major Gifts"), "Volunteers", "Program Participants" - plus per-program Circles for assignment. A donor who also volunteers holds both; permissions are additive.
- **STEP Circles:** the shared ladder on the development side - "New Prospect" (a new inquiry/application in review), "Proposal Sent" (**major-gift track only** - the sponsorship proposal window in link 5), "Enrolled" (an accepted participant waiting for their cohort - committed supporters are carried by the "Donors" TYPE Circle instead), "In Delivery" (an active cohort), "Alumni" (program graduates, lapsed-donor win-back). **Stated deviation:** donors who give at the door skip "New Prospect" - a Checkout Form buyer is already a paying supporter and lands directly in the post-gift stack (the checkout-led compression), and small-gift donors never see "Proposal Sent" at all.
- **Based-On Date anchors:** (1) the "Gala Date" Custom Field (date type) - the wedding pattern verbatim: -90d/-60d/-30d/-7d/0/+7 Task + Schedule structure. (2) Trigger Logic **Specific Date Each Year** for the fixed giving calendar - Giving Tuesday, the December 31 tax deadline. (3) date-of-generation for each cohort Project (12-week programs anchor on start, not on a collected date).
- **Industry triggers/actions:** Subscription Paid / Unpaid / Canceled (monthly giving - see the billing note), Invoice Paid / Invoice Generator Paid (gift receipts), Form Submitted per-answer-choice (application review branches), Phase Completed (cohort progression), Generated Project Completed (graduation), Appointment Booked (volunteer orientations).
- **Billing note (documented honesty):** the niche says "recurring invoices for recurring donors." A Recurring Invoice Generator assigned to the "Monthly Donors" Circle bills every member per cycle (documented) - but the inventory has **no recurring-invoice-failed trigger**, so when automated dunning is required (card-update chase), monthly giving belongs on a **Subscription Plan** whose 4 documented events (Paid / Unpaid / Canceled / Expired) carry the self-managing recovery Schedule. Subscription Paid fires on every successful renewal and catch-up payment, except the last charge on a plan with a fixed number of cycles, which fires Subscription Expired instead. The recovery path removes donors from the dunning Schedule on the next Paid event.
- **Compliance/privacy notes:** gift receipts ride the payment triggers (Send Email to Target immediately; a formal tax-receipt letter via Generate Document where the org issues documents); Circle isolation means donors never see other donors - members are invisible to each other by design, which matches donor-privacy expectations.

## The daisy chain (niche-adapted)

0. **[The warm audience - pre-entry]** The newsletter Audience (Subscribers - marketing level, NOT in the CRM) receives the mission Drip Sequence (teach-prove-CTA arc; Relative Dates off the signup Based-On Date). CTAs point at the three doors. The Workflow Designer never proposes the Subscriber Form itself - a Pre-Entry Point.
1. **The bite - three doors:** **TRIGGER: Form Submitted** (application / volunteer form) or the Checkout Form's purchase → the supporter enters the CRM with the door's TYPE Circle already assigned → Send Email to Target (thank-you + what happens next) · Email Internal(s) (the right coordinator) · Set Coordinator · Create Note (source door).
   - **Donors (Checkout Form):** the gift stack fires at **TRIGGER: Invoice Paid / Invoice Generator Paid** → the tax receipt (Send Email to Target; Generate Document for formal receipts) · **Add to Circle(s): "Donors"** (the donor experience) · the thank-you Drip Sequence (the niche's donor thank-you) via Add to Marketing Audience ("Donor Thank-You") · Add/Remove Tags (gift level). **Convert to Client** runs in this stack - a paying supporter holds the top Role, keeping every downstream surface legal.
   - **Volunteers:** intake brings them in at the **Prospect Role** (the exact form-intake Role setting is not yet confirmed - confirm the mechanism) so Circle membership is legal at entry · Apply Follow-Up Generator(s) (screening call chase) · staff screens → the 3-click "Approved Volunteer" Auto-Template → orientation booking (Appointment Booked → Dynamic Schedule reminders) · **Add to Checklists** (the onboarding checklist) · per-program **Add to Circle(s)** (assignment - each program's Portal Pages and Shared Folders appear).
   - **Participants:** application review rides **per-answer-choice Form Submitted branches** (eligibility questions) plus staff judgment → acceptance fires the "Enroll" Auto-Template: **Generate Document** (the program agreement - eSigning) · **Fire Form Cannon(s)** → the intake-assessment Update Form · **TRIGGER: Document Fully Signed (Contact)** → **Convert to Client** **[Role transition - REQUIRED before the cohort Project]** · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Enrolled"**.
2. **Program delivery (the cohort):** **Apply Project Generator: "Cohort Program"** (Phases: Orientation → Active Program → Graduation → Alumni Follow-up; Based-On Date = date of generation; Task Template Relative Dates lay out the 12 weeks) · **Remove from Circle(s): "Enrolled" + Add to Circle(s): "In Delivery"** **[Circle transition]** · **TRIGGER: Phase Completed** → Send Email to Target (progress notes). **TRIGGER: Generated Project Completed** (graduation) → **Remove from Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** · the alumni stack (celebration email, outcome-survey Form Cannon, Add to Marketing Audience: "Alumni") · outcomes stamped via **Set Custom Field Value** (the niche's outcome tracking).
3. **Monthly giving (the subscription mechanics):** the "Monthly Giving" Subscription Plan's 4 events carry the lifecycle - **Subscription Paid** → receipt + welcome to the "Monthly Donors" Circle · **Subscription Unpaid** → the self-managing dunning Schedule (+1d/+3d/+7d gentle card-update asks; the next documented Paid event fires **Remove from Schedule** - silence on success) · **Subscription Canceled** → the close-set (Circle off, exit-survey Form Cannon, Add to Marketing Audience: win-back).
4. **The gala (the date-anchored half):** staff stamps **Set Custom Field Value** ("Gala Date") → **Apply Project Generator: "Gala"** (Phases: Venue & Vendors → Invitations → Auction Procurement → Event Night → Wrap; Task Template Relative Dates **-90d/-60d/-30d/-7d/0/+7** swiveling off the Gala Date) **[Based-On Date anchor]** → **Add to Schedule: "Gala Countdown"** (BoD = the same Custom Field - supporter-facing: **-30d** tickets on sale · **-7d** details · **+1d** thank-you · **+7d** impact report). Next year's gala is the four-move Re-Enroll Auto-Template: Set Custom Field Value (new date) → Remove from Schedule → Add to Schedule → Apply Project Generator - **the remove/re-add rule: scheduled steps flag once sent and never refire unless reset.**
5. **The giving calendar (annual cycles):** Trigger Logic - IF Today's Date EQUALS **Specific Date Each Year** (Giving Tuesday; December 31) → the campaign Auto-Template fires on the "Donors" Circle + the newsletter Audience gets the campaign Drip Sequence (year-end tax-deadline framing). Major-gift cultivation climbs the full ladder: qualified donors at the Prospect Role see campaign case pages behind Portal access (the Portal-as-cultivation-tool pattern) → a sponsorship **Dynamic Proposal Generator** (Circle-tiered sponsorship levels) → **Add to Circle(s): "Proposal Sent"** (the major-gift track's window) → **TRIGGER: Proposal Approved** → Convert to Client + **Remove from Circle(s): "Proposal Sent" + Add to Circle(s): "Donors"** + the recognition stack.

## Gates & constraints checklist

- **No Projects before the Client Role** - the cohort Project Generator (link 2) fires only after Convert to Client (link 1, participant branch). Donors convert in their gift stack; participants convert at agreement signature.
- **No Circles for Leads · no Portal for Leads** - volunteers enter at Prospect (Circles legal at the door); nothing Circle- or Portal-shaped ever targets a Lead. Major-gift Portal access is Prospect-Role-legal and deliberate.
- **Schedules Prospect/Client-only** - the dunning Schedule and "Gala Countdown" only ever hold converted supporters.
- **Agreements via Document Generator** - the program agreement and any grant/sponsorship agreement are Documents; the sponsorship pitch is a Dynamic Proposal Generator presentation only.
- **Subscriber Form never proposed** - link 0 begins with the Audience already populated (a Pre-Entry Point).
- **No invented triggers** - "application approved," "volunteer approved," and "graduation" staff moments ride documented per-answer branches or 3-click Auto-Templates; the giving calendar rides documented Trigger Logic date conditions.
- **Plan gates** - Send SMS steps require Twilio; no Custom Menu dependency in the base chain.

## Configuration notes

- **The remove/re-add rule governs the annual gala AND any re-run Schedule** - write it into the Re-Enroll Auto-Template and the recipient notes; silent non-resending is the classic failure.
- **One TYPE-Circle set, many ladders:** donors, volunteers, and participants move on independent tracks; never force one relationship's step logic onto another TYPE Circle. A person can climb several at once.
- **Build once, at the right surface:** the Subscription Plan's 4 events configured on the Plan cover every subscriber; Generated Project Completed on each Project Generator covers every cohort/gala; per-answer branches live on the application Form itself.
- **Open/close pairs:** dunning Schedule add ↔ remove on recovery; "Monthly Donors" Circle add ↔ remove at cancel; "Gala Countdown" add ↔ remove/reset per year; every STEP Circle add names its removal.
- **Identity resolution honored:** a newsletter Subscriber who donates stays a Subscriber AND gains the CRM record - keep Audience membership additive (donor thank-you series swap in via Add/Remove Marketing Audience, never "move out of marketing").
- **Volunteer hours reporting:** a monthly Schedule step fires **Fire Form Cannon(s)** → an hours Update Form - the niche's hour reports without staff sends.

## Template Library shortcuts

- The **"Cohort Program" and "Gala" Project Generators + paired Task Templates travel together** through the Library - both Relative-Date skeletons install whole. The chain's biggest shortcut.
- The **three entry forms** (application, volunteer interest, donation Checkout) start from Library designs; re-map each form's Circle assignment to the account's TYPE Circles.
- The **thank-you and win-back Drip Sequence Templates** load into their Marketing Lists rather than writing drips one by one.

## Author hints (for cross-account sharing)

- **Custom Field REQUIRED:** "Gala Date" - Contact or Company Public Custom Field, **date type** - plus the outcome-tracking fields the cohort stack stamps. Re-point the Gala Project Generator's Based-On Date, the "Gala Countdown" Schedule's Based-On Date, and the Re-Enroll template's Set Custom Field Value. The chain's load-bearing hint.
- **Circles expected:** the shared ladder ("New Prospect", "Proposal Sent", "Enrolled", "In Delivery", "Alumni") + TYPE ("Donors", "Monthly Donors", "Volunteers", "Program Participants", per-program Circles) - annotate which door assigns which Circle.
- **Generators expected:** Document Generator + program-agreement Contract Template, two Project Generators + Task Templates, Follow-Up Generator (screening chase), Dynamic Proposal Generator (sponsorship tiers), Drip Sequence Templates (mission, thank-you, win-back, campaign).
- **Subscription Plan expected:** "Monthly Giving" - annotate that its 4 event Automations carry link 3 (or the Recurring Invoice Generator alternative if dunning is handled manually).
- **Schedules expected:** the dunning Schedule (+1/+3/+7 Relative Dates), "Gala Countdown" (-30/-7/+1/+7), the volunteer-hours monthly Schedule.
- **Auto-Templates expected:** "Approved Volunteer", "Enroll" (participant acceptance), "Gala Re-Enroll" (the four moves, remove/re-add spelled out), the campaign templates behind the Specific-Date-Each-Year conditions.


## Privacy

Members of the same Circle cannot see each other, so donors do not see other donors.


## What stays with a person

- Thank-you calls and donor relationships.
- Screening volunteers and confirming clearances.
- Reviewing applications and writing grant reports.

## Next

- [Niche chain index](index.md)
