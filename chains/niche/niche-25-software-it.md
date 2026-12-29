# Niche chain 25: Software / IT

- Purpose: A worked example of how to set up SuiteDash for a software, IT, or managed services business.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [subscription-service](../generic/generic-07-subscription-service.md) + [support-to-success](../generic/generic-05-support-to-success.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** An MSP's
stated process always wins; shorten, reorder, or amputate steps to match it. Fits IT
and managed-services providers selling tiered monthly SLA plans (Essential /
Professional / Enterprise) whose relationships are equal parts recurring maintenance,
support tickets, and project-based infrastructure work. The shape: the subscription
skeleton for the SLA lifecycle (grant → bill → dunn → offboard), the support skeleton
for tickets, a Blueprint Task set for recurring maintenance, and a gated Project
Generator for new-client infrastructure onboarding.

## The niche delta

- **Entry point choice:** TWO documented doors, kept distinct. *Sales:* the pure
  **Kickoff Form** (technology assessment - current setup, pain points, team size)
  with **per-answer-choice** team-size qualification. *Support:* the **Support Form**
  (Kickoff Form Variant - New Support Ticket + Kickoff) on its **Known-Target face**,
  so existing clients submit tickets and the Kickoff machinery fires alongside.
- **Niche assets:** the tiered **Dynamic Proposal Generator**; **Subscription
  Plans** per tier (the 4 documented events - Paid/Unpaid/Canceled/Expired - are the
  SLA lifecycle); the **Recurring Invoice Generator** per tier (Circle-billed); the
  infrastructure-onboarding **Project Generator** + paired **Task Template**
  (technical inventory → credentials → monitoring setup → handover); the
  **Recurring Task Generator ("Blueprint Tasks")** set - monthly patching, health
  check, backup verification, and the **"Monthly Service Report"** Blueprint Task
  anchoring the reporting cadence; **Send File Request** for network credentials;
  **On-Demand Invoice Generator** for out-of-scope work.
- **TYPE Circles (what kind of client):** **"Essential" / "Professional" /
  "Enterprise"** - the SLA tier. Each routes its own Dashboard, Portal Pages (status
  page, documentation), Shared Folders (runbooks), and its tier's Recurring Invoice
  Generator. Tier upgrades are TYPE swaps with the documented billing coupling.
- **STEP Circles (where they sit):** the shared ladder reused - "New Prospect" →
  "Proposal Sent" → the tier TYPE Circle → "Alumni" - plus two validated-skeleton
  additions: **"Recently Resolved"** (from [support-to-success](../generic/generic-05-support-to-success.md) - Start Page
  interstitial after a ticket) and **"In Delivery"** (held only while an
  infrastructure Project is active; a retained MSP client is otherwise *always* in
  service - stated deviation from the ladder's delivery semantics).
- **Based-On Date anchors:** "Proposal Follow-Up" anchors on date added; "Payment
  Recovery" anchors on the dunning date; onboarding-Project Tasks anchor on the
  generation date.
- **Industry-specific triggers/actions:** **Item Purchased (proposal-signed
  variant)** on the tier line item routes the tier-aware close; **Subscription
  Paid / Unpaid / Canceled / Expired** drive the lifecycle; **Form Submitted** on
  the Support Form's Known-Target face opens every ticket; the **absent
  ticket-status trigger** makes the staff 3-click "Resolved" Auto-Template the
  documented resolution handoff.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Unknown-Target face of the assessment Kickoff Form brings
   new Targets in at the **Prospect Role** (intake-Role mechanism unpinned - see
   configuration notes). Set the intake Coordinator. The discovery call + optional
   on-site assessment stays human (3-click "Qualified" Auto-Template) or adds a
   Booking Form upstream ([appointment-led](../generic/generic-02-appointment-led.md)).
1. **TRIGGER: Form Submitted** (per-answer configured) → Send Email to Target · Email
   Internal(s) · Set Coordinator · Add/Remove Tags (pain points, team-size band) ·
   **Add to Circle(s): "New Prospect"** · Apply Follow-Up Generator(s) (discovery-
   call nudges) · Create Note (assessment answers on the record) → the prospective
   client's infrastructure pain is documented from the first minute.
   **[Decision point]** per-answer: too small → Add to Marketing Audience, stop;
   qualified → fall through.
2. **TRIGGER: (qualified branch)** → Set Salesperson · **Dynamic Proposal Generator**
   → a **Direct Proposal** with the Essential / Professional / Enterprise tiers (each
   a Subscription Plan line item - the 4 events configurable **inline** at the line
   item) · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Proposal
   Sent"** · Add to Schedule: "Proposal Follow-Up" **[Based-On Date anchor: date
   added]** - self-managing per [service-funnel](../generic/generic-01-service-funnel.md) link 3.
3. **TRIGGER: Item Purchased - proposal-signed variant** (the tier line item) →
   **Convert to Client** **[Role transition - REQUIRED before the infrastructure
   Project exists]** · **Remove from Circle(s): "Proposal Sent" + Add to Circle(s):
   "Essential" / "Professional" / "Enterprise"** [TYPE Circle - tier
   experience + tier billing attach] · Send Portal Access Invitation Email · Set
   Coordinator (sales → service manager) · **Generate Document** (the MSA / service
   agreement - Document Generator, never the proposal machinery) · Add to Schedule:
   "Contract Reminder" → **Document Fully Signed (Contact)** removes it.
4. **[Onboarding - the infrastructure Project]** **TRIGGER: (post-signature stack,
   Subscription Paid armed on the plan)** → **Apply Project Generator** - the
   onboarding Project materializes (Relative Dates off generation date): Fire Form
   Cannon(s) (technical-inventory Update Form) · **Send File Request** (network
   credentials, admin access) · monitoring-setup Tasks · **Add to Circle(s): "In
   Delivery"**. **TRIGGER: Generated Project Completed** (onboarding done) → **Remove
   from Circle(s): "In Delivery"** · Email Internal(s) (steady-state service begins).
   **GATE: link 3's conversion is what makes this Project legal.**
5. **[The retained cycle runs itself]** the tier's **Recurring Invoice Generator**
   (assigned to the tier TYPE Circle) generates the monthly Invoice → **Recurring
   Invoice Generated** → Send Email to Target; **Recurring Invoice Paid** → receipt /
   Create Note. Each cycle the **Recurring Task Generator** set duplicates the
   maintenance Blueprint Tasks (patching, health check, backup verification) and the
   **"Monthly Service Report"** Blueprint Task anchors the automated-report cadence;
   a quarterly Follow-Up Generator series carries the business review + technology
   roadmap. Out-of-scope requests → **On-Demand Invoice Generator** one-time
   Invoices, kept visibly separate from the retainer.
6. **[The support graft - [support-to-success](../generic/generic-05-support-to-success.md) adapted]** **TRIGGER: Form
   Submitted** (Support Form, Known-Target face - per-answer on issue category) →
   Email Internal(s) (route by category/tier) · Set Coordinator · Add/Remove Tags
   (`support-open`) · Send Email to Target (received + SLA expectation for their
   tier). Staff resolves → the **3-click "Resolved" Auto-Template** (no ticket-
   status trigger exists in the documentation - the human click IS the resolution signal):
   tags swap → Apply Follow-Up Generator(s) (check-in) → **Add to Circle(s):
   "Recently Resolved"** → the Start Page interstitial ("how did we do?") rides the
   Circle → **Follow-Up Marked Complete** → satisfaction branch: unhappy → Email
   Internal(s) + recovery Follow-Ups; happy → Remove from Circle(s): "Recently
   Resolved" (Dashboard restored) + optional expansion buttons.
7. **[Dunning - self-managing]** **TRIGGER: Subscription Unpaid** → Email Internal(s)
   · Add to Schedule: "Payment Recovery" (+1d/+3d/+7d escalating) **[Based-On Date
   anchor: date added]** · Add/Remove Tags (`past-due`). Recovery - **TRIGGER:
   Recurring Invoice Paid** (documented; Subscription Paid on renewal cycles is
   not yet confirmed - lean on Recurring Invoice Paid until confirmed) → Remove from Schedule:
   "Payment Recovery" · clear `past-due`. Schedule exhausts → **Manage
   Subscriptions** (Cancel) hands off to link 8.
8. **[Offboarding - every open meets its close]** **TRIGGER: Subscription Canceled /
   Expired** → **Remove from Circle(s): tier Circle → Add to
   Circle(s): "Alumni"** (tier Dashboards/Pages/Shared Folders vanish at next login)
   · Cancel Remaining Follow-Ups · Remove from Schedule (any held) · Fire Form
   Cannon(s) (exit survey - per-answer reasons route follow-ups) · Add to Marketing
   Audience (win-back Drip) · Email Internal(s) (offboarding task: access revocation
   checklist). Alumni remain prospective clients for re-engagement.

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 3) strictly
  precedes the infrastructure Project (link 4); Blueprint Tasks are standalone
  Tasks, never Projects, so the maintenance cycle is gate-neutral.
- **No Circles for Leads / no Portal for Leads** - sales intake at Prospect; the
  Support Form's Known-Target face presupposes an existing Client. The Support
  Form's Unknown-Target face, if exposed publicly, carries NO Circle/Portal actions
  until conversion ([support-to-success](../generic/generic-05-support-to-success.md) gates, inherited).
- **Contracts via Document Generator** - the MSA is a Document.
- **Schedules are Prospect/Client-only** - "Proposal Follow-Up", "Contract
  Reminder", "Payment Recovery".
- **No invented triggers** - the resolution handoff is explicitly the 3-click
  Auto-Template BECAUSE no ticket-status trigger is documented; every other anchor
  (proposal-signed purchase, Subscription ×4, Recurring Invoice ×2, Follow-Up Marked
  Complete, Form Submitted) is in the inventory.
- **Start Page mechanics:** Circle-tied Start Page restored by Remove from
  Circle(s); whether an individually-assigned Dashboard defeats a Circle-tied Start
  Page at login is not yet confirmed ([portal-content](../../satellites/portal-content.md)) - verify in-portal.

## Configuration notes

- **Intake-Role mechanism caveat:** as in the skeletons - confirm the form-intake
  Role setting before building link 0 verbatim; fallback is early conversion.
- **Subscription Plans over bare Recurring Generators here:** the SLA lifecycle NEEDS
  the 4 events (Unpaid dunning, Canceled/Expired offboarding) - configure them once
  on the Plan (or inline at the proposal line item), build-once-run-many.
- **Circle billing coupling (documented):** tier-Circle-assigned Recurring Invoice
  Generators mean the offboarding Remove from Circle(s) also stops future billing - 
  one action closing two loops; verify intended.
- **Blueprint Tasks ≠ the onboarding Project:** Recurring Task Generators duplicate
  standalone maintenance Tasks per cycle (steady state); the Project Generator spawns
  the one-time infrastructure onboarding (a gated, phased build). Don't substitute
  one for the other.
- **Re-enrollment rule:** "Payment Recovery" re-entry after a second failure needs
  the remove/re-add pair - sent steps never refire.

## Template Library shortcuts

- Kickoff Form + tiered Proposal layouts; the Support Form design with both faces
  configured.
- **The onboarding Project Generator + Task Template travel together** - install,
  re-point, done.
- The "Recently Resolved" Start Page layout and exit-survey Form from the Library.
- Monthly-report skeleton and dunning email copy from Email Templates.

## Author hints (for cross-account sharing)

- **Circles expected:** "New Prospect", "Proposal Sent", "Alumni",
  "Recently Resolved" (Start-Page-tied), "In Delivery" (STEP) + "Essential" /
  "Professional" / "Enterprise" (TYPE, with tier Dashboards/Pages/Shared Folders and
  the billing coupling annotated).
- **Commerce assets expected:** the three Subscription Plans (4 events configured
  inline) as the proposal's tier line items.
- **Generators expected:** Dynamic Proposal Generator, Document Generator + Contract
  Template, Recurring Invoice Generator per tier, Project Generator + Task Template
  (onboarding), Recurring Task Generator set (maintenance + "Monthly Service
  Report"), On-Demand Invoice Generator (out-of-scope), Follow-Up Generator(s).
- **Schedules expected:** "Proposal Follow-Up", "Contract Reminder", "Payment
  Recovery".
- **Auto-Templates expected:** "Qualified", "Resolved" (staff 3-click), "Recovery".
- **Staff fields:** Coordinator/Salesperson and the ticket-routing recipients
  re-point to recipient staff (Support module settings, not Custom Menus).


## What stays with a person

- Assessment calls, scoping, and pricing.
- Technical work, ticket resolution, and reviews.
- Removing access at offboarding.

## Next

- [Niche chain index](index.md)
