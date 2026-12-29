# Niche chain 33: SaaS

- Purpose: A worked example of how to set up SuiteDash for a SaaS company, from the architect library. This niche is not one of the 29 signup niches.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

> **Based on:** [checkout-led-instant-client](../generic/generic-03-checkout-led-instant-client.md) + [subscription-service](../generic/generic-07-subscription-service.md)

## When this chain fits

**Gravity, not rails** - a best-practice example, never an override; a company's stated process always wins. A software or digital-subscription business sells self-serve: the prospective client signs up for a free trial through a Checkout Form, onboards instantly, converts to a paid Subscription Plan, and the relationship is won or lost on usage, dunning, and churn signals - with no human sales step below the Enterprise tier.

## The niche delta

- **Entry point:** the **Checkout Form** (payment-specialized Kickoff Form Variant) sells the trial - self-serve, no qualification step. Free trial = no money at the door, so the base chain's paid-only anchor discipline relaxes **for the trial burst only** (see configuration notes); every money action still rides paid triggers.
- **Role strategy:** trial signups enter at the **Prospect Role** (Circles legal, Portal optional, no money yet). **Convert to Client** anchors on the first paid cycle - **Recurring Invoice Paid** (documented); **Subscription Paid** fires on every successful renewal and catch-up payment, except the last charge on a plan with a fixed number of cycles, which fires Subscription Expired instead.
- **TYPE Circles (industry client types):** "Tier: Starter", "Tier: Professional", "Tier: Enterprise" - the tier wristband drives the Dashboard, Menus, LMS visibility, and which success motions apply. An upgrade = an open/close tier-Circle swap.
- **STEP Circles:** the shared ladder - **"New Prospect"** (trialing) → **"Subscribed"** (paying - named for the step, never "Active", which is a Client status in the platform) → **"Alumni"** (churned). **No "In Delivery"** - stated reason: the software IS the delivery; there is no project-shaped delivery position. Dunning rides the `past-due` Tag + a Schedule (mirrors [subscription-service](../generic/generic-07-subscription-service.md)), not a Circle.
- **Niche assets:** Checklist Generator "SaaS Onboarding" (setup checklist - FLOW-style onboarding variant flagged below), LMS Product (training videos), "Trial Nurture" Direct Schedule (BoD = date added: +10d demo offer, +14d choose-your-plan), "Success Check-Ins" Schedule (+7d/+30d), "Payment Recovery" Schedule, dunning Email Cannons.
- **Churn & upsell signals - Trigger Logic on Custom Fields:** daily sweeps with IF on a usage Custom Field (type-aware Number operators), **scoped by tier Circle**, fire save/upsell Auto-Templates. What writes usage data into the Custom Field (import, API, staff habit) is outside what is documented here - the sweep itself is documented.
- **Enterprise branch:** considered deals diverge to the **Dynamic Proposal Generator** (the alternative entry from [subscription-service](../generic/generic-07-subscription-service.md)); an MSA, if any, rides **Generate Document** - never the proposal machinery.

## The daisy chain (niche-adapted)

0. **[Intake decision]** Checkout Form, Unknown-Target face → **Prospect Role** (payment hasn't confirmed; trial ≠ Client). Known-Target face: an existing customer buying another plan/seat skips the onboarding burst entirely (dual-face discipline).
1. **TRIGGER: Form Submitted** (free trial - nothing to gate on money, so the payment-agnostic anchor is correct here; deviation from the base chain's paid-only rule, stated) → **Set Coordinator** (success owner) · **Send Portal Access Invitation Email** · **Add to Checklists: "SaaS Onboarding"** (personal instance - first-login setup tasks) · **Grant LMS Product** (training videos) · **Add to Circle(s): "New Prospect"** **[Circle transition - entry]** + tier TYPE Circle (per-answer-choice on the plan-interest question) · **Add to Schedule: "Trial Nurture"** **[Based-On Date anchor: date added]** · Send Email to Target (welcome). (On-Boarding FLOW variant: Fire FLOW Cannon(s) / Manage On-Demand FLOWs - FLOW semantics are not yet confirmed; the Checklist path is the documented-certain default.)
2. **[The trial countdown - "Trial Nurture" Schedule steps]** **+10d:** Send Email to Target (demo offer for Professional/Enterprise interest - **Click-to-Trigger** personalized "book a demo" link → Auto-Template: Email Internal(s) + booking link + **Deal Generator** onto the Enterprise Pipeline) · **+14d:** Send Email to Target (choose-your-plan, one Click-to-Trigger button per tier → checkout link). **Schedule Action Fires** is available at any step for further chaining.
3. **TRIGGER: Recurring Invoice Paid** (first paid cycle - documented anchor; Subscription Paid fires again on every successful renewal, except the last charge on a fixed-cycle plan) → **Convert to Client** **[Role transition - first money confirms the active, profitable relationship]** · **Remove from Schedule: "Trial Nurture"** (the trial countdown dies at conversion) · **Remove from Circle(s): "New Prospect" + Add to Circle(s): "Subscribed"** **[Circle transition]** · tier-Circle swap if they chose a different tier · **Add to Schedule: "Success Check-Ins"** (+7d/+30d touches) · Email Internal(s) (new paying customer).
4. **[Steady state]** The Recurring Invoice Generator (or the Subscription Plan's own cycle - 4 events configured inline at plan creation) bills per cycle; **TRIGGER: Recurring Invoice Paid** → quiet receipt / Create Note. **Upgrade:** Click-to-Trigger button on the client Dashboard → Auto-Template: Remove "Tier: Starter" + Add "Tier: Professional" **[open/close pair]** · **Manage Subscriptions** (Update) · Email Internal(s).
5. **[Churn-save & upsell sweeps - Trigger Logic, daily]** IF "Logins (30d)" < threshold AND in Circle "Tier: …" → **"Churn Save" Auto-Template:** Email Internal(s) (success owner) · Send Email to Target (help offer) · Apply Follow-Up Generator(s) (personal outreach). IF "Seats Used" ≥ plan limit AND in Circle "Tier: Starter" → **"Upsell" Auto-Template:** Send Email to Target (upgrade CTA, Click-to-Trigger) · Email Internal(s). **Enterprise QBRs:** EVERY cadence (e.g., every 3 months - cadence units are Day/Week/Month/Year) scoped to "Tier: Enterprise" → Email Internal(s) + Apply Follow-Up Generator(s).
6. **[Dunning - self-managing]** **TRIGGER: Subscription Unpaid** → **Fire Email Cannon(s)** (the update-card sequence) · **Add to Schedule: "Payment Recovery"** **[Based-On Date anchor: date added - +1d/+3d/+7d escalating]** · Add/Remove Tags (`past-due`) · Email Internal(s). **Recovery: TRIGGER: Recurring Invoice Paid** (documented) → **Remove from Schedule: "Payment Recovery"** (silence on success) · clear `past-due`. Schedule exhausts → final step: **Manage Subscriptions** (Cancel) → hands off to link 7.
7. **[Churn & close]** **TRIGGER: Subscription Canceled** → save play first: Send Email to Target with a Click-to-Trigger "accept retention offer" button → retention Auto-Template (**Manage Subscriptions** (Update) - Cancel/Update is documented; un-cancel semantics are not - flag before promising resurrection). If not saved: **Remove from Circle(s): "Subscribed" + Add to Circle(s): "Alumni"** **[Circle transition]** · **Remove LMS Product** (pairs with link 1's Grant) · **Fire Form Cannon(s)** (exit survey - **TRIGGER: Form Submitted** per answer choice branches the internal follow-up) · Add to Marketing Audience (win-back Drip - ex-customers are still prospective clients) · Email Internal(s). **TRIGGER: Subscription Expired** → the same close set + a renewal Click-to-Trigger in the expiration email.

## Gates & constraints checklist

- **No Projects before the Client Role** - the chain contains no Projects at all; if an Enterprise onboarding package ever needs one, it must anchor strictly after link 3's Convert to Client.
- **No Circles for Leads** - intake is Prospect-or-nothing; the trial burst never touches the Lead Role. (intake-Role mechanism caveat as in [service-funnel](../generic/generic-01-service-funnel.md): direct Prospect intake is a documented business option, the exact form setting isn't pinned; Convert to Client in link 3 is the documented-certain lever.)
- **No Portal access for Leads** - the Portal invitation rides the Prospect-Role trial burst.
- **Schedules are Prospect/Client-only surfaces** - "Trial Nurture", "Success Check-Ins", "Payment Recovery" only ever hold Prospects/Clients.
- **Contracts via Document Generator** - Enterprise MSA = Generate Document; the Dynamic Proposal Generator only presents.
- **No invented triggers** - Form Submitted, Recurring Invoice Paid/Generated, Subscription Paid/Unpaid/Canceled/Expired, Schedule Action Fires, Checklist Completed, Deal Moved Between Stages, Trigger Logic sweeps - all in the 72-inventory.
- **Zero-dollar purchase triggers** - whether Item/Package Purchased fires on a $0 trial invoice is unpinned; link 1 anchors on Form Submitted precisely to avoid the question.
- **Plan gates** - Send SMS steps (if dunning adds SMS) require Twilio.

## Configuration notes

- **Anchor discipline by phase:** the trial burst is payment-agnostic (Form Submitted); conversion, dunning-recovery, and per-cycle touches are money-anchored (Recurring Invoice Paid - documented); Subscription Paid fires on creation and on every successful renewal, except the last charge on a plan with a fixed number of cycles, which fires Subscription Expired instead.
- **Trial-as-Subscription-Plan variant:** if the trial is modeled as a plan, configure its 4 events **inline at plan creation** (Inline Subscription Plan Events) - build once, cover every subscriber.
- **Dual-face discipline:** the Known-Target face must not refire the onboarding burst on returning buyers - no second Portal invitation, no duplicate Checklist.
- **Trigger Logic scoping:** Circle-scope every sweep so thresholds only evaluate the intended tier; usage-field population is external (import/API/staff - outside what is documented here).
- **Open/close pairs:** every tier swap is Remove + Add; every Schedule Add has its Remove (conversion, recovery, cancel).
- **Re-enrollment (returning churned customer):** remove/re-add them to "Trial Nurture" - scheduled sends flag once and never refire without the reset pair.
- **Cancellation-prevention FLOW** (the niche template's ask): Fire FLOW Cannon(s) exists in the action inventory but FLOW semantics are unpinned - the documented-certain save path is the email + Click-to-Trigger retention Auto-Template in link 7.

## Template Library shortcuts

- Checkout Form design + Saved Item / trial Subscription Plan definitions as starting points.
- Onboarding Checklist content and the LMS training course from the Library rather than blank builds.
- Dunning Email Cannon / Email Template set, win-back Drip Sequence Template.
- Tier Dashboard designs (one per tier Circle) + the "New Prospect" trial Start Page.

## Author hints (for cross-account sharing)

- **Commerce assets:** the trial Item / Subscription Plan(s) per tier, events configured inline.
- **Circles expected:** TYPE "Tier: Starter/Professional/Enterprise"; STEP "New Prospect", "Subscribed", "Alumni" (shared ladder - note the deliberate absence of "In Delivery").
- **Generators expected:** Checklist Generator ("SaaS Onboarding"), LMS Product assignment, Recurring Invoice Generator, Deal Generator (Enterprise).
- **Schedules expected:** "Trial Nurture" (+10/+14), "Success Check-Ins" (+7/+30), "Payment Recovery" (+1/+3/+7).
- **Custom Fields expected:** usage fields ("Logins (30d)", "Seats Used") with thresholds annotated - and the external population method flagged as the recipient's own integration work.
- **Auto-Templates expected:** "Churn Save", "Upsell", "Retention Offer", "QBR", tier-swap templates behind upgrade buttons.
- **Staff fields:** Coordinator (success owner) re-points to recipient staff.

## Next

- [Niche chain index](index.md)
- [Chain index](../index.md)
