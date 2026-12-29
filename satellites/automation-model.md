# The Automation Model: how SuiteDash workflows run

- Purpose: Explains the machinery that runs SuiteDash workflows: Automation Opportunities, the Target variable, timing with Based-On Dates, Auto-Templates, Schedules, and FLOWs.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: An Automation Opportunity is any event the platform can detect, and automations attached to it run when it happens. Everything is configured except who the Target is, so one setup runs for everyone. Timing hangs off a Based-On Date with Relative Dates before or after it. Auto-Templates package automations, Schedules time them, and FLOWs guide a person through steps.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's First Principles training transcript (Automation Concepts video - 
> the series finale), dumped 2026-08-13. This is the conceptual machinery that makes
> workflows run: Automation Opportunities, the Target variable, Generators, Based-On
> Dates & Relative Dates, Auto-Templates, Click-to-Trigger, the Dynamic Logic Engine,
> and Scheduled Automations.
>
> **Status:** Core captured. The trigger inventory is in [automation-triggers](automation-triggers.md), and the action inventory is in [automation-actions](automation-actions.md). This file is the conceptual layer those inventories plug into.

## Why automation is where the platform shines (Mike)

Because it's **all-in-one**: all the data, all the functionality, all the trigger
points, all interactions live in ONE platform. Actions taken in one toolkit - by a
Staff Member or a Target - trigger actions, reactions, or data changes in another
toolkit in the same platform. No integrations, no middleware. The infrastructure
"doesn't exist in other software - automations yes, but this machinery is unique."

Mission language (brand voice): the goal is **#sweetFreedom** - "do the work, get your
life back" - through systems, processes, and Automations.

## Automation Opportunities + the Target variable (THE core principle)

- An **Automation Opportunity** = **any event that can serve as a triggering
  mechanism - a deterministic trigger the platform can programmatically identify**
  (Mike's refined definition, 2026-08-13). Dozens exist (Invoice paid, Proposal
  approved, Document signed…; the full 72 in [automation-triggers](automation-triggers.md)). The Automation fires when the event is completed - by the Target, or marked
  complete by Staff.
- **The Target is the only variable.** Every Automation is fully configured - all
  data, all instructions - EXCEPT who the Target is. That's why one configuration runs
  hundreds of Targets through, executing identically but rendering uniquely per Target
  (their Dynamic Data fills in).
- **The road analogy (Mike, canonical):** the workflow is a road; map markers are
  Automation Opportunities; each car driving through is a Target. As each car passes a
  marker, the preconfigured Automations fire *with that car's data*. Target A's
  Proposal has Target A's name; Target B's has Target B's - same marker, same
  machinery, unique output.
- **This is the third expression of the pre-creation principle** (Circles = experiences,
  Content = pages, Automations = actions): configure everything except WHO; the
  platform supplies the WHO at runtime.

## Configured on the Generator, armed on the product (Mike, 2026-11-29)

- **Automations set on a Generator are configuration.** They wait. When the Generator is
  exercised for a Target and creates a product (an Invoice from an Invoice Generator, a
  Proposal from a Proposal Generator, a Project from a Project Generator, a Document from a
  Document Generator), **the product carries the Generator's Automations with it** and from
  then on they are armed on that product. Paying *that* Invoice fires them for *that*
  Invoice's Target. Example: a bookkeeping firm sets "Trigger Automations when this Invoice
  is Paid" on its Setup Fee Invoice Generator (add to the Onboarding Circle, start the
  welcome Schedule). Every setup invoice the Generator issues carries those steps; each
  client who pays theirs is moved into onboarding.
- **The carried copy is independent.** The product gets its own copy at the moment it is
  created (verified 2026-11-29). Editing the
  Generator afterwards changes only products created after the edit. Invoices, Proposals
  and Projects already issued keep the Automations they were born with.
  **Design habit: configure a Generator's Automations completely before the workflow
  issues its first product.** Changing them later means fixing each issued product by
  hand, or accepting that earlier Targets run the old steps.
- **Two exceptions to the copy:**
  1. **Saved Items, Add-ons and Packages are read live.** Their purchase Automations
     ("Package Purchased", "Add-on Purchased") are looked up when the Invoice is paid or
     the Proposal approved, so editing the Saved Package reaches every open Invoice and
     Proposal that contains it.
  2. **A Trigger Auto-Template step points at its Auto-Template.** The product copies the
     step, not the template's contents, so editing the Auto-Template reaches every
     existing product. **Design habit: put steps that may change into an Auto-Template
     and have the Generator trigger it.** That keeps the workflow changeable after
     products exist. (This is how the Build Engine's A01 pilot attaches its Automations.)
- **What is copied where:** Invoice Generator and Recurring Invoice Generator "when Paid"
  and "when Past Due" → each Invoice they generate. Recurring "when Invoice is Generated"
  stays on the Generator and fires on each cycle; it is not copied. Project Generator →
  each Project; Project Template task Automations → each generated Task. Proposal
  Generator → each Proposal it issues. Document Generator signer and completion sets →
  each Document. Bank Account Validated (account settings) → each saved bank account.
- **Names.** The team calls each slot an **Automation Opportunity**. The product screens
  label it "Trigger Automations when …" inside an Automations section, and the code
  stores it as an `entity_type` with `entity_action` rows. Same thing, three names
  (see the architect glossary).

## What a subscription ends by itself, and what needs an Automation (2026-12-25)

> **Source:** Mike's Architect interview, 2026-12-25. Checked against the production code the same day.

A Subscription Plan ends only a few things by itself. Everything else stays with the
person until an Automation takes it away.

**Ends by itself:**

| What | Canceled | Expired | Unpaid |
|---|---|---|---|
| Portal login, when the subscription was bought through a Kickoff Form with Paid Portal Access | Login closes; the client can resubscribe | Login closes | Stays |
| LMS Product bought through its own Landing Page checkout as a subscription | Removed before the Canceled Automations run, unless something else also gives it | **Stays** | Stays |
| Reseller child account | The main package closes the child account, its Power-Ups and its other subscriptions; a single Power-Up's subscription ends only that Power-Up | Stays | Stays |

**Needs an Automation, always:**

- **Any LMS Product given by the Grant LMS Product action.** It is not tied to the
  subscription, even when the Subscription Paid trigger granted it. Pair it with Remove
  LMS Product.
- **Communities and private spaces.** Add to Community / Space lets the person in, and only
  Remove from Community/Space, or a staff member, takes them out. Today no community
  access is held by a subscription, so a cancel does not suspend it.
- **Portal access that did not come from Paid Portal Access.** An ordinary subscription
  never closes the login.
- **Circles, WORLDs, permissions and files.** Circles are the usual lever: removing the
  Circle takes its Dashboard, pages, menus and shared folders with it.

**Unpaid can become Canceled.** A failed payment is retried on the account's retry
settings. When the retries run out, the subscription is canceled, and everything in the
Canceled column happens. A payment waiting for the client's bank verification is held as
Unpaid first.

**Design rule:** put the closing actions on **both** Subscription Canceled **and**
Subscription Expired. They are separate triggers, and a plan with a fixed number of cycles
ends as Expired. If another active plan gives the same access, decide whether the person
should keep it before removing it.

## Every Generator works the same way (Mike, 2026-12-08)

- **Workflows are built on Generators.** The workflows we build stand on Generators, and
  every Generator works the same way: it holds the configuration and metadata for a product
  to be generated from it.
- **A Generator can't work until it's given a Target.** The Generator combines that
  Target's information with its own configuration and metadata and produces a product that,
  in that moment, is exactly what it should be for that particular Target.
- **Two ways a Target reaches a Generator:**
  1. **By hand, from the Target's dashboard.** Any Generator can be triggered manually.
     Typically someone goes to a specific Target's record, their dashboard, and uses the
     controls there to trigger the Generator. Being on that dashboard tells it which Target
     is meant.
  2. **In an Automation.** The Automation knows the Target in that moment, because that's
     who it is working for.
- **Why this scales:** the same Generator, with no changes, works for the next Target, and
  the next, and the next. "That's the beauty of it." A plan configures the Generator once and
  lets each Target supply the rest.
- **Planning consequence, for every Generator, not only Documents:** what should happen when
  the product reaches its event (an Invoice paid, a Proposal approved, a Document signed, a
  Project's tasks complete) is configured on the Generator, so each product is born with it.
  The plan names the Generator as the piece, how the Target reaches it (an Automation step,
  or by hand from the Target's dashboard), and the Automations configured on the Generator. It never plans a separate
  Automation added to a product afterward.

## There are no document templates, only Document Generators (Mike, 2026-12-08)

- **A Document Generator is the only source of a Document.** It is a template of sorts, but it
  also holds a lot of other metadata and the Automation configuration. SuiteDash has no
  separate "document template" object, so the Architect never plans one, never names one in
  a needs list and never asks the owner for one.
- **The Document is the Generator's product.** When the Generator is triggered, it produces
  a Document, built dynamically from the Generator's options plus the Target's information.
- **The Document arrives already armed.** It is loaded with the Automations configured on
  the Generator. When that Document is signed, it fires those Automations. This is the
  "Configured on the Generator, armed on the product" rule above, applied to Documents.
- **Planning consequence:** anything that must happen when a client signs (convert them,
  move them to the next Circle, issue the invoice, start the project) is configured on the
  Document Generator. It's never a separate Automation attached to a Document afterward.
  The workflow piece is the Document Generator. Its configured signing Automations are part
  of that piece.
- **Names in code and tools.** The code calls the Document Generator `ContractsTemplates`
  and each Document a `Contracts` row, which keeps its Generator in `templateID`. Several
  Agent tools say "document template" (for example `read_document_template_fields` and
  `preview_document_template`). In every case they mean the Document Generator. In plans
  and in requests to Andrei's side, write **Document Generator**.

## Generators (the factories) - conceptual model

Full conceptual capture lives in [generators](generators.md). Core: a Generator is a **factory**,
not a product. Preconfigured to spec, it waits; when an Automation (or manual action)
combines it with a Target, the product is created in milliseconds, personalized by the
Target's data. Mentioned types in this video: **Event Generators**, Proposal, Project,
and Invoice Generators "of various types." Manual creation of products is always
possible - but Generators are the automation path.

- **Follow-up Generators = "Event Generators" - RESOLVED 2026-08-30 (help docs 91,
  538, 67):** the Event Generator named in the video IS the **Follow-up Generator** - 
  the asset was renamed (article 91 moved from `/91-events-event-generators` to
  `/91-follow-up-generators`; doc 538's UI subtitle still reads "This will apply an
  Event Generator to this Contact" while linking to the Follow-up Generator doc; doc
  67's text defines "An Event Generator is a pre-configured series (or sequence) of
  Follow-ups"). A Follow-up Generator is a pre-configured **sequence of Follow-ups**
  (calendar items - "email after 4 days, call after 10, email again after 15") fired
  via Automation to instantly stamp those Follow-ups onto the Calendar; canonical use
  = the sales-cycle chase. **Based-On Date options (4):** Generation Day / value of a
  Date Custom Field / Specific Date / **Dynamic Date** (e.g., the date an Appointment
  is booked - a second consumer of the platform-passed per-Target anchor alongside
  Dynamic Schedules). Each Follow-up inside is scheduled in days/weeks off the
  Based-On Date (Relative Dates), with a time-of-day that can use the **Target's Time
  Zone**, and carries its own completion Automations (→ trigger #41 Follow-Up Marked
  Complete). **Assign paths (91):** manual Contact creation (any Role), Kickoff Form
  (Prospect/Client role reveals the dropdown), Appointment Generator three-dot menu,
  and any Configure Automations / Auto-Template (the **Apply Follow-Up Generator(s)**
  action; **Cancel Remaining Follow-Ups** is the escape half - open/close pair).
- **Project Generator build mechanics** (derived KB summary
  a derived KB summary, Jan 2026 - secondary source, unverified against
  the UI): Automations on a Project Generator can only be configured AFTER the initial
  save; scheduled/recurring generation requires at least one Client or Circle assigned;
  auto-assignment toggles pull the Target's **Coordinator** and **Salesperson** from
  CRM fields (confirms Salesperson is a per-contact CRM field - feeds the
  [automation-actions](automation-actions.md) Set Salesperson question); Project Generators only apply to
  Clients (consistent with the no-Projects-for-Prospects gate).

## Based-On Date & Relative Dates (the time architecture)

> **THE CANONICAL MODEL (Mike, 2026-08-13):** **A Based-On Date is the anchor;
> Relative Dates swivel off the Based-On Date (positive or negative) to land on
> specific dates.** This ONE vocabulary covers every timing mechanism in the platform - 
> Schedules, Trigger Logic date conditions, Task Template due dates, Drip-style sends.
> Official terms: **Based-On Date** (hyphenated, capital O) and **Relative Date**.
> BANNED term: "Calculated Dates" (even where UI/help-doc strings use it).

- **Base case everyone knows:** a Drip Campaign - signup date = Based-On Date; sends at
  +7, +10, +14 days = Relative Dates.
- **The Based-On Date can move - even into the future.** And Relative Dates can be
  **negative** (before the date) as well as positive. Wedding example: wedding date
  (June 15) = Based-On Date; negative Relative Dates fire prep reminders/staff tasks
  BEFORE; positive fire follow-ups/review requests AFTER.
- **The structure is packaged and replicable:** the negative/positive Relative Date
  construction is built once and "set down on top of" any Based-On Date - it functions
  identically regardless of where the date sits.
- **Based-On Date sources (3):**
  1. **Date of generation** (the moment the Automation fires - negatives make no sense
     here, and you'd build accordingly)
  2. **The value of a Custom Field** - canonical pattern: a form early in the workflow
     asks "what's the wedding date?" → stored in a Custom Field → later a Project
     Generator uses it as the Based-On Date. Replicates infinitely: every new wedding
     party supplies their own date.
  3. **A date passed uniquely per Target by the platform** (see Scheduled Automations - 
     Appointments).
- **Task Template example (Mike):** a Task Template predefines Tasks with due dates as
  Relative numbers; a Project Generator applies them to the Based-On Date → a complete
  Project materializes with pre-event and post-event Tasks correctly dated, instantly.

## Auto-Templates (the packages)

- An **Auto-Template** = a series of Automations **grouped into a single package**,
  fired all at once (milliseconds) when triggered - vs. 20-40 minutes of manual work.
  Official (help doc 437): "a pre-configured set of Automations you can build and save
  for use with CRM Targets or Staff members."
- **Target type is chosen at creation** (CRM Target or Staff Target) and determines
  which Automations are available inside (help doc 437).
- Has a **reference name**; contains unlimited Automations (Email to Staff, Email to
  Target, remove from Circle A + add to Circle B - changing the Target's entire
  experience incl. Menus/access - fire a Project Generator, anything).
- Same Target-variable principle: everything defined except the Target, so the trigger
  mechanism always supplies a Target.
- **THE AUTO-TEMPLATE BEST PRACTICE (Mike, 2026-08-13) - the central-edit doctrine:**
  **build every automation set as an Auto-Template FIRST, then call it by name from
  each local Automation Opportunity.** Every Automation Opportunity can call an
  Auto-Template into action - so ONE template can serve 16 different Opportunities.
  Payoffs: (a) **central point of editing** - edit the template once, all 16 callers
  get the update, instead of maintaining the set in 16 places; (b) **the full
  automation estate in one place** - the Auto-Template list shows every packaged
  automation you have; local configurations are just connections. **Trigger Logic is
  an OPTION, never required** - and it can be used in concert with every other
  firing method (manual, click, nested, conditional).
- **Build mechanics (help doc 437):** Automations → Auto-Templates → + Add Auto-Template;
  **exiting without Save = start over**; Duplicate/Delete from the three-dot menu.
- **Applying is additive + degrades gracefully (help doc 437):** selecting an
  Auto-Template inside any Configure Automations modal does NOT overwrite Automations
  already there - and if the template contains an Automation **unavailable in that part
  of the platform, only the available ones load**. (Design implication: templates can be
  reused across trigger contexts without fear.)
- **Trigger path 1 - Manual (3-click):** from a CRM Contact's/Company's Dashboard
  ("Trigger Automations Template" in Options or the + icon); Staff via Flyout → Manage
  Staff three-dot menu; **bulk** via Contacts/Companies grid → "Make a selection" →
  Auto-Templates; **whole Circles** via CRM → Circles three-dot menu. Canonical use
  case: client chooses a service package by phone; hang up; three clicks; the whole
  onboarding machine runs. **"When human decision points lead to action."**
- **Trigger path 2 - Click-to-Trigger:** Menu Items, **Button Blocks** in the Content
  Block Editor, and **any link action** can fire an Auto-Template. Canonical pattern:
  present options A/B/C on a Portal Page or Dashboard as three buttons, each wired to
  its own Auto-Template - **the Target self-selects their path with one click**, firing
  the entire Automation set for that choice. **This is the real mechanism behind the
  OUTPUT FORMAT's "decision" node type.**
- **Trigger path 3 - Trigger Logic (the Dynamic Logic Engine):** IF/THEN statements
  attached to the Auto-Template (help doc 437, canonical detail):
  - **Scope:** all users by default; limit by **Circles** and/or **individual
    Clients/Prospects** (multi-select).
  - **IF on Custom Field Value:** Company Private, Company Public, Contact, or Target
    Custom Fields; operators adapt to field type (e.g., Number → "Greater or Equal 4").
    Example: *IF a Target in Circle "Onboarding: Movie Consulting" has 4+ accounts →
    fire.*
  - **IF on Today's Date EQUALS:** date sources = **Specific Date, Specific Date Each
    Year, Custom Field Date, Custom Field Date Each Year, or a Custom Field date
    plus/minus an offset** (e.g., "date field + 3").
    **TERMINOLOGY RULING (Mike, 2026-08-13):** the official vocabulary is
    **Based-On Dates** (Mike's capitalization - hyphenated, capital O) and
    **Relative Dates**. We do NOT use the term "Calculated Dates" - even where the
    UI/help docs use that string. The complete time model is one sentence:
    **a Based-On Date is the anchor; Relative Dates swivel off the Based-On Date
    (positive or negative) to land on specific dates.** A Custom Field date + 3 is
    simply a Relative Date swiveling +3 off its Based-On Date. This unifies Schedules,
    Trigger Logic, Task Templates, and Drip-style timing under ONE vocabulary.
  - **EVERY cadence:** Day/Week/Month/Year, with start date and optional expiry
    (e.g., EVERY Day, Nov 4 → Dec 4, for all Clients/Prospects).
  - **Multiple IF statements** per template (+ Add New IF).
  - The engine **scans Targets continuously** (per the 72-trigger list: **scheduled
    daily sweeps** evaluate the conditions), firing the Auto-Template for every Target
    returning true - automatic, behind the scenes, no input. **24/7 monitoring of your
    Targets for conditions you define.** (Video said 24/7; list says daily sweeps - 
    the daily sweep IS the concrete cadence. resolved.)
  - The "Conditional Logic" doc linked from 437 is **help doc 511** - pulled
    2026-08-30. It is **form-field display logic**, a different layer entirely (see
    the three-layer map below); it does NOT extend the Trigger Logic inventory. The
    Trigger Logic condition set therefore stands exactly as 437 documents: IF Custom
    Field value, IF Today's Date EQUALS (5 date sources), EVERY cadence. No
    Tag/Circle-membership/invoice-status IF conditions are documented (Circle and
    individual-client selection is a *targeting scope*, not a condition).
- **The platform has THREE distinct "logic" layers - do not conflate (437 + 511 +
  trigger #53, mapped 2026-08-30):**
  1. **Trigger Logic** (Auto-Templates, doc 437) - IF/EVERY conditions evaluated by
     **daily sweeps**; fires machine Automations on every matching Target. This is the
     Dynamic Logic Engine from the video (same thing, resolved).
  2. **Form Conditional Logic** (doc 511) - **Show/Hide of form fields** based on the
     same form's live answers; pure display logic inside one form session; fires NO
     Automations. Available on all Form Types; IF operators are field-type-aware - 
     Text/Email/URL: Equals / Not Equals / Is Like / Not Like (case-insensitive);
     Dropdown/Multiple Choice: Has Selected / Has Not Selected; Number/Date: Equals /
     Not Equals / Greater Than / Greater or Equal / Less Than / Less or Equal;
     Checkbox: Checked / Not Checked. Multiple statements per Condition combine
     **ANY/ALL**; THEN = Show Field or Hide Field (multiple fields per Condition;
     works on Appointment Blocks too - e.g., agree-to-terms checkbox reveals the
     booking block). Not available for the File Upload field type; the "Company
     Name" User Field only appears if "Allow open-ended input of Company Name" is on.
  3. **Per-answer-choice Form Automations** (trigger #53) - the form SUBMISSION fires
     different Automations per answer choice. THIS is the automation-branching
     mechanism.
  **Design rule of thumb:** 511 shapes what the Target SEES while filling the form;
  #53 decides what FIRES after they submit; 437 decides what fires with no form at
  all.
- **Additional Click-to-Trigger surfaces (from the 72-trigger list):** Images & Icons
  in the Content Block Editor, Checklist Item links (fires on the assignee), and
  **personalized links in emails** - each recipient's link fires the Auto-Template on
  *them*. Email CTAs can therefore carry workflow transitions, not just content.
- **Sources:** First Principles Automation Concepts video + help.suitedash.com/article/437-automations-auto-templates
  (last updated 2025-10-05).

## Scheduled Automations (Schedules - the self-managing sequences)

- A **Schedule** = prepackaged sets of Automations, each set with its own **Relative
  Date**, all hung on a **Based-On Date** (BoD). Official definition (help doc 568):
  *"Automation sets which are scheduled around a Based-On Date, allowing you to
  precisely time and sequence your Automation actions."*
- **Two Schedule types (help doc 568, 2026-08-13 enrichment):**
  1. **Direct Schedule** - BoD = a **Specific Date** or a **Custom Field (date type)**
     value. You pick the BoD type at creation, per Target type (CRM Targets or Staff
     Targets).
  2. **Dynamic Schedule** - BoD is **assigned from a scheduled item, e.g., an
     appointment booking** - the platform passes the item's date/time per Target.
     **BoD and Time Zone are dynamically applied and NOT editable.** (This is the
     official name for the "date passed uniquely per Target" mechanism from the video.)
- **Based-On Date sources (complete):** date the Target is added to the Schedule
  (drip-style); a specific date; a Custom Field value (Direct); a platform-passed
  date from a scheduled item (Dynamic - Appointments is the canonical example:
  -14d/-10d/-7d prep, +after follow-ups, unique per booking).
- **Shape the time around an appointment (Mike, 2026-12-26).** Mike singled out the Dynamic
  Schedule as something the Architect must understand. During a sales process or onboarding,
  the booked appointment is the anchor, so the design can shape what the prospective client
  experiences before the appointment and after it. "That's interesting and powerful as well."
- **The movable date (Mike, 2026-12-26, call summary).** A wedding venue asks for the wedding
  date early and stores it in a Custom Field. The planner's automations at 90, 30 and 7 days
  before, and the follow-ups after, are built once, and each couple's own date places them.
  The Custom Field must be filled **earlier** in the workflow than the step that adds the
  person to the Schedule.
- **Targeting rules (help doc 568):** CRM-Target Schedules list only Contacts/Companies
  with **Prospect and Client Roles** (consistent with the Circles gating - Leads are
  outside the experience machinery). Staff-Target Schedules exist in parallel. Targets
  are added by **manual import** (tick boxes / Import Selected / Import All) **or via
  Automations** (Add to Schedule action). Export of Schedule targets available.
- **Operational rule (help doc 568, IMPORTANT):** to apply a Schedule to a Target
  MORE THAN ONCE, you must **remove and re-add** the Target for each new instance - 
  scheduled emails are flagged once sent and **will not send again unless reset**.
  (Configuration-note gold: re-enrollment requires the remove/re-add pair - the
  open/close action pairs strike again.)
- Not just emails/SMS: a Schedule step can fire Documents for signing, Proposals,
  Projects - **the entire Automation Suite is available at every step**.
- **The self-managing reminder pattern (Mike, canonical):** the most common
  Schedule use case is **custom-built reminder sequences, activatable almost
  anywhere** (Mike, 2026-08-13) - an Invoice created, a Project created, any
  Automation Opportunity can instantly add the Target and the Schedule takes over
  immediately. They can be as simple as three low-intensity email follow-ups. The
  full architecture for "get them to complete an action": (1) the completion
  trigger (Invoice Paid, Document Fully Signed…) **removes them from the Schedule**
 - follow-ups stop the moment they act; (2) if they reach the last follow-up
  without acting, a final step **removes them and adds them to a higher-intensity
  Schedule** (tighter cadence, pushier copy); (3) the last step of THAT sequence
  **hands off to a human** - Email Internal(s) or a Task telling a Staff Member to
  pick up the phone. Gentle nudges → firmer pressure → human closer, all automatic.
  Escalation if they don't act; silence if they do.
- **When to build reminders (Mike, 2026-12-26).** Some reminders are built in, such as those
  for invoices, for businesses that do not want to set anything up. For a custom step in a
  workflow, use a **Schedule** (a drip also works). A Schedule can end in another action,
  such as changing the person's Circle to "Slow Response".
- **Check that the finish line is a trigger.** The pattern stops by itself only when
  completing the action is an Automation Opportunity. Invoice Paid, Document Fully Signed,
  Form Submitted and Card on File Added are. **A completed File Request is not** (checked in
  the code 2026-12-26), so a person must take the client off that Schedule
  ([calendar-files-and-forms-tools](calendar-files-and-forms-tools.md)).
- **Schedule-swapping** (move Targets between Schedules via Automation) is the time-
  domain twin of Circle-swapping ([circles](circles.md), [portal-content](portal-content.md)).
- **Source:** help.suitedash.com/article/568-automations-schedules (last updated
  2025-05-18).

### The three time-based machines - boundary RESOLVED 2026-08-30 (568 + 347 + 91)

Three different mechanisms, all built on Based-On/Relative Dates - do not conflate:

| Machine | What it stamps | Acts on | Based-On Date sources | Doc |
|---|---|---|---|---|
| **Schedule** (Scheduled Automations) | Timed Automation-Suite steps - emails, SMS, Generators, Documents, anything | CRM or Staff Targets, added manually or by Automation | Date added to Schedule (drip-style), Specific Date, Custom Field (Direct); platform-passed from a scheduled item (Dynamic) | 568 |
| **Drip Sequence** (Email Marketing) | Timed EMAILS to an Audience - or, via the **Automation Drip** variant (Pinnacle-only), timed Automations | Audience subscribers; Automation Drips fire only for KNOWN Prospects/Clients, not email-only subscribers | Day added to Audience (forward "Send After" only), Specific Date, Date Custom Field - the latter two enable **Reverse Drips** ("Send Before") | 347 |
| **Follow-up Generator** | Calendar FOLLOW-UPS - staff-side to-do reminders (email them, call them) | CRM Targets (any Role at manual creation; Prospect/Client via Kickoff Form) | Generation Day, Specific Date, Date Custom Field, **Dynamic Date** (appointment booking) | 91 |

Same time architecture, three payloads: platform actions / marketing emails / human
calendar reminders.

## FLOWs (guided data-collection sequences) - RESOLVED 2026-08-13, help doc 384

- **A FLOW = an automated data-collection sequence**: a series of Steps a Contact or
  Staff member completes - forms, file uploads/downloads, Appointments, eSignatures.
  The HUMAN does the steps; the platform sequences and gates them. (Contrast:
  Auto-Templates = machine action-bursts; Schedules = timed machine actions; FLOWs =
  guided human completion. Complementary machinery, and they compose: Step/FLOW
  completion triggers fire Automations - triggers #55-56.)
- **Two types** (chosen at creation, CANNOT be changed later):
  1. **On-Boarding FLOW** - steps a NEW Prospect/Client (or Staff Member) MUST
     complete before they can continue in the platform. Assigned at manual Contact
     creation, in a Kickoff Form's Assignments, or via CSV import (Prospects/Clients
     only). Appears automatically at first login - a gated front door.
  2. **On-Demand FLOW** - assigned case-by-case at any time after the Contact exists
     (Contact/Staff record, Manage Assignments, bulk via the Contacts grid, or the
     "Manage On-Demand FLOWs" / "Fire FLOW Cannon(s)" Automation actions). The Target
     gets a Notification; clicking it launches the FLOW.
- **PLAN GATE: FLOWs are PINNACLE-PLAN ONLY.** (Second plan-gating fact after
  Custom Menu creation = Thrive/Pinnacle - [custom-menus](custom-menus.md).)
- **Step mechanics:** Step Label (internal) vs. Step Title (user-visible); Steps are
  compulsory by default - "allow skip" toggle (a skipped Step counts as COMPLETE
  and FIRES its Automations); optional "Help, I'm stuck" button per Step messages
  chosen Staff (uses DDPs); header/footer HTML per Step.
- **Final-Step gotcha:** Automations set on the FINAL Step will NOT execute - the
  platform warns at build time. Put completion Automations on FLOW Completed instead.
- **Completion redirect:** Dashboard by default; custom link or Dynamic Placeholder
  Link. Duplicating a FLOW does NOT copy its Automations.
- **Target experience:** Steps listed in a left pane; redo a Step by clicking it;
  confirm & close at the end; help messages logged.

### FLOW Step types - the complete inventory (help doc 441, enriched 2026-08-30)

Seven Step types, freely combinable. EVERY Step supports custom content (WYSIWYG +
{x} Dynamic Data Placeholders), is compulsory by default, and honors the "Allow this
Step to be skipped" toggle (skipped = counts COMPLETE = fires its Automations - 
441 confirms the 384 rule):

| Step type | One-liner (help doc 441) |
|---|---|
| **Read & eSign** | Page with an eSign Signature Pad; the Contact types their name (the `{{ signatureText }}` Placeholder auto-fills it into the confirmation message - omit it and the name won't render) or draws a signature. On completion, a copy of the Read & Sign Document + Audit Trail lands in Office > Documents. |
| **Content / Embed** | Custom-content page, NO input required - display info, embed videos. Pure presentation Step. |
| **File Upload** | Requires ≥1 file upload to continue; defaults to the Contact's **Submitted by Client** folder or a chosen folder; no file-count limit. Uploads also surface at Files > Client Files > [Client] > Submitted by Client > FLOWs and in the FLOW's Submissions (doc 422). |
| **File Download** | Requires the Contact to download specified File(s)/Folders (File Explorer picker, multiples allowed) before continuing. |
| **Appointment Block** | In-FLOW appointment booking against one or multiple **Appointment Generators** (must exist and be Active; 441 notes the former name "Appointment Type"). |
| **Form Step** | Embeds a Kickoff, Checkout, Update, Support, General, Subscriber, or Booking Form - completed without leaving the FLOW. |
| **Checklist** | Embeds a pre-created Checklist - completed without leaving the FLOW. |

Source: help.suitedash.com/article/441-flow-steps-breakdown (the source carries no
last-updated stamp).

### FLOW Cannons (help doc 632, enriched 2026-08-30) - no-login FLOW delivery

- **A FLOW Cannon = an email carrying a secure link to a PUBLISHED FLOW** - the
  recipient completes the full multi-step FLOW **without logging in**. Pre-configured
  (FLOW + security + email body), then fired on demand or by Automation.
- **PLAN GATE: FLOW Cannons require the PLUS Bundle Power-Up** (632) - stacked on
  FLOWs themselves being Pinnacle-only (384). May require manually enabling the
  Automations menu items in Custom Menus.
- **Two send modes, chosen at creation:** (1) **Immediate One-Time Send** - fires on
  Activate to the chosen recipients; (2) **For use in Automations** - armed for
  later; only these appear in manual "Fire FLOW Cannon(s)" menus and Automation
  dropdowns.
- **"Magic Login Secure" links:** each recipient gets a uniquely coded link that
  identifies them - submitted data auto-associates with their profile (multiple FLOWs
  in one Cannon → one unique link per FLOW). Anyone holding the link can run the FLOW
  until expiry - for privacy-sensitive FLOWs, directly assign the FLOW instead
  (Manage On-Demand FLOWs) and force login.
- **Security settings:** Expire After N days (off = link lives indefinitely);
  optional password (NOT included in the email - share separately); completion
  Notifications to chosen Staff/Teams (unchecked = NO notifications sent).
- **Email step:** subject + WYSIWYG body; do not remove the system link
  placeholder.
- **Every firing is recorded three ways:** Live Stream activity entry + in-platform
  notification + timestamped audit trail.
- **Fire surfaces (632):** CRM Contacts/Companies three-dot → Fire FLOW Cannon(s);
  Kickoff/Checkout/Update/Booking Form configs (dropdown); the **Fire FLOW
  Cannon(s)** Automation action (multiple selectable); Contact/Company records;
  **CRM Import** (select Cannon(s) during import - the Import entry point gains a
  FLOW path alongside its Auto-Template path, trigger #66).
- Manage at Automations → FLOW Cannons: Edit / Duplicate / Delete (delete is
  irreversible).
- Sibling machinery: **Form Cannons** work identically for forms (email + secure
  no-login link; PLUS Bundle; same send modes/security; Resend Email on One-Time
  Sends only; a deleted Cannon will NOT send even if already wired into
  automations). Source: a derived KB summary
  (Jan 2026 - secondary, not an official article).
- Source: help.suitedash.com/article/632-flow-cannons (the source carries no
  last-updated stamp).

## The concept map (how the pieces compose)

```
ENTRY POINT (a Target enters the CRM - entry-points.md)
      │
      ▼
AUTOMATION OPPORTUNITY fires (event completed)
      │  everything predefined except the Target
      ▼
AUTOMATION SUITE actions execute:
      ├─ GENERATORS spin up factories → Proposals, Projects, Invoices, Documents…
      ├─ CIRCLE add/remove → experience reconfigures (circles.md, portal-content.md)
      ├─ SCHEDULE add/remove → time-based sequences with Based-On + Relative Dates
      ├─ AUTO-TEMPLATE fire → packaged multi-Automation bursts
      │     (triggered manually, by Click-to-Trigger buttons, or by
      │      the Dynamic Logic Engine's 24/7 condition scanning)
      └─ COORDINATOR / Custom Field / Tag / convert Role… (crm-model.md)
```

## Not yet confirmed

- Whether removing and re-adding a Target to a Dynamic Schedule after a rescheduled appointment picks up the new date.
- Which scheduled items besides appointments pass a per-Target Based-On Date.

## Next

- [Satellite index](index.md)
- [Automation Triggers](automation-triggers.md)
- [Automation Actions](automation-actions.md)
- [Generators](generators.md)
