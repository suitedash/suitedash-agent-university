# Automation Triggers: the Automation Opportunities

- Purpose: Lists the events in SuiteDash that can start automations, grouped by area, with the patterns that help an agent choose the right one.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: An Automation Opportunity is an event the platform can detect, such as a payment, a signature, a booking, or a form submission. Prefer triggers set on a Generator or Template, so one setup covers every record it creates. Use only triggers on this list.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's complete list, dumped 2026-08-13 (72 opportunities). Official
> definition (Mike, refined 2026-08-13): an **Automation Opportunity** is **any event
> that can serve as a triggering mechanism - a deterministic trigger the platform can
> programmatically identify** (a completion, a finalization, a payment, a click, a
> status change) at which moment the configured Automations fire automatically.
>
> **Status:** Complete inventory captured. Structural patterns analyzed below.
> Companion files: [automation-model](automation-model.md) (concepts), [automation-actions](automation-actions.md) (the
> Automation Suite - what fires).

## Structural patterns across the list (read this first)

These five patterns matter more than any individual entry - they let the Designer
*reason* about triggers:

1. **Configuration surface determines scope.** Triggers live at four levels:
   - **Instance-level** - on the specific Invoice, Project, Estimate (one asset only)
   - **Generator-level** - on the Generator; fires for **every child it creates**
     (e.g., "Generated Project Completed" configured once on the Project Generator
     applies to all Projects it spins up)
   - **Template-level** - inside Project Templates (Phase/Task Automations replicate
     into every generated Phase/Task), Drip Sequence Templates, Contract Templates,
     Event Templates
   - **Settings-level** - company Onboarding Automations, Card-on-File settings,
     PCI Vault settings
   **Design habit: prefer Generator/Template-level triggers in workflows** - that's
   build-once-run-many; instance-level is for bespoke handling.
2. **Staff variants are a first-class pattern.** LMS (Product/Course/Module/Lesson),
   Forms, FLOWs, Checklists, Schedules, and Document signing all offer parallel
   staff-facing triggers. Workflows can automate *staff* journeys, not just client ones.
3. **Per-answer-choice form triggers.** Form Submitted can be configured **per answer
   choice** - different Automations for different answers. This is the second decision
   mechanism (alongside Click-to-Trigger buttons, [automation-model](automation-model.md)). Distinct
   from **Form Conditional Logic** (help doc 511, pulled 2026-08-30), which only
   SHOWS/HIDES fields DURING form-filling and fires no Automations; and from
   Auto-Template **Trigger Logic** (help doc 437), which fires on daily condition
   sweeps with no form involved. Three layers, three jobs - see the logic-layer map
   in [automation-model](automation-model.md).
4. **Purchase triggers cascade across document types.** Saved Item / Add-on / Package /
   Price Bump purchase triggers fire on invoice-paid, with variants on estimate-approved
   and proposal-signed - and are configurable inline in the line-item dialogs (no trip
   to the Saved Items library). Mike calls this the "surgical instrument": attach delivery to
   what was bought, not only to the invoice ([billing-and-sales-tools](billing-and-sales-tools.md)).
5. **The Auto-Template layer is itself a trigger surface** - manual grids, bulk
   actions, clickable elements, and daily conditional sweeps (entries 61-72).

## Billing & Payments

| # | Trigger | Fires when / where configured |
|---|---|---|
| 1 | **Invoice Paid** | Invoice paid in full. On any invoice's edit screen |
| 2 | **Invoice Generator Paid** | An invoice produced by an Invoice Generator is paid. On the Generator |
| 3 | **Estimate Converted** | Estimate approved + converted to invoice (also On-Demand Estimates) |
| 4 | **Recurring Invoice Generated** | The moment a Recurring Profile generates a new invoice |
| 5 | **Recurring Invoice Paid** | A Recurring Profile's invoice is paid |
| Invoice Past Due | An invoice is past its due date and still not fully paid. Runs once per invoice. Set on an Invoice, an Invoice Generator, or a Recurring Invoice Generator |
| 6 | **Accumulating Invoice Generated** | The moment an Accumulating Profile generates its invoice |
| 7 | **Accumulating Invoice Paid** | An Accumulating Profile's invoice is paid |
| 8 | **Subscription Paid** | Subscription created/paid, including every successful renewal except the last one on a plan with a fixed number of cycles (that one fires Expired) - 1 of 4 events on every Subscription Plan |
| 9 | **Subscription Expired** | Subscription reaches expiration |
| 10 | **Subscription Canceled** | Subscription canceled |
| 11 | **Subscription Unpaid** | Subscription payment fails |
| 12 | **Item Purchased** | Invoice containing this Saved Item is paid. Variants: estimate-approved, proposal-signed |
| 13 | **Add-on Purchased** | Same pattern for Saved Add-ons (both variants) |
| 14 | **Package Purchased** | Same pattern for Saved Packages (both variants) |
| 15 | **Price Bump Purchased** | Same pattern for Saved Price Bumps (both variants) |
| 16 | **Inline Line-Item Purchases** | The same item/add-on/package triggers, configured inside the Add Item/Add-on/Package dialogs while building an invoice, estimate, or generator |
| 17 | **Inline Subscription Plan Events** | The 4 subscription events configurable inline when creating a plan from a billing document's line item |
| 18 | **Card on File Added** | Customer adds a credit card on file (Card-on-File settings) |
| 19 | **Bank Account Added** | Customer adds a bank account |
| 20 | **Bank Account Validated** | Bank account passes validation |
| 21 | **Card Vaulted** | Card added to the PCI Vault (PCI Vault settings) |
| 22 | **Card Removed from Vault** | Card removed from the PCI Vault |
| 23 | **Reseller Pro Package Purchased** | White-label/resold package purchased |
| 24 | **Reseller Pro Price Bump Purchased** | Resold price bump purchased |
| 25 | **Reseller Pro Add-on Purchased** | Resold add-on purchased |

## Projects

| # | Trigger | Fires when / where configured |
|---|---|---|
| 26 | **Project Completed** | Project status → Complete. On the project |
| 27 | **Phase Completed** | A Phase → Complete |
| 28 | **Task Completed** | A Task → Complete |
| 29 | **Work Request Item Converted** | A Work Request item is converted |
| 30 | **Project Generated** | Immediately when a Project Generator spins up a Project. On the Generator |
| 31 | **Generated Project Completed** | Any Project from this Generator completes. Once on the Generator - covers all children |
| 32 | **Project Template Phase Automations** | Attached to a Phase inside a Project Template; replicated into every generated Phase |
| 33 | **Project Template Task Automations** | Attached to a Task inside a Project Template; replicated into every generated Task |

## LMS

| # | Trigger | Fires when |
|---|---|---|
| 34 | **Product Completed** | Contact completes every Course in an LMS Product (staff version available) |
| 35 | **Course Completed** | Contact completes a Course (staff version) |
| 36 | **Module Completed** | Contact completes a Module (staff version) |
| 37 | **Lesson Completed** | Contact completes a Lesson (staff version) |
| 38 | **Landing Page - Known Visitor Completes Checkout** | Recognized contact/staff completes checkout on an LMS Landing Page |
| 39 | **Landing Page - Unknown Visitor** | Onboarding Automations for unrecognized LMS Landing Page visitors |

## CRM & Marketing

| # | Trigger | Fires when / where configured |
|---|---|---|
| 40 | **Deal Moved Between Stages** | Deal moves Pipeline Stage. On the Stage or a Deal Generator; separate **move-in and move-out** triggers per Stage |
| 41 | **Follow-Up Marked Complete** | A CRM Follow-Up is marked complete. On individual Follow-ups, quick-create from contact tabs, and Event Templates (2026-08-30: "Event Templates" sits in the Follow-up machinery family - Event Generator = Follow-up Generator, docs 91/538/67; exact UI string still undocumented) |
| 42 | **Proposal Approved** | Proposal approved/signed. In the proposal builder; "also available on Proposal Templates". Proposal Templates exist as static starting points for the manual proposal builder. |
| 43 | **Proposal Rejected** | Proposal rejected. Alongside Approved in the builder |
| 44 | **Document Fully Signed (Contact)** | Document collects all required signatures from a CRM Target. On Contract Templates |
| 45 | **Document Fully Signed (Staff)** | Document fully signed by a Staff Target |
| 46 | **Autoresponder Drip Fires** | At each email-marketing autoresponder's interval |
| 47 | **Drip Sequence Step Fires** | At each step interval of a Drip Sequence Template |
| 48 | **Appointment Booked** | Appointment booked via Appointment Generator (Calendar) |
| 49 | **Appointment Rescheduled** | Appointment rescheduled |
| 50 | **Appointment Canceled** | Appointment canceled |
| 51 | **Appointment Completed** | Appointment marked completed |
| 52 | **Schedule Action Fires** | At a Schedule action's timed interval (before/after). Contact- and staff-targeted Schedules |

## Forms, FLOWs & Checklists

| # | Trigger | Fires when / where configured |
|---|---|---|
| 53 | **Form Submitted** | Form completed. **Configurable per answer choice** (different Automations per answer); contact-facing and staff-facing variants |
| 54 | **Form Action Chain** | "Trigger Automations" link inside the form builder's action chain - fires as part of a chained sequence of form actions |
| 55 | **FLOW Step Completed** | An individual FLOW Step completes (contact + staff variants) |
| 56 | **FLOW Completed** | An entire FLOW completes (contact + staff variants) |
| 57 | **Checklist Completed** | A Checklist fully completes (contact + staff variants) |
| 58 | **Checklist Item Status Changed** | Per Checklist Item - separate Automations for **Start, Complete, and Stuck** transitions |

## Company Onboarding

| # | Trigger | Fires when / where configured |
|---|---|---|
| 59 | **Prospect Confirms Account & Logs In** | Prospect confirms account + first Portal login. Company settings → Onboarding Automations |
| 60 | **Client Confirms Account & Logs In** | Client confirms account + Portal login |

## The Auto-Template Layer (triggers 61-72)

Auto-Templates = pre-built bundles of Automations, fired anywhere. Management:
**Automations → Auto-Templates** (build, edit, duplicate, delete, conditional logic).

**Manual application surfaces:**
| # | Surface | How |
|---|---|---|
| 61 | **Staff Members** | Row action or bulk action from the Staff grid |
| 62 | **CRM Contacts** | Contacts grid (row/bulk), Apply flyout, or contact profile sidebar |
| 63 | **CRM Companies** | Bulk-apply to members of selected Companies |
| 64 | **Circles & Marketing Lists** | Every member, from grid or Circle header |
| 65 | **Staff Teams** | Every member, from grid or Team header |
| 66 | **CRM Import** | Applied inside the import wizard - Automations fire on newly imported Contacts automatically (**this is the Import entry point's automation path - closes the Family C question in [entry-points](entry-points.md)**) |
| 67 | **Inside Any Automations Modal** | "Apply Existing Action Template" pulls a saved template into whatever trigger is being configured. The official name, Action Template or Auto-Template, is not yet confirmed. |
| 68 | **Nested Inside Another Automation** | "Trigger Auto-Template" is itself an action - any trigger can fire a whole template |

**Click-to-fire surfaces:**
| # | Surface | How |
|---|---|---|
| 69 | **Custom Menu Items** | Menu Item fires a template on whoever clicks it |
| 70 | **Buttons, Images & Icons (Content Block Editor)** | Clickable elements fire on the clicking user; **in emails, each recipient gets a personalized link that fires on them** |
| 71 | **Checklist Item Links** | A Checklist Item fires a template on the assignee when clicked |

**Automatic (no click):**
| # | Surface | How |
|---|---|---|
| 72 | **Conditional Logic ("Trigger Logic")** | If/Every date-based conditions per Auto-Template ("if this date is today", "every 30 days"). **Scheduled sweeps check conditions DAILY** and fire on every matching contact/staff member |

## Next

- [Satellite index](index.md)
- [The Automation Model](automation-model.md)
- [Automation Actions](automation-actions.md)
