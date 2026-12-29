# Niche chain 20: Marketing / Advertising Agency

- Purpose: A worked example of how to set up SuiteDash for a marketing or advertising agency.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the agency actually works.

> **Based on:** [service-funnel](../generic/generic-01-service-funnel.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** An agency's
stated process always wins; shorten, reorder, or amputate steps to match it. Fits
marketing agencies selling tiered monthly retainers (Starter / Growth / Scale) with
recurring monthly deliverables and a reporting cadence. The shape: the service funnel
for the sale, then the subscription skeleton for the retained relationship - Circle-
billed recurring invoicing, Blueprint Task deliverables, dunning, and a tier-upgrade
path instead of a one-time delivery Project.

## The niche delta

- **Entry point choice:** the pure **Kickoff Form** (services needed, monthly budget).
  Budget answers carry **per-answer-choice Automations** (below-retainer minimums →
  Add to Marketing Audience, stop). The strategy call stays human (3-click "Qualified"
  **Auto-Template**), or a Booking Form Variant sits upstream ([appointment-led](../generic/generic-02-appointment-led.md)).
- **Niche assets:** the tiered **Dynamic Proposal Generator**; the **Recurring
  Invoice Generator** per tier (Circle-billed); the **Recurring Task Generator
  ("Blueprint Tasks")** set - Content Creation, Ad Management, Analytics & Reporting - 
  spawning this month's deliverable Tasks every cycle; a **Document Generator**
  retainer agreement; **Send File Request** for social logins/assets; a brand-intake
  **Update Form** fired by **Fire Form Cannon(s)**.
- **TYPE Circles (what kind of client):** **"Starter" / "Growth" / "Scale"** - the
  retainer tier. Each routes its own Dashboard, Portal Pages, marketing content, and
  its tier's Recurring Invoice Generator. A client moves between them as they upgrade
 - TYPE Circles are classification, not position, so the swap is the upgrade.
- **STEP Circles (where they sit):** the shared ladder reused verbatim - "New
  Prospect" → "Proposal Sent" → the tier TYPE Circle → "Alumni" (offboarded/churned).
  "In Delivery" is deliberately **dropped** - stated deviation: a retainer is
  *always* in delivery; position is tracked by the TYPE tier Circle plus Tags
  (`onboarding`), not a delivery step Circle.
- **Based-On Date anchors:** "Proposal Follow-Up" and "Contract Reminder" anchor on
  date added; "Payment Recovery" anchors on the date the dunning stack fires.
- **Industry-specific triggers/actions:** purchase triggers cascade to
  **proposal-signed variants** (documented #12-16) - each proposal tier line item's
  **Item Purchased (proposal-signed)** trigger, configured inline in the line-item
  dialog, fires the correct tier-onboarding stack the moment the proposal is signed;
  **Recurring Invoice Generated / Paid** mark each cycle; **Subscription Unpaid**
  (when tiers are sold as Subscription Plans) drives dunning.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Unknown-Target face of the Kickoff Form brings new Targets in
   at the **Prospect Role** (intake-Role mechanism unpinned - see configuration
   notes). Set the intake Coordinator. Known-Target face: an existing client adding a
   service line skips re-qualification.
1. **TRIGGER: Form Submitted** (per-answer configured) → Send Email to Target · Email
   Internal(s) · Set Coordinator · Add/Remove Tags (service interests) · **Add to
   Circle(s): "New Prospect"** · Apply Follow-Up Generator(s) (strategy-call booking
   nudges) · Create Note → the prospective client exists in the CRM: tagged, circled,
   owned, followed up. **[Decision point - budget qualification]** per-answer:
   unqualified → Add to Marketing Audience, stop; qualified → fall through (or the
   strategist fires the 3-click "Qualified" Auto-Template after the call).
2. **TRIGGER: (qualified branch)** → Set Salesperson · **Dynamic Proposal Generator**
   → a **Direct Proposal** presenting the Starter / Growth / Scale tiers (each tier a
   Saved Item/Package with its **proposal-signed purchase trigger configured inline**)
   · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Proposal Sent"** ·
   Add to Schedule: "Proposal Follow-Up" **[Based-On Date anchor: date added]**.
3. **[Self-managing proposal reminder]** - reused verbatim from [service-funnel](../generic/generic-01-service-funnel.md)
   link 3 (Relative Date nudges, escalation swap, silence on Approved/Rejected).
4. **TRIGGER: Item Purchased - proposal-signed variant** (on the tier's line item - 
   this is the tier-aware close: the platform knows WHICH tier was accepted) →
   **Convert to Client** **[Role transition - before any Project or deliverable
   exists]** · **Remove from Circle(s): "Proposal Sent" + Add to Circle(s):
   "Starter" / "Growth" / "Scale"** [TYPE Circle - the
   tier experience and tier billing attach here] · Send Portal Access Invitation
   Email · Set Coordinator (handoff: sales → account manager) · Email Internal(s).
5. **TRIGGER: (same stack)** → **Generate Document** (the retainer agreement - 
   Document Generator, never the proposal machinery) · Add to Schedule: "Contract
   Reminder" · **TRIGGER: Document Fully Signed (Contact)** → Remove from Schedule.
6. **[Onboarding burst - post-signature stack]** → Fire Form Cannon(s) (brand-intake
   Update Form) · **Send File Request** (social logins, assets) · **Apply Folder
   Generator** (client file tree) · Add to Checklists: "Client Onboarding" (the
   Checklist Generator's personal instance - first-login tasks) · Send Email to
   Target (welcome + what month one looks like). **TRIGGER: Checklist Completed** →
   Add/Remove Tags (`onboarding` off) · Email Internal(s) (delivery unblocked).
7. **[The retained cycle runs itself]** The tier's **Recurring Invoice Generator**
   (assigned to the tier TYPE Circle - one blueprint bills every client in that tier
   per cycle) generates the monthly Invoice: **TRIGGER: Recurring Invoice Generated**
   → Send Email to Target (invoice ready); **TRIGGER: Recurring Invoice Paid** →
   receipt / quiet Create Note. Each cycle the **Recurring Task Generator ("Blueprint
   Tasks")** set duplicates this month's deliverable Tasks - Content Creation, Ad
   Management, Analytics & Reporting - assigned to the team, client-visible; a
   "Monthly Client Report" Blueprint Task anchors the reporting cadence, and a
   quarterly Follow-Up Generator series carries the strategy review. (Heavier variant:
   a **scheduled Project Generator** auto-generates a monthly-delivery Project per
   client - documented Project Generator schedule path - when deliverables need full
   Phase structure.)
8. **[Dunning - self-managing]** If tiers are sold as **Subscription Plans** (the 4
   documented events, configurable inline from the billing line item): **TRIGGER:
   Subscription Unpaid** → Email Internal(s) · Add to Schedule: "Payment Recovery"
   (+1d/+3d/+7d escalating) **[Based-On Date anchor: date added]** · Add/Remove Tags
   (`past-due`). Recovery - **TRIGGER: Recurring Invoice Paid** (documented; 
   Subscription Paid fires again on every successful renewal, except the last charge on a fixed-cycle plan) → Remove from Schedule: "Payment Recovery" · clear `past-due`.
9. **[Tier upgrade - the niche's growth loop]** A Click-to-Trigger **Button Block** on
   the client Dashboard ("Upgrade to Growth") or a staff Auto-Template fires the
   **Dynamic Proposal Generator** for the higher tier → **Item Purchased
   (proposal-signed)** on the new tier → **Remove from Circle(s): old tier + Add to
   Circle(s): new tier** [TYPE swap - old Circle's recurring billing stops, new
   tier's starts; the documented Circle-billing coupling] · Email Internal(s) ·
   adjust the Blueprint Task set to the new tier's deliverables.
10. **[Churn / offboarding]** **TRIGGER: Subscription Canceled / Expired** → **Remove
    from Circle(s): tier Circle → Add to Circle(s): "Alumni"** ·
    Cancel Remaining Follow-Ups · Remove from Schedule (any held) · Fire Form
    Cannon(s) (exit survey - per-answer reasons route internal follow-ups) · Add to
    Marketing Audience (win-back Drip) · Email Internal(s). Every grant from links
    4-6 meets its close here - open/close pairs audited.

## Gates & constraints checklist

- **No Projects before the Client Role** - the optional monthly Project Generator
  (link 7 variant) only ever fires for converted Clients (link 4 precedes it);
  Blueprint Tasks are standalone Tasks, not Projects.
- **No Circles for Leads / no Portal for Leads** - intake at Prospect; every Add
  to Circle(s) lands post-Lead.
- **Contracts via Document Generator** - the retainer agreement is a Document.
- **Schedules are Prospect/Client-only** - "Proposal Follow-Up", "Contract
  Reminder", "Payment Recovery".
- **No invented triggers** - proposal-signed purchase variants (#12-16), Recurring
  Invoice Generated/Paid (#4-5), Subscription ×4 (#8-11), Checklist Completed (#57),
  all documented.
- **Dunning requires Subscription Plans** - a Recurring Invoice Generator has
  Generated/Paid triggers only, no failure event. Agencies wanting automated dunning
  sell tiers as Subscription Plans; plan choice is flagged at setup, not assumed.

## Configuration notes

- **Intake-Role mechanism caveat:** as in [service-funnel](../generic/generic-01-service-funnel.md) - confirm the form-
  intake Role setting before building link 0 verbatim; fallback is early conversion.
- **Proposal-signed line items are the tier router:** configure each tier's purchase
  trigger inline in the proposal's line-item dialog (no trip to the Saved Items
  library) - the close automatically knows which tier stack to fire.
- **Circle billing coupling (documented):** the tier Recurring Invoice Generator
  assigned to the tier Circle means the tier swap in link 9 also swaps billing - one
  action pair closing and opening two loops. Verify intended before go-live.
- **Re-enrollment rule:** "Payment Recovery" re-entry after a second failed payment
  needs the remove/re-add pair - sent steps never refire.
- **Blueprint Tasks ≠ Task Templates:** the Recurring Task Generator duplicates one
  Task per cycle as a standalone Task (monthly deliverables); a Task Template spawns
  structure inside Projects (the monthly-Project variant). Pick per deliverable.

## Template Library shortcuts

- Kickoff Form + tiered Proposal layouts from the Library.
- The "Client Onboarding" Checklist content and brand-intake Update Form design.
- Monthly-report and dunning email copy from Email Templates.
- Exit-survey Form as the Form Cannon asset.

## Author hints (for cross-account sharing)

- **Circles expected:** "New Prospect", "Proposal Sent", "Alumni"
  (STEP ladder) + "Starter" / "Growth" / "Scale" (TYPE tier Circles with their
  Dashboards/Pages and billing coupling annotated).
- **Generators expected:** Dynamic Proposal Generator (3 tier line items with inline
  proposal-signed triggers), Document Generator + Contract Template, Recurring
  Invoice Generator per tier, Checklist Generator ("Client Onboarding"), Folder
  Generator, Follow-Up Generator(s), Recurring Task Generator set (per tier).
- **Commerce assets expected:** the three Saved Items/Packages (or Subscription
  Plans) matching the tiers.
- **Schedules expected:** "Proposal Follow-Up", "Proposal Escalation", "Contract
  Reminder", "Payment Recovery".
- **Staff fields:** Coordinator/Salesperson re-point to recipient staff.


## What stays with a person

- Strategy calls and qualification.
- Campaign planning, creative, and reporting.
- Approving budget changes with the client.

## Next

- [Niche chain index](index.md)
