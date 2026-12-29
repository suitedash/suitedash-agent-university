# Generic chain 10: Lead Nurture to Client

- Purpose: A worked example of a business that builds an audience, nurtures it, and moves people up the Role ladder one qualification at a time.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A business plays the long game: it collects an audience, warms it with marketing, and
moves people up the ladder one qualification at a time - Subscriber → Lead → Prospect
→ Client - instead of selling at the door. This chain is the complete CRM model in
motion, and it is the reference for the **Role gates**: every transition is marked
with what the platform newly permits (and still forbids) at that rung. No rung is
mandatory - businesses skip levels all the time - but when a business *wants* the full
ladder, this is the best-practice shape. **Like every chain: gravity, not rails - 
a customer's stated process always wins; rungs are skippable, never mandatory.**

## The daisy chain

1. **PRE-ENTRY - the Subscriber level (marketing only, NOT in the CRM).** The
   prospective client joined a **Marketing Audience** - they are a Subscriber: an
   email address plus whatever name they gave, no Contact record, invisible in
   Contacts. (The mechanism that collects Subscribers - the Subscriber Form - is a
   **"Pre-Entry Point"**: it enters a Target into *marketing*, not into the CRM.
   This chain begins with the Audience already populated; the Workflow Designer
   never proposes the Subscriber Form itself.)
   - **Nurture engine:** a **Drip Sequence Template** loaded into the Email Marketing
     List generates the full autoresponder set - sends at Relative Dates (+3d, +7d,
     +14d) swiveling off the Based-On Date (signup date). **TRIGGER: Autoresponder
     Drip Fires** / **TRIGGER: Drip Sequence Step Fires** mark each interval - 
     usable for internal logging or branching a "hot topic" side sequence.
   - Content of the drip: teach, prove, and always carry a call to action that leads
     to the bite in link 2. Email CTAs can themselves be Click-to-Trigger
     personalized links - each recipient's link fires on *them*.
2. **THE BITE - Subscriber → CRM entry (identity resolution).** The Subscriber
   interacts: they submit a **Kickoff Form** (or another Kickoff Form Variant - 
   Quiz Form if qualification should happen at the door, Booking Form if the bite
   is a call) linked from a drip email or a Landing Page. The form's Kickoff
   machinery creates the CRM Target - the prospective client enters the CRM as a
   **Lead**.
   - **Identity resolution:** the platform recognizes the biting Subscriber - they
     **remain a Subscriber in the Audience AND now exist in the CRM**. One person,
     two levels; no duplicate, no lost marketing history. (This is also why adding
     to an Audience stays optional at later rungs - you *want* Clients to keep
     receiving marketing.)
   - **⛔ ROLE GATE - Lead:** in the CRM, but **no Portal access** (no
     username/password), **no Circle membership** (Leads cannot be in Circles), **no
     Projects, no Proposals/Estimates/Documents**. What a Lead *can* have: scheduled
     events/Follow-Ups, Notes, Tags, Audiences. Everything in the next link stays
     inside that fence.
3. **Lead-level touch sequence.** **TRIGGER: Form Submitted** on the bite form →
   - **Apply Follow-Up Generator(s)** - the classic sales-cycle touch sequence
     materializes on the calendar (call +2d, email +5d, check-in +10d) - the
     Lead-legal relationship builder.
   - **Send Email to Target** - immediate value delivery (the resource the drip
     promised).
   - **Set Coordinator** + **Create Note** (source: which drip/step produced the
     bite) + **Add/Remove Tags**.
   - *Self-managing habit:* when the prospective client replies or books,
     **TRIGGER: Follow-Up Marked Complete** (or the booking trigger) fires **Cancel
     Remaining Follow-Ups** - the sequence stops because it worked.
4. **QUALIFIED - convert to the Prospect Role.** A qualification threshold the
   business defines - a discovery call completed (Appointment Completed), a quiz
   threshold (per-answer-choice Form Submitted branching), or a human decision
   (3-click Auto-Template from the Contact Dashboard) - fires the transition:
   - Convert Lead → **Prospect** - a staff-performed Role change (the Automation
     Suite's Role action covers Prospect → Client as **Convert to Client**; the
     Lead → Prospect step is done by the Team Member, typically riding the same
     3-click Auto-Template moment or the qualification decision).
   - **⛔ ROLE GATE - Prospect:** Portal access now **optional and recommended as a
       sales tool**; sales assets unlocked (Estimates, Proposals, Documents for
       signature); **Circle membership now legal**; **STILL no Projects** - a Project
       means an exchange-of-value relationship, which is by definition a Client.
   - The Prospect welcome set: **Send Portal Access Invitation Email** +
     **Add to Circle(s)** - e.g., "Qualified Prospects," whose Portal Pages hold
     case studies and work samples (the Portal-as-sales-tool pattern: design the
     proof once around the Circle, drop each qualified prospective client in).
   - **TRIGGER: Prospect Confirms Account & Logs In** (Company settings → Onboarding
     Automations) → the prospect is now browsing the proof: Email Internal(s) to the
     Salesperson ("they're inside, call now"), optionally **Set Salesperson** and
     **Create a New Deal** / **Deal Generator** onto the Pipeline; **TRIGGER: Deal
     Moved Between Stages** (move-in/move-out per Stage) drives stage-appropriate
     nudges.
   - Optional **Add to Schedule** - Prospect-Role-legal - a proof-nurture Schedule
     (case study +3d, ROI one-pager +7d) around the Based-On Date of qualification.
5. **THE CLOSE - Dynamic Proposal Generator.** At the right stage (Deal move, button
   click, or staff trigger): **Dynamic Proposal Generator** → a Direct Proposal
   assigned to the prospective client on the fly. (Contracts, if the deal needs one,
   ride **Generate Document** - the Document Generator with eSigning; signed-agreement
   Automations hang on **TRIGGER: Document Fully Signed (Contact)**. Proposals
   present; Documents sign - never conflate.)
   - **TRIGGER: Proposal Approved** → the conversion set fires.
   - **TRIGGER: Proposal Rejected** → the salvage path: Email Internal(s), Add to
     Schedule (a longer-cycle nurture), Deal moved to a "Nurture" Stage - a lost
     deal is still a Subscriber and a Prospect, not a deletion.
6. **Convert to the Client Role → Onboarding.** The Proposal Approved set:
   - **Convert to Client** - the Role action that unlocks the final rung.
     **⛔ ROLE GATE - Client:** all gates open - **Projects now legal**, Portal
     access, Circles, everything.
   - **Apply Project Generator** - *now*, and only now: the delivery Project
     materializes (Task Template due dates as Relative Dates off the Based-On Date - 
     kickoff date or a Custom Field date collected at intake).
   - **On-Demand Invoice Generator** (or Recurring Invoice Generator for retainer
     work) - **TRIGGER: Invoice Generator Paid** confirms the money and can advance
     the onboarding phase.
   - **Circle transition:** Remove from Circle(s) "Qualified Prospects" → Add to
     Circle(s) "Onboarding - Clients" (Dashboard-swap: the sales-proof experience is
     replaced by the client-onboarding experience at next login) - the open/close
     pair executed in one Automation set.
   - **TRIGGER: Client Confirms Account & Logs In** → onboarding officially engaged;
     from here the chain hands off to the standard delivery/onboarding chain.
   - **Marketing continuity:** the new Client *remains* a Subscriber - optionally
     **Remove from Marketing Audience** (prospect nurture) / **Add to Marketing
     Audience** (client newsletter) so the drip they receive matches the
     relationship. The ladder's open/close habit applies to Audiences too.

## Gates & constraints checklist

- **No Projects before the Client Role - verified at every rung.** Links 2-5
  contain zero Project machinery; **Apply Project Generator** appears only at link 6,
  after **Convert to Client**. The forbidden pattern "Prospect signs → Project
  fires" is explicitly replaced with "Prospect signs → Convert to Client → Project
  Generator fires."
- **No Circles for Leads - verified.** Link 3 (Lead level) uses only Follow-Ups,
  Notes, Tags, Audiences, and emails. The first Add to Circle(s) is at link 4,
  gated on the Prospect conversion.
- **No Portal access for Leads - verified.** Send Portal Access Invitation Email
  appears only at link 4 (Prospect) - never at Lead.
- **Schedules list only Prospect/Client Roles - verified.** The proof-nurture
  Schedule (link 4) and salvage Schedule (link 5) are applied post-Prospect
  conversion; Lead-level nurturing uses the Follow-Up Generator instead.
- **Subscriber Form never proposed - verified.** Link 1 begins with the Audience
  already populated and names the Subscriber Form only to mark it out of scope (a
  Pre-Entry Point, per the entry-points exclusion rules).
- **General Form not used as an entry - verified.** The bite is a Kickoff Form
  Variant (full Kickoff machinery); General Forms, if any, would be mid-workflow
  data collection only.
- **Contracts via Document Generator, presentations via Dynamic Proposal Generator
 - verified** (link 5 keeps the two mechanisms distinct).
- **Identity resolution honored - verified.** Link 2 documents that the biting
  Subscriber remains a Subscriber and gains a CRM record - no "move from Audience
  to CRM" framing anywhere; Audience membership is additive and optional at every
  rung.

## Configuration notes

- **Design each rung's Automation set against that rung's fence.** The practical
  habit: when building the Lead-level set, keep the action palette mentally filtered
  to Lead-legal actions (no Circle, no Portal invite, no Generators that produce
  client-facing sales assets). The platform will refuse or silently waste the rest.
- **The two confirm-login triggers are distinct Automation Opportunities** - 
  Prospect Confirms Account & Logs In vs. Client Confirms Account & Logs In,
  configured in Company settings → Onboarding Automations. Use the Prospect one for
  the "they're browsing the proof" sales alert; the Client one for onboarding
  engagement. Don't expect one trigger to cover both rungs.
- **Qualification is the chain's deliberate human/algorithm decision point.**
  Options, in increasing automation: staff-applied 3-click Auto-Template (human
  judgment), per-answer-choice Form Submitted branching (structured judgment - 
  e.g., Quiz Form budget answers), Trigger Logic daily sweeps (IF engagement Custom
  Field ≥ threshold → **Email Internal(s) alerting staff to convert**). CRITICAL:
  the sweep can NOT convert - the Suite's only Role action is Convert to Client, so
  Lead→Prospect stays a human click; an unattended 'conversion template' would fire
  Portal-invite/Circle actions at a still-Lead Target - the exact gate violation
  this chain exists to avoid. All three options converge on the same
  staff-performed conversion set.
- **Open/close pairs across the ladder:** Add to Circle(s) "Qualified Prospects" ↔
  Remove at Client conversion; Add to Schedule (proof nurture) ↔ Remove from
  Schedule on Proposal Approved (the close cancels the nurture); Apply Follow-Up
  Generator(s) ↔ Cancel Remaining Follow-Ups on engagement; Audience add ↔ Audience
  swap at Client conversion.
- **Drip timing vocabulary:** the Drip Sequence's intervals are Relative Dates
  swiveling off the signup Based-On Date - the same Based-On/Relative architecture
  as Schedules and Task Templates. One vocabulary covers the whole chain's timing.
- **Salvage is a branch, not an exit.** Proposal Rejected routes back into nurture
  (Schedule + Nurture Stage) - the ladder is climbable twice; a rejected prospective
  client keeps every rung they'd already earned.

## Template Library shortcuts

- Pull a **nurture Drip Sequence Template** (teach-prove-CTA arc) and load it into
  the Marketing List rather than writing drips one by one.
- Pull the **Follow-Up Generator blueprint** (the standard touch cadence) for the
  Lead level.
- Pull the **case-study Portal Page set** and assign it to the "Active
  Opportunities" Circle - the sales-proof intranet is a reusable asset.
- Pull the **onboarding Circle transition pack** (Onboarding Dashboard + Pages) for
  the link-6 swap.

## Author hints (for cross-account sharing)

A recipient account needs annotated: the **Marketing Audience(s)** and the **Drip
Sequence Template** (which List it loads into, the Relative-Date intervals); the
**bite form** (which Kickoff Form Variant, where it's published - Landing Page vs.
email link - and that its Known/Unknown faces both lead to Lead); the **Follow-Up
Generator** cadence; the **qualification mechanism chosen** (staff judgment /
per-answer branching / Trigger Logic condition - and if Trigger Logic: which Custom
Field, which threshold, which conversion Auto-Template); the **Circles** ("Active
Opportunities", "Onboarding - Clients") with their Dashboard/Portal Page
assignments; the **Deal Pipeline Stages** if Deal machinery is used (and which
Stages carry move-in Automations); the **Dynamic Proposal Generator** blueprint and
any companion **Document Generator** contract; and the **Project Generator** +
Based-On Date source (generation date vs. Custom Field) that fires post-conversion.

## Next

- [Chain index](../index.md)
- [The CRM model](../../satellites/crm-model.md)
- [Entry Points](../../satellites/entry-points.md)
