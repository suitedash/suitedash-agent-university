# Generic chain 03: Checkout-Led Instant Client

- Purpose: A worked example of a business that takes payment at the door, then onboards and delivers right away.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

For productized services and anything sold off a price list: fixed-scope packages,
audits, intensives, care plans, subscriptions. The prospective client pays FIRST - 
the Checkout Form collects money at the door - so **the entire sales step
(qualify, propose, negotiate) simply doesn't exist**. Money already moved; the
workflow's only jobs are instant onboarding and delivery. **Gravity, not rails:** a
business that still wants a signed agreement inserts one Generate Document link;
one selling pure one-time work deletes the subscription branch (link 6); one that
meters hours swaps in the Accumulating Invoice Generator (configuration notes).

## The daisy chain

0. **[Intake decision]** The Checkout Form is a Kickoff Form Variant - purchase +
   the shared Kickoff machinery in one submission, separately configurable for
   Unknown vs. Known Targets. Unknown-Target face: bring first-time buyers in at
   the **Prospect Role** and let the paid trigger convert them (link 1) - or
   configure intake directly at the Client Role (no ladder rung is mandatory).
   Either way: no Lead step, no sales limbo - **payment IS the qualification.**
   Known-Target face: returning buyers skip the onboarding burst entirely (link 2 is
   gated to first-timers - see configuration notes).

1. **TRIGGER: Item Purchased / Package Purchased** (on the Saved Item or Package the
   checkout sells - fires when the invoice containing it is PAID; alternately
   **Invoice Paid** on the checkout's invoice) → **Convert to Client**
   **[Role transition - payment confirms the active, profitable relationship; this
   is definitionally a Client]** · Set Coordinator (the delivery owner) · Email
   Internal(s) (new order) → the sales step is over before it began. **This link
   must precede every Project step - see the sequencing note in link 3.**
   **[Decision point - one-time vs. subscription]** If the checkout sold a
   Subscription Plan, the **Subscription Paid** trigger (1 of the 4 events on every
   Subscription Plan) anchors this link instead, and link 6 arms the recurring
   branch.

2. **[The instant-onboarding burst - same paid stack]** → **Send Portal Access
   Invitation Email** (their Portal is live minutes after paying) · **Add to
   Checklists: "Client Onboarding"** (the Checklist Generator spawns their personal
   Checklist instance - first-login tasks: complete profile, upload assets, book
   kickoff call) · **Apply Folder Generator** (their file structure materializes)
   · **Add to Circle(s): "New Client"** **[Circle transition - Dashboard-swap to
   the onboarding experience; optionally a Start Page interstitial so first login
   lands on the welcome page]** · Send Email to Target (welcome + what happens
   next) · Add/Remove Tags (`buyer`, package name) → the prospective client wakes
   up a fully-onboarded Client: Portal, Checklist, Folders, Dashboard, owner.
   (Onboarding FLOW variant: Fire FLOW Cannon(s) / Manage On-Demand FLOWs can
   deliver a structured On-Boarding FLOW instead of the Checklist - FLOW semantics
   are still not yet confirmed, so the Checklist path is the fully-documented
   default.)

3. **TRIGGER: Client Confirms Account & Logs In** (Company settings → Onboarding
   Automations - fires the moment the invited Client confirms and first logs in)
   → **Apply Project Generator** (the delivery blueprint, paired Task Template
   inside - Phases/Tasks dated by Relative Dates swiveling off the Based-On Date =
   generation date) **[Based-On Date anchor]** → the delivery Project exists the
   moment they're inside. · **TRIGGER: Project Generated** (on the Generator) →
   Email Internal(s) (kickoff task to the team) · **Add to Circle(s): "In
   Delivery"** **[Circle transition]**.
   **[Sequencing note]** Anchoring the Project on first login GUARANTEES Convert to
   Client has already run - the documentation does not say whether actions inside one
   trigger stack execute in order, so don't rely on in-stack ordering for a gated
   action. (Faster variant: Apply Project Generator inside the link-1 stack,
   Convert to Client above it - accepted risk.)

4. **[Onboarding-complete marker]** **TRIGGER: Checklist Completed** (their "Client
   Onboarding" instance finishes) → **Remove from Circle(s): "New Client"**
   **[Circle transition - the Start Page interstitial ends; they land on the
   standard client Dashboard]** · Send Email to Target (you're all set) · Email
   Internal(s) (onboarding done, delivery unblocked). (Stall handling: **Checklist
   Item Status Changed** - the Stuck transition → Send Email to Target + Email
   Internal(s).)

5. **[Delivery + wrap]** Identical in shape to the service funnel: Project Template
   Phase/Task Automations carry mid-flight touches; **TRIGGER: Generated Project
   Completed** → **Remove from Circle(s): "In Delivery" + Add to Circle(s):
   "Alumni"** **[Circle transition]** · Send Email to Target (delivery + review
   ask) · Apply Follow-Up Generator(s) (retention touches) · Add to Marketing
   Audience (cross-sell Drip).

6. **[Subscription / recurring branch - where relevant]**
   - **TRIGGER: Subscription Paid** (Subscription Plan: runs on every successful renewal,
     except the last one on a plan with a fixed number of cycles, which runs Subscription
     Expired) or **TRIGGER: Recurring Invoice Paid** (Recurring Invoice Generator). Never
     bill one fee both ways: the client would be billed twice. → per-cycle delivery: Apply Project Generator (the monthly sprint) - 
     or Apply Task Template into the standing Project / Change Project Status - ·
     Email Internal(s).
   - **TRIGGER: Subscription Unpaid** (payment fails) → Send Email to Target
     (update-your-card) · Email Internal(s) · Add to Schedule: "Dunning"
     **[Based-On Date anchor: date added - Relative Date reminders until
     resolved]** · Add/Remove Tags (`past-due`).
   - **Recovery: TRIGGER: Subscription Paid** on the catch-up payment (Recurring
     Invoice Paid when a Recurring Invoice Generator bills) → **Remove from Schedule: "Dunning"** (self-managing - 
     silence on success) · Add/Remove Tags (clear `past-due`).
   - **TRIGGER: Subscription Canceled / Subscription Expired** → **Remove from
     Circle(s): "New Client" / "In Delivery" + Add to Circle(s): "Alumni"**
     **[Circle transition - the experience closes out gracefully]** · Cancel
     Remaining Follow-Ups · Remove from Schedule (any held) · Email Internal(s)
     (off-boarding task). Manage Subscriptions (Cancel/Update) is the programmatic
     lever when an automation itself must change the subscription.

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 1) always
  precedes Apply Project Generator (link 3), and the default design anchors the
  Project on a LATER documented trigger (first login), so the gate can't be
  crossed by stack-ordering accidents.
- **No Circles for Leads** - the chain never touches the Lead Role at all; money
  at the door means Prospect-or-Client from the first second. Every Add to
  Circle(s) lands on a Prospect (same stack, pre-conversion) or a Client.
- **No Portal access for Leads** - Send Portal Access Invitation Email rides the
  paid trigger only. No Lead ever holds Portal credentials in this design.
- **Sales step genuinely skipped** - no Dynamic Proposal Generator, no Estimate,
  no Deal anywhere in the chain; the checkout DID the selling. (A business that
  wants an agreement anyway inserts Generate Document post-payment - Document
  Generator, never the proposal machinery.)
- **Schedules are Prospect/Client-only surfaces** - the "Dunning" Schedule only
  ever holds paying Clients.
- **Purchase triggers are invoice-paid-anchored** - Item/Package Purchased fires
  on the PAID invoice (money confirmed), not on form submission alone.
- **No invented triggers** - Item Purchased, Package Purchased, Invoice Paid,
  Subscription Paid / Unpaid / Canceled / Expired, Recurring Invoice Paid,
  Checklist Completed, Checklist Item Status Changed, Client Confirms Account &
  Logs In, Project Generated, Generated Project Completed - all documented.

## Configuration notes

- **Anchor onboarding on PAID triggers, not Form Submitted:** Form Submitted fires
  on submission whether or not the payment clears; Item/Package Purchased fires
  only when the invoice containing the item is paid. Money-first means the
  machinery keys off money. Use Form Submitted only for payment-agnostic steps
  (tags, notes, staff alerts).
- **Dual-face discipline:** the Known-Target face of the Checkout Form must NOT
  refire the onboarding burst on returning buyers - no second Portal invitation, no
  duplicate onboarding Checklist. Gate the burst to the Unknown face (or to a
  first-purchase Tag) so repeat purchases go straight to delivery.
- **Generator-level anchors:** configure purchase triggers inline in the line-item
  dialogs (no trip to a separate screen) and Project Generated on the Project
  Generator - every child inherits.
- **Recurring vs. Subscription - pick deliberately:** a Recurring Invoice Generator
  bills on a cycle (Recurring Invoice Generated/Paid triggers); a Subscription Plan
  carries its own 4 events (Paid/Expired/Canceled/Unpaid), configurable inline when
  the plan is created from a billing line item. Link 6 covers both - arm the branch
  matching the checkout's contents.
- **Accumulator option:** businesses that meter work (hours, units) swap link 1's
  billing for an Accumulating Invoice Generator - the running tab rolls into one
  invoice per cycle (Accumulating Invoice Generated/Paid triggers).
- **Checklist instances are personal:** the Checklist Generator spawns one personal
  instance per assignment - per-Target progress, per-Target completion triggers.
- **Dashboard-swap + Start Page mechanics:** "New Client" Circle → onboarding
  Dashboard (priority: individual > Circle/Team > Role > Fallback); the Start Page
  override ends when Checklist Completed removes the Circle.
- **Intake-Role mechanism caveat:** as in [service-funnel](generic-01-service-funnel.md) - direct Client
  intake is a documented business option, but the exact form-intake Role setting
  isn't pinned down; the paid-trigger Convert to Client in link 1 is the
  documented-certain lever.

## Template Library shortcuts

- Checkout Form design + Saved Item/Package definitions as starting points.
- **Project Generator + Task Template travel together through the Library** - 
  install the delivery blueprint, re-point assignments.
- Onboarding Checklist content, welcome-page Portal Page designs, and the
  onboarding Dashboard from the Library rather than blank builds.
- Welcome + dunning email copy from Email Templates.

## Author hints (for cross-account sharing)

- **Commerce assets expected:** the Saved Item(s) / Package(s) / Subscription
  Plan(s) the Checkout Form sells, with purchase triggers configured inline.
- **Generators expected:** Checklist Generator ("Client Onboarding"), Folder
  Generator (client file tree), Project Generator + paired Task Template
  (delivery); optionally Recurring or Accumulating Invoice Generator.
- **Circles expected:** "New Client", "In Delivery", "Alumni".
- **Schedules expected:** "Dunning" (Relative Date steps until recovery).
- **Portal surfaces expected:** onboarding Dashboard (+ optional Start Page) wired
  to the "New Client" Circle.
- **Custom Fields expected:** none required - package identity rides Tags.
- **Staff fields:** Coordinator re-points to recipient staff.

## Next

- [Chain index](../index.md)
- [Generic chain 07, Subscription Service](generic-07-subscription-service.md)
- [Generators](../../satellites/generators.md)
