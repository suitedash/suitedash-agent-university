# Entry Points: every way a Target enters the CRM

- Purpose: Lists every door into the SuiteDash CRM, which forms are not doors, and the rule that the workflow after the door is designed once.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: An Entry Point is any way a CRM Target, a Company or an individual, enters the CRM. Six Kickoff Form Variants, Staff Submit, manual creation, Import, the API, and Zapier are all Entry Points. Design the workflow after the door once, so it runs the same whichever door was used.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Status:** Captured from Mike 2026-08-13 (Playbook opening-move UI, the
> full "Choose the Type of Form" list, the canonical Variant model, the CRM definition).
>
> **Do not assume the Kickoff Form variants are the only doors.** The Kickoff Form Variant family is bigger than older lists show, AND
> there are non-form entry points (Staff-driven, manual, import, API, Zapier).

## THE DEFINITION (Mike, 2026-08-13) - this governs everything below

**An Entry Point is a way into the CRM. That's it.** A Target enters the CRM **as a CRM
Target** through an Entry Point. The Target can be a **Company** or an **individual
person**. Every workflow in the Workflow Designer begins with a CRM Target arriving
through one of these doors - the Entry Point concept is about CRM entry, not about
forms per se. (Forms are simply the most common doors.)

**Test for whether something is an Entry Point:** does a CRM Target enter the CRM through
it? Yes → Entry Point. No (data collection from people already inside, audience
subscription, mid-stream updates) → not an Entry Point.

## The form-type taxonomy (from "Choose the Type of Form" - complete list of 9)

Every form type in SuiteDash, with the platform's own subtitle:

| Form Type | Platform subtitle | Entry Point? |
|---|---|---|
| **Kickoff Form** | Onboarding + Assignments + Automations for Known & Unknown Targets | YES |
| **Booking Form** | Book Appointments + Kickoff for Known & Unknown Targets | YES |
| **Work Request Form** | Submit Work Requests + Kickoff for Known & Unknown Targets | YES |
| **Checkout Form** | Offer Items for Purchase + Kickoff for Known & Unknown Targets | YES |
| **Support Form** | New Support Ticket + Kickoff for Known & Unknown Targets | YES |
| **Quiz Form** | Qualify with a Quiz + Kickoff for Known & Unknown Targets | YES |
| **Update Form** | Add/Update Data & Continue Automations for Known Targets | NO - mid-workflow mechanism for Known Targets (see rules) |
| **General Form** | Simple Data Collection from Known & Unknown Targets | NO - data collection only (Mike, explicit) |
| **Subscriber Form** | Add Targets to Marketing Audiences | NO - a **"Pre-Entry Point"** (Mike, explicit). Must NOT be discussed in the Workflow Designer |

## The Entry Point inventory (what the Workflow Designer may propose)

### Family A - Kickoff Form Variants (6)

**Canonical model (Mike, 2026-08-13):** Each of the six IS a **Kickoff Form Variant** - 
it is a Kickoff Form. The core foundation is shared across all variants; each one is
modified slightly **at the head and at the functionality front** to fit the use case where
it's applied - custom-designed to work where it needs to work. The **plumbing for how
Unknown and Known Targets enter is nearly identical across all variants.**

**Why Variants are powerful (Mike):** they can bring in people who are **Unknown** - 
never seen before - and if the Target is **Known**, the form can be **separately
configured** for that case. Every Variant therefore has two configuration faces: the
unknown-Target experience and the known-Target experience.

**The "+ Kickoff" pattern:** every Variant's subtitle reads "*[specialized action] +
Kickoff for Known & Unknown Targets*" - the specialized action (booking, purchase,
ticket, quiz, work request) happens AND the shared Kickoff machinery (Onboarding +
Assignments + Automations) fires alongside it. This is why all six inherit the same
automation behavior.

| Variant | The specialized payload | Business meaning |
|---|---|---|
| **Kickoff Form** | (pure) Onboarding + Assignments + Automations | The most flexible entry point - works on your website, in an email, or inside your Portal |
| **Booking Form** | + Appointment booking | Let people schedule themselves - your Calendar handles the rest |
| **Work Request Form** | + Work Request submission | Existing or new Targets submit structured requests for work |
| **Checkout Form** | + Payment / purchase | Payment first, everything else follows automatically |
| **Support Form** | + New Support Ticket | Structured help requests - for people already in your system |
| **Quiz Form** | + Qualification Quiz | Qualify the Target with a Quiz at the door |

### Family B - Staff-initiated (1)

| Entry Point | Mechanism | Notes |
|---|---|---|
| **Staff Submit** ("Added by a Team Member") | A logged-in Staff Member submits a Kickoff Form on the Target's behalf - enters the customer's name + email, submits, done | For phone calls, walk-ins, and referrals - your team enters them directly |

**Staff Submit - confirmed model (Mike, 2026-08-13):** Staff Submit is **built-in
machinery**, not a separate form type. It triggers the **exact same Automations and
workflows as if the customer submitted the form themselves**. Canonical use case: equip
a reception-desk or telephone worker with a Staff Submit form; they ask the form's
questions while interviewing the prospective customer, submit, and the Target flows
through the identical funnel. **The synonymy principle (Mike):** *"Everything stays
synonymous as far as workflows, no matter how they came through or entered, no matter
their entry point."* - the workflow must not care which door the Target used.

### Family C - Direct / manual / machine (4)

| Entry Point | Mechanism | Notes |
|---|---|---|
| **Manual Target Creation** | Contact created by hand | Full control - ideal for high-value or complex situations |
| **Import** | CSV Contact import | Bulk entry of many Targets at once (grouped with Manual or standalone? Screenshot label was "Manual or Import") |
| **API** | Contact created via the SuiteDash API | Machine-driven entry from external systems (Mike, explicit) |
| **Zapier** | Contact created via Zapier integration | No-code machine entry from thousands of external apps (Mike, explicit) |

**Note on Family C:** Manual Creation, Import, API, and Zapier create the CRM Target
without any form being submitted - but per the DEFINITION they are still Entry Points,
because the Target enters the CRM through them. What they do NOT carry is the built-in
Kickoff machinery (Onboarding + Assignments + Automations) that fires with a form
submission.
**Partially confirmed mechanism (2026-08-13, via the Automation Opportunities list):**
for **Import**, the automation path is explicit - an Auto-Template can be applied
**inside the import wizard**, so Automations fire on newly imported Contacts
automatically (trigger #66, [automation-triggers](automation-triggers.md)). For Manual/API/Zapier entry,
the substitute-trigger path (e.g., staff-applied Auto-Templates from the Contacts
grid, or conditional-logic sweeps catching new Contacts) is not yet confirmed.

## Excluded from the Workflow Designer (hard rules)

1. **General Form is NOT an Entry Point.** It is simple data collection. Never propose it
   as a way into a workflow. (It may legitimately appear *inside* a workflow as a
   data-collection step. Whether even that is in scope is not yet confirmed.)
2. **Subscriber Form is a "Pre-Entry Point."** It only adds Targets to Marketing Audiences.
   **It is never an entry point, never a stage, never a node, and is never proposed as a way
   into a workflow.** (Mike, explicit, 2026-08-13.)

   **REFINED 2026-09-10 (Mike, confirmed):** the original rule was "do not talk about it at all",
   written before the needs list existed. Mike's confirmation: *"A subscriber form does not
   qualify as an entry point, but just to know that it's something that definitely has a use
   case in the place that I described."* So the entry-point ban is untouched and absolute; what
   is added is ONE carve-out, and only one. Where a design calls for
   a **standalone** Marketing Audience - its own list of Subscribers rather than one synced from a
   Circle - the needs list MAY name a Subscriber Form as a thing to build, "placed at the outer
   edge of their marketing". Rationale: a standalone Audience with no way to join it gets built
   and then quietly does nothing, and the needs list exists precisely to stop a customer being
   left to work that out.

   The distinction is DESIGNING WITH IT versus TELLING THEM TO BUILD IT. The workflow still must
   not contain it. If the marketing group is Circle-synced instead, there is nothing extra to
   build and the Subscriber Form is not mentioned at all.
3. **Update Form is NOT an Entry Point** - it serves Known Targets already in the system
   ("Add/Update Data & Continue Automations"). It is a mid-workflow form, not a door.
   This classification is not yet confirmed.

## Not yet confirmed

- Whether Import is its own Entry Point or grouped with manual creation. Treat it as its own door in proposals; nothing downstream depends on the grouping.
- The exact form setting that chooses the Role a new Target enters at. Say which Role the design needs, and list confirming that setting as something to check in the account.
- Whether any Entry Point behaves differently for a Company Target than for an individual.

## Next

- [Satellite index](index.md)
- [The architect mindset](architect-mindset.md)
- [The CRM model](crm-model.md)
- [Generic chain 09, Staff-Mediated Intake](../chains/generic/generic-09-staff-mediated-intake.md)
