# Generators: the factories that create records

- Purpose: Explains what a SuiteDash Generator is, lists the Generators, how they are started, and the naming rules for Proposals and Documents.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: A Generator is a blueprint that waits unchanged and creates a new record each time it is started, filled with the Target's data. Use the Dynamic Proposal Generator for automated proposals, and the Document Generator for anything that gets signed.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Sources:** Mike's complete Generators list (dumped 2026-08-13) + First Principles
> Automation Concepts transcript + Automation Suite screenshot. This satellite is
> the authoritative Generator reference.
>
> **Status:** Complete - 18 Generators + 2 production-only + trigger paths.
> The Generators seen in production are explained in
> [generators-background](generators-background.md).

## The official definition (Mike, 2026-08-13)

**A Generator is a blueprint:** a pre-configured entity that sits unchanged in the
platform, waiting to be called into action. When triggered - manually, by an
Automation, by a form submission, by a Schedule, or by an integration - it produces a
**new, standalone entity** built from the blueprint plus the data passed in at that
moment (usually the Target). **The blueprint itself never changes; it can be triggered
again and again, spawning a fresh child every time.**

The factory analogy (video): the Toyota assembly line - configured to spec, waits,
then produces a personalized product in milliseconds when combined with a Target.
*"A Proposal Generator is not a Proposal - it's a factory that creates Proposals."*
The only variable is the Target (the Target-variable principle, [automation-model](automation-model.md)).
Manual creation of products is always possible - Generators are the automation path.

## Billing Generators

| # | Generator | What it produces / how it works |
|---|---|---|
| 1 | **On-Demand Invoice Generator** | Pre-configured invoice (line items, amounts, payment options, gateways). Triggered + given a Target → complete Invoice assigned to that client. Triggers: manual from a contact, Automation, or Kickoff Form |
| 2 | **Recurring Invoice Generator** | Invoice blueprint on a schedule. Every cycle, auto-generates a fresh Invoice per assigned client **or Circle** - same items every cycle, forever, until stopped |
| 3 | **Accumulating Invoice Generator** | A **"running tab"** - add items as you work; when its schedule fires, rolls everything accumulated into one generated Invoice, **resets itself empty**, starts accumulating again |
| 4 | **On-Demand Estimate Generator** | Pre-configured Estimate blueprint → complete Estimate assigned to the Target. Manual, Automation, or Kickoff Form |
| 5 | **Proposal Generator (Dynamic)** | A pre-created Proposal that **belongs to no one** - exists only to be referenced by an Automation; when triggered, generates a **Direct Proposal** assigned to the Target on the fly. (Official UI action name: **Dynamic Proposal Generator**) |

## Document & File Generators

| # | Generator | What it produces / how it works |
|---|---|---|
| 6 | **Document Generator** | Pre-built document/contract structure (block-editor or PDF). On trigger - manual at creation, on contact/staff/company creation, or by Automation - **merges live data** into the blueprint → complete Document ready for signature. The Document is born carrying the Generator's configured Automations and fires them when signed. There is no separate "document template": the Generator is the template ([automation-model](automation-model.md), Mike 2026-12-08) |
| 7 | **Folder Generator** | Predefined folder/file structure → generates the entire folder tree (with files) inside a contact's, company's, or project's file area |

## Project Generators

| # | Generator | What it produces / how it works |
|---|---|---|
| 8 | **Project Generator** | A "pre-created" Project: title pattern, assignments, visibility, settings, optionally a paired Task Template → complete Project for the right client. Can also run **on a schedule** (auto-generate Projects) |
| 9 | **Task Template (Task/Phase Generator)** | Blueprint of Phases and Tasks → generates real Phases/Tasks inside a Project - alone or inside a Project Generator. (Due dates as Relative Dates swiveling off the Based-On Date - [automation-model](automation-model.md)) |

## CRM & Marketing Generators

| # | Generator | What it produces / how it works |
|---|---|---|
| 10 | **Follow-Up Generator** | Pre-configured sequence of Follow-Ups (Calendar events) → instantly generates the whole series on the calendar - the classic sales-cycle touch sequence |
| 11 | **Deal Generator** | Pre-configured Deal blueprint → new Deal (Pipeline card) for the Target, placed in the configured Stage. **Triggerable via Zapier** |
| 12 | **Drip Sequence Template** | Blueprint sequence of drip emails → loaded into an Email Marketing List, generates the full set of autoresponder drips for that list |

## Recurring Blueprint Generators

| # | Generator | What it produces / how it works |
|---|---|---|
| 13 | **Recurring Task Generator ("Blueprint Tasks")** | A Task flagged as recurring blueprint: every cycle the platform **duplicates it into a new standalone Task**; the blueprint advances to its next run date and waits. **Distinct from a Task Template** (Template spawns structure inside Projects; Blueprint Task spawns copies of itself on a schedule) |
| 14 | **Recurring Expense Generator** | Recurring expense blueprint → every cycle generates a new standalone one-time Expense (line items + attachments copied); blueprint advances unchanged |
| 15 | **Quiz** | Quiz blueprint → each assignment (manual or "Add to Quizzes" Automation) generates a personal quiz instance with content **frozen into an immutable snapshot** - later edits never change what already-assigned Targets see |
| 16 | **Schedule** | Blueprint of timed emails/actions → each Target added materializes a personal set of scheduled action instances (own run date + delivery state) that execute on their timers. Same shape as Drip Sequence Template |

## Intake & Onboarding Generators

| # | Generator | What it produces / how it works |
|---|---|---|
| 17 | **Checklist Generator** | Template of Checklist Items → each assignment generates a personal Checklist instance (prospect, client, or staff); unlimited Targets, each their own copy |
| 18 | **Appointment Generator** | A bookable Appointment Type (duration, availability, staff assignment, reminders, meeting provider) → each booking generates a new Appointment. Shape difference: bookings **stay linked** to the Generator (availability/settings) rather than detaching fully |

## Also available: Sales Room Generator and Auto-Decision

- **Sales Room Generator.** Creates a personalized Sales Room for a Contact: an unlisted mini website for one contact, reached by a coded link, kept current through Custom Fields while a sale takes several conversations. What it contains and its limits: [Billing and sales tools](billing-and-sales-tools.md), and [Generators background](generators-background.md).
- **Auto-Decision.** An A.I.-powered action that chooses an Auto-Template. It fits decisions that depend on many answers together, above all free text. How it decides, and where it runs: [Marketing, support, and team tools](marketing-support-and-team-tools.md), and [Generators background](generators-background.md).

## How Generators Get Triggered (the five paths)

1. **Manually** - contact/company profile sidebar, or each Generator's management screen
2. **By an Automation** - nearly every Generator is an Automation Suite action, so any
   of the 72 Automation Opportunities can fire one
3. **By a Kickoff Form / Intake Form** - submissions trigger Generators as part of
   onboarding (Project, Invoice, Estimate, Proposal, Document, Folder structure,
   Follow-Up sequence, or Checklist the moment a form is submitted) - **this is the
   mechanical heart of the Kickoff machinery** ([entry-points](entry-points.md))
4. **By a Schedule or Cron** - Recurring/Accumulating Invoice Generators and scheduled
   Project Generators fire themselves on their cycles
5. **By an Integration** - Deal Generator via Zapier

## Honorable Mentions (template mechanisms, NOT true Generators)

- **Proposal Templates** - **THEY EXIST.** Static starting points for the *manual*
  proposal builder; **copied, not triggered.** **automations use the (Dynamic) Proposal Generator; Proposal Templates
  are merely static starting points for hand-built proposals - never confuse the two,
  and the automation path is always the Generator.**
- **Email / Portal Page / Dashboard / Article Templates** - reusable content blueprints;
  produce content, not standalone business entities
- **Community Templates / Template Packs** - platform-level blueprint bundles that
  import whole asset sets (including Generators) into a Portal
- **QR Code Generator** - a utility that renders QR codes; shares the name, not the pattern

## Verified terminology rules (updated 2026-08-13)

- **Contracts, agreements, SOWs, legal documents → Document Generator** (with eSigning),
  NEVER Proposal Generator. A "Coaching Agreement" is a Document, not a Proposal.
- **Proposals = sales presentations** (Circle-based tiered content - the Row/Column/Block
  access controls in the content editor, resolved against the Target's Circles at generation
  time, so one Generator emits genuinely different documents; confirmed 2026-09-07, see the
  resolution at the end of [circles](circles.md)); **Documents = things that get signed.**
- **The automation proposal path is the (Dynamic) Proposal Generator** - its output is
  a **Direct Proposal**. "Proposal Templates" exist but are static manual-builder
  starting points; in workflow/automation contexts always say **Proposal Generator**.

## Next

- [Satellite index](index.md)
- [Subscription Plan or Recurring Invoice Generator](subscription-or-recurring-invoice.md)
- [Proposal or Document](proposal-or-document.md)
- [The Automation Model](automation-model.md)
- [Automation Actions](automation-actions.md)
- [The Template Library](template-library.md)
