# Generators: the factories that create records

- Purpose: Explains what a SuiteDash Generator is, lists the Generators, how they are started, and the naming rules for Proposals and Documents.
- Last updated: Monday, December 28, 2026 (Eastern)

TL;DR: A Generator is a blueprint that waits unchanged and creates a new record each time it is started, filled with the Target's data. Use the Dynamic Proposal Generator for automated proposals, and the Document Generator for anything that gets signed.

## What a Generator is

A Generator is a blueprint: a prepared item that sits unchanged until it is called. When it is started, by hand, by an automation, by a form submission, by a schedule, or by an integration, it creates a **new, separate record** from the blueprint plus the data passed in, usually the Target. The blueprint never changes and can be used again and again.

A Proposal Generator is not a Proposal. It is a factory that creates Proposals. The only variable is the Target. Records can always be created by hand. Generators are the automation path.

## Billing Generators

| Generator | What it creates |
|---|---|
| **On-Demand Invoice Generator** | A prepared Invoice assigned to the Target. Started by hand, by automation, or by a Kickoff Form. Only for Clients. |
| **Recurring Invoice Generator** | A new Invoice each cycle for each assigned client or Circle, until stopped |
| **Accumulating Invoice Generator** | A running tab. Items are added as work happens, and each cycle rolls them into one Invoice and resets the tab |
| **On-Demand Estimate Generator** | A prepared Estimate assigned to the Target |
| **Proposal Generator (Dynamic)** | A Proposal that belongs to no one until an automation starts it, then creates a Direct Proposal for the Target |

## Document and file Generators

| Generator | What it creates |
|---|---|
| **Document Generator** | A prepared document or contract with live data merged in, ready for signature |
| **Folder Generator** | A prepared folder and file structure inside a Contact's, Company's, or Project's files |

## Project Generators

| Generator | What it creates |
|---|---|
| **Project Generator** | A prepared Project with its settings and assignments, optionally with a Task Template. Can also run on a schedule. Only for Clients. Scheduled generation requires at least one Client or Circle assigned. |
| **Task Template** | Prepared Phases and Tasks created inside a Project, with due dates as Relative Dates from the Based-On Date |

## CRM and marketing Generators

| Generator | What it creates |
|---|---|
| **Follow-up Generator** | A prepared sequence of calendar Follow-ups, placed on the Calendar at once. Often used for the sales follow-up sequence. Each Follow-up can run its own automations when marked complete |
| **Deal Generator** | A prepared Deal for the Target in a chosen Stage. Can be started through Zapier |
| **Drip Sequence Template** | A prepared sequence of drip emails loaded into an Email Marketing list |

## Recurring and reusable blueprints

| Generator | What it creates |
|---|---|
| **Recurring Task Generator** | A blueprint Task copied into a new Task each cycle. Different from a Task Template, which builds structure inside Projects |
| **Recurring Expense Generator** | A new one-time Expense each cycle |
| **Quiz** | A personal Quiz for each assignment, frozen as it was when assigned, so later edits do not change what assigned people see |
| **Schedule** | A personal set of timed steps for each Target added. CRM Schedules are only for Prospects and Clients. Staff Schedules are separate. |

## Intake and onboarding Generators

| Generator | What it creates |
|---|---|
| **Checklist Generator** | A personal Checklist for each assignment, for a Prospect, Client, or Staff Member |
| **Appointment Generator** | A bookable appointment type. Each booking creates an Appointment that stays linked to its Generator's availability and settings |

## Also available

- **Sales Room Generator.** Creates a personalized Sales Room for a Contact. Its contents are not documented here, so do not describe them in a proposal.
- **Auto-Decision.** An A.I.-powered action that chooses an Auto-Template. How it decides is not documented here.

## Five ways a Generator starts

1. **By hand**, from a Contact or Company sidebar or the Generator's own screen.
2. **By an automation**, since most Generators are Automation Suite actions.
3. **By a Kickoff Form**, which can start Projects, Invoices, Estimates, Proposals, Documents, folders, Follow-ups, or Checklists on submission. This is the heart of the Kickoff machinery.
4. **By a schedule**, for Recurring and Accumulating Invoice Generators and scheduled Project Generators.
5. **By an integration**, such as the Deal Generator through Zapier.

## Templates that are not Generators

- **Proposal Templates** exist, but they are static starting points for building a Proposal by hand. They are copied, not started. Automated proposals always use the Dynamic Proposal Generator.
- **Email, Portal Page, Dashboard, and Article Templates** are reusable content.
- **Template Packs** bring whole sets of assets into a portal. See [The Template Library](template-library.md).

## Naming rules

- Contracts, agreements, statements of work, engagement letters, and waivers use the **Document Generator** with eSigning, never the Proposal Generator.
- Proposals present pricing and tiers. Documents are signed.
- In a workflow, the proposal step is the Dynamic Proposal Generator.

## Next

- [Satellite index](index.md)
- [Subscription Plan or Recurring Invoice Generator](subscription-or-recurring-invoice.md)
- [Proposal or Document](proposal-or-document.md)
- [The Automation Model](automation-model.md)
- [Automation Actions](automation-actions.md)
- [The Template Library](template-library.md)
