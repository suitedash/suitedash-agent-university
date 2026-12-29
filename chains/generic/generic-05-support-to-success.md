# Generic chain 05: Support to Success

- Purpose: A worked example of an existing client relationship where a resolved support issue leads to a check-in and, when fitting, an expansion offer.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

*Best-practice example - gravity, not rails. A customer's specific, deterministic
workflow always wins; this chain informs gaps and demonstrates the pattern.*

## When this chain fits

The business already has clients, and support is its highest-trust moment: a resolved
issue is the single best opening for an expansion conversation. This chain routes
every support interaction through resolution → structured post-resolution experience →
satisfaction check → upsell path, so support stops being a cost center and starts
feeding the pipeline. Fits agencies, IT/managed services, consultants, and any
recurring-relationship service business.

## The daisy chain

1. **ENTRY - Support Form submitted** (Kickoff Form Variant - "New Support Ticket +
   Kickoff for Known & Unknown Targets"). This chain uses the **Known-Target face**:
   the form is separately configured for people already in the system - the existing
   client submits, the Support Ticket is created, and the Kickoff machinery fires
   alongside. **TRIGGER - Form Submitted** runs the intake stack: **Email
   Internal(s)** (route the ticket to the right staff member) → **Set Coordinator**
   (one named human owns this client) → **Add/Remove Tags** ("support-open" on) →
   **Send Email to Target** (received, here's what happens next). Assets produced:
   Support Ticket, staff alert, ownership.
2. **Staff resolution flow (human step).** Staff works the ticket. The documentation trigger
   inventory has **no ticket-status Automation Opportunity**, so the handoff out of
   resolution is the documented human trigger: the staff member fires the **"Resolved"
   Auto-Template from the client's Dashboard - the 3-click manual path** ("when human
   decision points lead to action"). The template runs: **Add/Remove Tags**
   ("support-open" off, "support-resolved" on) → **Apply Follow-Up Generator(s)** (a
   ~3-day check-in Follow-Up lands on the staff calendar) → **Add to Circle(s)**
   "Recently Resolved" (**CIRCLE TRANSITION**).
3. **Start Page interstitial (the post-resolution experience).** The "Recently
   Resolved" Circle is tied to a **Start Page**: at the client's next login they land
   on a "Your issue is resolved - how did we do?" page (feedback prompt, helpful
   resources, next-step options) **instead of their Dashboard**. When the window
   closes, an Automation fires **Remove from Circle(s)** and the client returns to
   their normal Dashboard - temporary redirection, fully automation-driven, no
   per-person configuration.
4. **TRIGGER - Follow-Up Marked Complete** (the check-in call happened) → the
   satisfaction **DECISION POINT**, fired by the staff member's choice of two 3-click
   Auto-Templates (or by per-answer-choice Automations on a feedback Form delivered via
   **Fire Form Cannon(s)**):
   - **Satisfied → expansion stack.** Present upgrade paths as **Click-to-Trigger
     buttons A/B/C** right on the Start Page / a Portal Page - each Button Block fires
     its own Auto-Template, the client self-selects with one click - **or** staff
     fires the **Dynamic Proposal Generator** → a Direct Proposal for the upsell.
   - **Unhappy → recovery stack.** **Email Internal(s)** (escalation) → **Apply
     Follow-Up Generator(s)** (sooner, personal) → the client stays out of every
     expansion surface until recovery completes.
5. **TRIGGER - Proposal Approved** (expansion close) → **Generate Document** (the
   agreement, merged with the client's data - contracts are Documents, never
   Proposals) → **TRIGGER - Document Fully Signed (Contact)** → **On-Demand Invoice
   Generator** → **TRIGGER - Invoice Generator Paid** → **Apply Project Generator** →
   the new engagement's delivery Project materializes. The client already holds the
   Client Role, so the Project is legal the moment it fires. **TRIGGER - Project
   Generated** (on the Generator) fires the new-engagement onboarding stack: Circle
   swap "Recently Resolved" → "In Delivery" (**CIRCLE TRANSITION**), **Apply
   Folder Generator**.
6. **Open/close hygiene throughout:** if the client books/buys before the check-in,
   the purchase-side Automation includes **Cancel Remaining Follow-Ups** - the
   completion-cancels half of the reminder pattern, so a responsive client is never
   chased. Every Circle add names its later removal.

## Gates & constraints checklist

- **No Projects before the Client Role - RESPECTED (by design and by sequence).**
  The Target enters as an existing Client, so every Project Generator in the chain
  fires for a Client. If the chain is adapted for the form's **Unknown-Target face**
  (a stranger submits the public support form), no Project Generator may fire before
  **Convert to Client** has run.
- **No Circles for Leads - RESPECTED.** "Recently Resolved" and "In Delivery"
  only ever receive Clients here. The Unknown-Target face must carry **no Circle
  actions** until the Target holds a Circle-eligible Role (Prospect or Client).
- **No Portal access for Leads - RESPECTED.** The Start Page interstitial
  presupposes an authenticated login; only existing Clients receive it in this chain.
- **Prospect/Client-only surfaces - RESPECTED.** Proposal/Document/Invoice
  Generators fire only for the existing Client. CRM-Target Schedules, if substituted
  for the Follow-Up Generator check-in, list only Prospect/Client Roles - satisfied.
- **Plan gates - FLAG.** New **Menu Items** require Thrive/Pinnacle (only relevant
  if menus are used as extra Click-to-Trigger surfaces - Button Blocks are plan-safe).
  The **Support menu is platform-controlled** (Support module settings), NOT Custom
  Menus - never promise to show/hide it per Circle.

## Configuration notes

- **The resolution handoff is deliberately manual (3-click Auto-Template).** With no
  ticket-status trigger in the documentation inventory, the staff member's click IS the
  resolution signal - this is the canonical use case for the manual path. If a future
  documentation adds ticket triggers, swap the handoff to fire on status change with no
  other redesign.
- **Start Page mechanics:** the override is Circle-tied; **Remove from Circle(s)**
  restores the Dashboard landing automatically. It is not yet confirmed whether an individually-assigned Dashboard
  defeats a Circle-tied Start Page at login
  ([portal-content](../../satellites/portal-content.md)) - verify the behavior in-portal before relying on either
  outcome.
- **Use the Follow-Up Generator for the check-in**, not hand-created Follow-Ups - 
  **Cancel Remaining Follow-Ups** reaches only Follow-Ups added by a Follow-Up
  Generator, and the **Follow-Up Marked Complete** trigger is what fires step 4.
- **Auto-Template application is additive and degrades gracefully** - the "Resolved"
  template is safe to apply from the Dashboard even if some of its actions are
  contextually unavailable; the available ones load.
- **Dual-face forms:** configure the Support Form's Known-Target face for the existing
  client (pre-identified, ticket-first); leave the Unknown-Target face minimal and
  free of Circle/Portal actions (see gates).

## Template Library shortcuts

- **The Support Form travels** - install a proven layout and re-point its Form
  Submitted Automations.
- **The "Recently Resolved" Start Page / Portal Page layout** - install the design;
  re-wire the A/B/C Button Blocks to the account's own expansion Auto-Templates.
- **The delivery Project Generator + its Task Template travel as a pair** for step 5.
- **The feedback Form** (delivered by Fire Form Cannon(s)) - install rather than build.

## Author hints (for cross-account sharing)

- **Circles expected:** "Recently Resolved" (must be tied to the Start Page) and
  "In Delivery" (the delivery experience).
- **Auto-Templates expected:** "Resolved" (staff-fired, 3-click), "Expansion A / B /
  C" (button-fired), "Recovery" - recipients recreate these and re-point the Button
  Blocks and the staff Dashboard action at them.
- **Generators expected:** Follow-Up Generator (3-day check-in), Dynamic Proposal
  Generator (upsell), Document Generator (agreement), On-Demand Invoice Generator,
  Project Generator (+ Task Template, Folder Generator).
- **Assets expected:** the Start Page itself, the expansion Portal Page (if separate),
  the feedback Form, and the Support Form with both faces configured.
- **Custom Fields (optional):** a "Last CSAT" Contact Custom Field stamped via **Set
  Custom Field Value** from the satisfaction branches for later segmentation.
- **Staff-side note:** annotate WHICH staff Role/Team answers tickets (configured in
  the Support module's settings, not Custom Menus).

## Next

- [Chain index](../index.md)
- [Portal Content](../../satellites/portal-content.md)
- [Niche chain 25, Software / IT](../niche/niche-25-software-it.md)
