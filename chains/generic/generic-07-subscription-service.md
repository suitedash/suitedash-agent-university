# Generic chain 07: Subscription Service

- Purpose: A worked example of a business that sells ongoing access billed on a cycle, including failed payments and cancellation.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins; amputate or reorder steps to match it.

A business sells ongoing access - a membership, a retainer, a maintenance plan, a
coaching continuity program - billed on a cycle rather than once. The prospective
client pays to start, receives a standing member experience (Portal content, member
Dashboard, possibly an LMS Product) for as long as they pay, and the relationship must
handle the full lifecycle gracefully: failed payments get dunned, cancellations get
offboarded cleanly. This chain is the open/close action-pair habit made visible: every
grant has a matching revoke.

## The daisy chain

1. **ENTRY - Checkout Form (payment first).** The prospective client buys the
   Subscription Plan through a Checkout Form (the payment-specialized Kickoff Form
   Variant - purchase + Kickoff machinery in one submission). The Unknown-Target face
   of the Variant creates the CRM Target; the Known-Target face can be separately
   configured for existing Contacts buying an additional plan.
   *Alternative entry for considered purchases:* the Dynamic Proposal Generator fires a
   Direct Proposal containing the plan; **TRIGGER: Proposal Approved** (with the
   Subscription Plan as a line item - the 4 subscription events are configurable inline
   via Inline Subscription Plan Events when the plan is created from the billing
   document's line item) starts the same chain. Either door converges at link 2.
2. **TRIGGER: Subscription Paid** (1 of the 4 events on every Subscription Plan:
   Paid / Unpaid / Canceled / Expired) → the member experience is granted, all in one
   Automation set:
   - **Grant LMS Product** (if the plan includes course/resource content - the "Learn"
     menu builds itself from this assignment)
   - **Add to Circle(s)** - e.g., "Members." The Circle is the pre-created
     experience: member Dashboard (Circle-level Dashboard assignment outranks Role),
     member Portal Pages, member Menu Items, Shared Folders - all reconfigure at next
     login because the wristband changed, not because anyone was configured by name.
   - **Send Portal Access Invitation Email** - if Portal access wasn't granted at
     checkout.
   - **Subscription Paid runs again on every successful renewal** (except the last one on
     a plan with a fixed number of cycles). Steps meant to happen once, such as the Portal
     invitation and a welcome email, must sit where they run only once.
   - Resulting assets: LMS Product ownership, Circle membership, Portal access.
3. **The billing cycle runs itself.** Each cycle the Subscription Plan charges the
   subscriber's saved payment method and records the payment on the subscription. It
   creates no new Invoice. **Never add a Recurring Invoice Generator for the same fee: the
   member would be billed twice.** Optional touchpoint: **TRIGGER: Subscription Paid** runs
   on each successful renewal → thank-you, that cycle's delivery, or a quiet Create Note
   for the record. On a plan with a fixed number of cycles, the last charge runs
   **TRIGGER: Subscription Expired** instead (link 6).
4. **TRIGGER: Subscription Unpaid (dunning - the self-managing reminder pattern).**
   Payment fails →
   - **Email Internal(s)** - staff alert with the Target's details (someone may call).
   - **Add to Schedule** - a "Payment Recovery" Schedule: Relative Dates swiveling off
     the Based-On Date (date added to the Schedule) at +1d, +3d, +7d with escalating
     tone (gentle card-update prompt → firmer notice → final warning naming the access
     that will be lost). Send Email to Target / Send SMS at each step.
   - *Decision point:* if payment succeeds, **TRIGGER: Subscription Paid** fires again
     → **Remove from Schedule** ("Payment Recovery") - reminders stop automatically,
     no staff action. This is the self-managing pattern: the structure escalates if
     they don't act and silences itself when they do.
   - If the Schedule exhausts without recovery, its final step can fire **Manage
     Subscriptions** (Cancel) - handing off to link 5 so offboarding is identical
     whether the cancellation was voluntary or forced.
5. **TRIGGER: Subscription Canceled** → the close half of every pair, in one set:
   - **Remove from Circle(s)** - "Members" wristband comes off; member
     Dashboard, Portal Pages, and Menus disappear at next login (Circle transition,
     zero per-person edits).
   - **Remove LMS Product** - course access revoked (pairs with the Grant at link 2).
   - **Fire Form Cannon(s)** - deliver a short exit-survey form; **TRIGGER: Form
     Submitted** on that survey (optionally per answer choice - "too expensive" vs.
     "missing feature" can fire different internal follow-ups) captures the reason.
   - **Add to Circle(s)** - "Alumni / Former Members" (a win-back audience with its own
     Pages and marketing); optionally **Add to Marketing Audience** for a long-tail
     win-back Drip Sequence. Ex-members are still prospective clients for the future.
   - **Email Internal(s)** - close the loop with the account's Coordinator.
   - Resulting assets: revoked access, exit-survey data, Alumni Circle membership.
6. **TRIGGER: Subscription Expired** (a plan that reaches its natural end rather than
   canceling) → the same close set as link 5, minus the dunning history - plus an
   optional renewal path: a Click-to-Trigger **Button Block** in the expiration email
   ("Renew now") fires an Auto-Template that re-grants everything from link 2. The
   personalized email link fires on that recipient - no login, no staff touch.

## Gates & constraints checklist

- **Projects only for the Client Role - respected.** Nothing in this chain fires a
  Project Generator. If the subscription includes deliverable work (e.g., a monthly
  service), the Target must hold the Client Role before **Apply Project Generator** is
  proposed - verify the checkout/proposal flow converts them to Client, never fire a
  Project at a Prospect.
- **Circles only for Prospects/Clients - respected.** Every Add/Remove Circle(s)
  step here assumes the buyer entered at (or was converted to) Prospect or Client. A
  checkout buyer is a paying customer - design the entry so they never sit at Lead
  while Circles are being assigned. Never propose a member Circle for a Lead.
- **Portal access only for Prospects/Clients - respected.** The Portal invitation
  (link 2) rides the same Role assumption as Circles.
- **Schedules target Prospect/Client Roles only - respected.** CRM-Target Schedules
  list only Prospects/Clients; the dunning Schedule (link 4) is consistent with the
  buyer's Role.
- **No Subscriber Form / General Form anywhere - respected.** Entry is a Checkout
  Form (full Kickoff Form Variant) or a Dynamic Proposal Generator - both legitimate.
- **Contracts, if any, use Document Generator - respected.** A membership agreement
  is a signed Document (Generate Document), never a Proposal artifact.

## Configuration notes

- **Open/close pairs are the design spine:** Grant LMS Product ↔ Remove LMS Product;
  Add to Circle(s) ↔ Remove from Circle(s); Add to Schedule ↔ Remove from Schedule.
  Audit the chain by checking that every open at link 2 has its close at link 5.
- **Configure subscription Automations at the Plan, not per buyer.** The 4 events
  (Paid/Unpaid/Canceled/Expired) configured once on the Subscription Plan cover every
  subscriber the plan ever has - Generator/Template-level scoping, build-once-run-many.
- **Canceling does not undo the grants at link 2.** An LMS Product, Circle or Community
  given by an Automation stays until an Automation removes it, so links 5 and 6 both need
  the full close set. The few things a subscription ends by itself are in
  [automation-model](../../satellites/automation-model.md) (What a subscription ends by itself).
- **Re-enrollment requires the remove/re-add pair.** If a canceled member re-subscribes
  and must re-run a Schedule (e.g., the onboarding drip), remove and re-add them - 
  scheduled items are flagged once sent and will not re-fire unless reset.
- **Bill each fee one way only.** Use a Subscription Plan when access should follow
  payment. Use a Recurring Invoice Generator *instead of* the plan when the customer needs
  a separate numbered Invoice each period, or pays by check or wire. Removing someone from
  the "Members" Circle does not stop a subscription; only canceling it does.
- **Start Page interstitial option:** put new members in a "Members - Onboarding"
  Circle tied to a Start Page for their first week (orientation page at login), then an
  Automation removes that Circle and they land on the standard member Dashboard.
- **Exit survey uses a General Form mid-workflow** (data collection from a Known
  Target). Whether General Forms are in scope mid-workflow is not yet confirmed ([entry-points](../../satellites/entry-points.md)); never as an entry point either way. A Form
  Cannon-fired Update Form is the documented-safe alternative.

## Template Library shortcuts

- UNCONFIRMED whether Schedules travel through the Template Library - if they
  do, pull a pre-built **Dunning Schedule** rather than writing Relative-Date steps
  from scratch; otherwise the Relative-Date skeleton here is the build spec.
- Pull the **member onboarding email set** (welcome + Portal invitation + orientation)
  as Email Templates and start the sequence from a step that runs only once, not from
  Subscription Paid, which repeats on renewals.
- Pull a **cancellation exit-survey form** and attach it as the Form Cannon asset.

## Author hints (for cross-account sharing)

A recipient account needs annotated: the **Subscription Plan** (name, price, cycle - 
and that its 4 event Automations carry the whole chain); the **Circles** ("Members - 
Active", "Alumni / Former Members", optional "Members - Onboarding" Start-Page Circle)
with their Dashboard/Portal Page/Menu assignments; the **LMS Product** being granted;
the **"Payment Recovery" Schedule** with its Based-On Date choice (date added)
and Relative-Date steps; the **exit-survey form**; and the **renewal Auto-Template**
behind the Click-to-Trigger button.

## Next

- [Chain index](../index.md)
- [Generic chain 03, Checkout-Led Instant Client](generic-03-checkout-led-instant-client.md)
- [Automation Actions](../../satellites/automation-actions.md)
