# Generic chain 04: Quiz-Qualified

- Purpose: A worked example of a business that qualifies prospective clients with a quiz at the door and routes each answer down a different path.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

*Best-practice example - gravity, not rails. A customer's specific, deterministic
workflow always wins; this chain informs gaps and demonstrates the pattern.*

## When this chain fits

The business qualifies prospective clients at the door: a short quiz sorts "ready to
buy" from "needs nurturing," and each answer set routes the prospective client down a
completely different path - qualified goes straight into the sales close, unqualified
goes into long-term nurture instead of consuming sales time. Fits agencies,
consultants, coaches, and any high-ticket service where talking to unqualified
prospective clients is the expensive failure mode.

## The daisy chain

1. **ENTRY - Quiz Form submitted** (Kickoff Form Variant - "Qualify with a Quiz +
   Kickoff for Known & Unknown Targets"). The prospective client answers the quiz; the
   Kickoff machinery (Onboarding + Assignments + Automations) creates/updates the CRM
   Target with the form's assignments. **DECISION POINT #1 lives on this form:**
   **Form Submitted** is configurable **per answer choice** - different Automations for
   different answers, all wired on the same form.
   - *Role design (gate-critical):* have the form's Assignments set the incoming Role
     to **Prospect** - completing a qualification quiz IS this business's "ready for
     the CRM" threshold (a per-business decision; the ladder has no must-pass-through
     rule). Proposals, Circles, and Portal access are all legal from the Prospect Role
     up, so every branch below stays inside the gates with zero in-branch conversion.
     The exact form setting that chooses the intake Role is
     assumed (form Assignments) but not yet confirmed. See [entry-points](../../satellites/entry-points.md). The chain's gate-safety argument rests on this assumption.
2. **Qualified answer choice → the "Qualified" branch fires** (packaged as an
   Auto-Template): **Email Internal(s)** (hot-prospective-client alert) → **Set
   Salesperson** / **Set Coordinator** (the right human owns them instantly) →
   **Dynamic Proposal Generator** → a **Direct Proposal** assigned to the Target, built
   from their data. **Send Email to Target** tells them it's coming. Assets produced:
   Direct Proposal, staff assignments.
3. **Unqualified answer choice → the "Nurture" branch fires** (a second Auto-Template):
   **Add to Marketing Audience** (the Audience has a **Drip Sequence Template** loaded,
   so the full autoresponder set generates for them) → **Send Email to Target**
   (helpful, not-now positioning). No sales assets fire. Assets produced: Marketing
   Audience membership, running Drip Sequence.
4. **TRIGGER - Proposal Approved** (qualified path) → **Generate Document** (Document
   Generator merges the Target's data into the contract - contracts are Documents,
   never Proposals) → agreement out for eSignature.
5. **TRIGGER - Document Fully Signed (Contact)** → **Convert to Client** (**ROLE
   TRANSITION: Prospect → Client**) → **On-Demand Invoice Generator** → Invoice
   assigned. Conversion must land before any Project exists - this ordering is the gate.
6. **TRIGGER - Invoice Generator Paid** (configured once on the Generator - covers
   every Invoice it produces) → **Apply Project Generator** → the delivery Project
   materializes. **GATE: only now, at the Client Role, may a Project exist.**
   **TRIGGER - Project Generated** (on the Generator) fires the onboarding stack:
   **Add to Circle(s)** "In Delivery" (**CIRCLE TRANSITION** - Portal, Dashboard,
   Menus, and Files reconfigure around the new wristband), **Send Portal Access
   Invitation Email**, **Apply Folder Generator**.
7. **Nurture-path return loop:** the Drip Sequence emails carry **personalized
   Click-to-Trigger links** - each recipient's link fires the "Qualified"
   Auto-Template on *them*. When the prospective client clicks "I'm ready," they
   re-enter at step 2's qualified branch without re-taking the quiz. (**Drip Sequence
   Step Fires** can chain further logic per step.)

**Alternative decision mechanism - Click-to-Trigger A/B/C buttons:** instead of (or
alongside) per-answer branching, present the choice as three **Button Blocks** on a
Portal Page ("Which describes you? A / B / C"), each wired to its own Auto-Template - 
the prospective client self-selects their path with one click, firing the entire
Automation set for that choice. The same pattern works on **Menu Items**, **Images &
Icons** in the Content Block Editor, **Checklist Item links**, and personalized email
links. Portal Page buttons require login, so this variant belongs after intake has
assigned an access-capable Role (Prospect+) and Portal access has been granted - email
links are the surface that reaches the nurture branch where no Portal access exists.

**Quiz immutable-snapshot behavior:** each quiz assignment generates a personal quiz
instance with its content **frozen into an immutable snapshot** - later edits to the
Quiz blueprint never change what already-assigned Targets see. Consequences: (a)
rewording questions mid-campaign never corrupts in-flight responses; (b) do not expect
edits to retroactively fix a live intake - already-generated instances keep the old
questions; (c) because the per-answer-choice Automations reference the answer choices
themselves, review the branch wiring whenever the quiz's choices are edited.

## Gates & constraints checklist

- **No Projects before the Client Role - RESPECTED.** Apply Project Generator fires
  only on **Invoice Generator Paid**, strictly after **Convert to Client**. Never wire
  a Project Generator to Proposal Approved - that is the canonical gate violation.
- **No Circles for Leads - RESPECTED.** Intake assigns the Prospect Role (not Lead)
  precisely so Circle transitions ("In Delivery" at step 6) are legal. If a business
  insists on Lead-at-intake, strip **all** Add to Circle(s) actions from both branches
  until a conversion has occurred.
- **No Portal access for Leads - RESPECTED.** The Portal invitation and any Portal
  Page button surfaces appear only after the Prospect Role exists. Email links are the
  Click-to-Trigger surface used before Portal access.
- **Prospect/Client-only surfaces - RESPECTED.** Dynamic Proposal Generator,
  Generate Document, and CRM-Target Schedules (if used instead of a Drip Sequence for
  nurture timing) all require Prospect+ - satisfied by the intake Role assignment.
- **Plan gates - FLAG.** New **Menu Items** (if used as a Click-to-Trigger surface)
  require the Thrive or Pinnacle plan; Button Blocks on a Portal Page carry no such
  gate and are the plan-safe surface. **Send SMS** steps require Twilio.

## Configuration notes

- **Per-answer-choice is configured on the form's own Form Submitted trigger** - one
  form carries both branches; do not build two forms.
- **Package each branch as an Auto-Template** and reference it from the per-answer
  configuration - branch logic stays editable in one place. Applying an Auto-Template
  inside any Configure Automations modal is **additive** (never overwrites Automations
  already present) and **degrades gracefully** (actions unavailable in that part of the
  platform simply don't load) - the same branch templates are safe to reuse on the
  Click-to-Trigger buttons.
- **Open/close pairs:** every **Add to Circle(s)** in a branch should name the
  **Remove from Circle(s)** that fires at the next step transition; **Apply
  Follow-Up Generator(s)** (if sales follow-ups are added to the qualified branch)
  pairs with **Cancel Remaining Follow-Ups** on Proposal Approved so a decisive
  prospective client stops getting chased.
- **The nurture return loop needs no re-quiz:** the personalized email link fires the
  Auto-Template on the clicking recipient - the decision travels inside the email.
- **Snapshot discipline:** treat quiz answer-choice edits as a schema change - re-check
  the per-answer Automation wiring after any edit, since running instances are frozen.

## Template Library shortcuts

- **Forms travel through the Library** - install a quiz/intake form design instead of
  building from zero.
- The delivery **Project Generator travels with its Task Template** as a pair - pull
  both, not just the shell.
- Portal Page layouts for the A/B/C button page: install a starting-point design and
  re-wire the three Button Blocks to the account's own Auto-Templates.
- **Do not confuse the automation path with Proposal Templates:** the chain's proposal
  step is always the **Dynamic Proposal Generator**; Proposal Templates are static
  starting points for hand-built proposals only.

## Author hints (for cross-account sharing)

- **Auto-Templates expected:** "Quiz: Qualified", "Quiz: Nurture", and (button variant)
  "Path A / B / C" - recipients must recreate these and re-point the form's
  per-answer-choice Automations and the Button Blocks at them.
- **Marketing Audience + Drip Sequence Template expected** for the nurture branch - 
  the Audience must exist with its drips loaded before the branch can add anyone.
- **Generators expected:** Dynamic Proposal Generator (blueprint Proposal), Document
  Generator (the contract), On-Demand Invoice Generator, Project Generator (delivery,
  optionally + Task Template and Folder Generator).
- **Circles expected:** "In Delivery" (the delivery experience). Optional:
  "Nurture" if the business wants Circle-segmented Portal content for unqualified
  prospective clients (Prospect Role required).
- **Custom Fields (optional):** a Contact Custom Field for qualification notes/score,
  stamped by **Set Custom Field Value** in the qualified branch.
- **Form:** the Quiz Form itself travels, but its per-answer-choice Automations do not
 - annotate each answer choice with the intended branch template.

## Next

- [Chain index](../index.md)
- [The Automation Model](../../satellites/automation-model.md)
- [Generic chain 01, Service Funnel](generic-01-service-funnel.md)
