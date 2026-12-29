# Generic chain 09: Staff-Mediated Intake

- Purpose: A worked example of prospective clients who arrive by phone, walk-in, or referral, and join the same funnel as self-serve entries.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins.

Not every prospective client arrives through a link. They call, they walk in, a
partner refers them, someone met them at a conference - and a human on your team is
holding the pen. This chain covers the staff-mediated doors into the CRM and proves
the **synonymy principle**: *"Everything stays synonymous as far as workflows, no
matter how they came through or entered, no matter their entry point."* The workflow
downstream of the door is designed once; a staff-mediated entry is just a different
way into the same funnel.

## The daisy chain

1. **ENTRY - Door A: Staff Submit (built-in machinery).** A logged-in Team Member - 
   receptionist, phone worker, whoever took the call - opens the same Kickoff Form
   (or whichever Kickoff Form Variant fits: Booking Form if the call is to schedule,
   Checkout Form if they're paying on the call) and submits it **on the prospective
   client's behalf**: name + email + the form's questions, asked live during the
   conversation. Staff Submit is not a separate form type - it is built-in machinery,
   and it triggers the **exact same Automations and workflows as if the customer had
   submitted the form themselves**. From the workflow's perspective, nothing is
   different. → Go to link 3.
2. **ENTRY - Door B: Manual Target Creation + the 3-click Auto-Template.** For
   high-touch or complex situations, the Team Member creates the Contact by hand
   (full control - set the Role, the Coordinator, Custom Fields). Manual Creation
   carries no built-in Kickoff machinery, so the substitute-trigger path fires it:
   from the new Contact's Dashboard, **"Trigger Automations Template"** (Options menu
   or the + icon) → pick the intake Auto-Template → done. Three clicks, and the whole
   packaged Automation set fires in milliseconds - welcome email, Coordinator
   assignment, Follow-Up Generator, whatever the standard intake contains. *Bulk
   siblings of the same door:* select rows in the Contacts grid → "Make a selection"
   → Auto-Templates (batch intakes after an event); the **Import** wizard applies an
   Auto-Template inline so Automations fire on every newly imported Contact
   (the Import door's official automation path); API/Zapier-created Contacts are EXPECTED to be
   caught by the same staff-applied or conditional-sweep Auto-Template path - 
   not yet confirmed ([entry-points](../../satellites/entry-points.md) Family C).
   → Go to link 3.
3. **CONVERGENCE POINT.** Whichever door was used, the Target is now in the CRM
   with the identical Automation set executed or executing: the same welcome email,
   the same Coordinator set (Set Coordinator), the same Tags, the same Follow-Up
   Generator touch sequence, the same next-step Generators. **The funnel from here is
   the standard service funnel, unchanged** - see [service-funnel](generic-01-service-funnel.md):
   Kickoff → Dynamic Proposal Generator → Document Generator (contract) → Invoice →
   convert to the Client Role → Apply Project Generator → Follow-up. No node in that
   funnel asks which door the Target used; every Automation is fully configured except
   the Target variable, and both doors supply a Target.
4. **TRIGGER: Form Submitted (Door A) or the Auto-Template itself (Door B)** → the
   standard intake set:
   - **Send Email to Target** - welcome/confirmation, referencing what was discussed.
   - **Set Coordinator** - the staff member who took the call (or the assigned
     specialist; the required point-of-contact field).
   - **Apply Follow-Up Generator(s)** - the touch sequence materializes on the
     calendar: call in 2 days, check-in in a week. **TRIGGER: Follow-Up Marked
     Complete** advances the relationship or fires **Cancel Remaining Follow-Ups**
     when the prospective client engages (the completion-cancels half of the
     self-managing pattern).
   - **Email Internal(s)** - notify the owner/salesperson a mediated intake happened.
   - Resulting assets: welcome email sent, Coordinator assigned, Follow-Up series on
     the calendar, internal notification.
5. **Qualification decision (human, by design).** Staff-mediated intakes are usually
   *warmer* than self-serve - a human already talked to them. The staff member
   exercises judgment at intake:
   - If sales-ready: create them at (or convert to) the **Prospect Role** on the spot,
     and the Auto-Template can include **Send Portal Access Invitation Email** and
     **Add to Circle(s)** (e.g., "Qualified Prospects" with its case-study Portal
     Pages) - Circles are legal at Prospect.
   - If early-stage: leave them at the **Lead Role** - Follow-Ups and Notes only.
     **No Portal invitation, no Circle assignments** in the template for this branch;
     the platform forbids both for Leads.
   This is the same Role gate the self-serve funnel enforces - the only difference is
   a human makes the call at the door instead of a Quiz Form or per-answer-choice
   branching.
6. **The funnel continues identically.** Dynamic Proposal Generator when they're
   ready (**TRIGGER: Proposal Approved**), Generate Document for the agreement
   (**TRIGGER: Document Fully Signed (Contact)**), **Convert to Client**,
   Apply Project Generator, onboarding Circle transitions - every subsequent link is
   shared with the self-serve chain. The only artifact unique to this chain is the
   entry itself: a Note or Tag ("intake: phone", "intake: referral - <partner>")
   recording the door, for reporting. **Email External(s)** can thank a referral
   partner automatically - they're outside the platform, and the action reaches them.

## Gates & constraints checklist

- **Projects only for the Client Role - respected.** No Project Generator fires at
  intake on either door; projects wait for the **Convert to Client** action in the
  converged funnel, exactly as in the self-serve chain.
- **Circles only for Prospects/Clients - respected.** The link-5 branch is
  explicit: the Auto-Template's Add to Circle(s) steps apply only when the Target
  enters at (or is converted to) Prospect/Client. For a Lead-Role intake, the
  template must contain no Circle steps - Leads cannot be Circle members.
- **No Portal access for Leads - respected.** Send Portal Access Invitation Email
  is gated to the Prospect-branch of link 5. Lead-branch templates omit it.
- **Schedules target Prospect/Client Roles only - respected.** Any intake Schedule
  (e.g., a nurture Schedule) is applied only after the Role branch, never at Lead.
- **No Subscriber Form / General Form as the door - respected.** Doors are Staff
  Submit (Kickoff Form Variant machinery) and Manual Target Creation - both
  legitimate Entry Points per the DEFINITION (a CRM Target enters the CRM through
  each). Update Forms, if used later for data collection, are mid-workflow steps for
  the now-Known Target - not entry points.
- **Synonymy preserved - verified.** Every downstream Automation is door-agnostic;
  nothing in links 4-6 branches on entry source except the optional reporting Tag.

## Configuration notes

- **Equip the desk with the right Variant.** The canonical setup: a Staff Submit
  form (or short set - one per common call type) bookmarked at the reception/phone
  workstation. Staff ask the form's questions while interviewing the caller and
  submit - the form doubles as the call script.
- **Auto-Template target type matters.** Intake Auto-Templates must be created as
  **CRM Target** templates (not Staff Target) - the target type chosen at creation
  determines which Automations are available inside.
- **Applying an Auto-Template is additive and degrades gracefully.** Pulling a
  template into an already-configured trigger does not overwrite what's there, and
  Automations unavailable in that part of the platform are simply skipped - so one
  intake template can be safely reused across the contact sidebar, bulk grid, and
  import wizard.
- **Both doors can coexist deliberately.** Use Staff Submit for speed (the form does
  the data shaping); use Manual Creation + 3-click when the situation needs human
  setup first (company structure, custom pricing, a Primary Contact to configure).
  The synonymy principle guarantees the choice is operational, not architectural.
- **Open/close pairs still apply downstream:** the Follow-Up Generator applied at
  link 4 has its Cancel Remaining Follow-Ups wired to engagement triggers - mediated
  entry doesn't exempt the funnel from the pairing habit.
- **Re-running intake** (a returning former client) via Auto-Template on an existing
  Contact is fine - the same 3-click path fires the set again; any Schedule inside
  still follows the remove/re-add re-enrollment rule.

## Template Library shortcuts

- Pull the **phone-intake Kickoff Form** (script-question ordering, minimal fields:
  name, email, need, timeline) rather than designing from zero.
- Pull the **standard intake Auto-Template** - welcome email, Set Coordinator,
  Follow-Up Generator, internal notification - and clone per intake branch
  (Prospect-track vs. Lead-track, per the link-5 gate).
- Pull the **referral-thank-you email** as the Email External(s) asset.

## Author hints (for cross-account sharing)

A recipient account needs annotated: the **Staff Submit form(s)** (which Variant,
which questions, and that staff use it as the call script); the **intake
Auto-Template(s)** - including the target type (CRM Target) and the explicit
Prospect-branch vs. Lead-branch split (which steps exist in which, and *why*: the
Circle/Portal gates); the **Follow-Up Generator** blueprint (touch cadence); the
**Circles** any Prospect-branch template adds to ("Qualified Prospects" etc.) with
their Portal Page assignments; the **converged funnel reference** (which chain the
intake feeds - normally [service-funnel](generic-01-service-funnel.md)); and the **reporting Tags** for entry
source.

## Next

- [Chain index](../index.md)
- [Entry Points](../../satellites/entry-points.md)
- [Generic chain 01, Service Funnel](generic-01-service-funnel.md)
