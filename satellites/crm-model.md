# The CRM model: Roles, Companies, Contacts, and staff assignments

- Purpose: Explains the SuiteDash Role ladder and its limits, Companies and Primary Contacts, the Profile Switcher, Coordinators, and Salespersons.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: People move from the unknown audience toward Client through Subscriber, Lead, Prospect, and Client, but no step is required. Each Role limits what the platform allows: Leads have no portal and no Circles, and only Clients can have Projects. A Company acts through its Primary Contact. Every Target has one Coordinator.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's First Principles training video transcript (CRM core concepts),
> dumped 2026-08-13. This is the authoritative conceptual foundation - Mike's own
> teaching language. Near-verbatim in structure; analogies preserved because they are
> teaching tools the Workflow Designer can reuse in "why" explanations.
>
> **Status:** Core captured from transcript.

## The journey: Target Audience → Client

The target audience = the mass of people on the internet you don't know yet, whom you
want to move toward your organization. The CRM model moves them through a series of
steps toward the ultimate goal: **Client** - an active, profitable relationship.

```
Target Audience (unknown, out on the internet)
      │
      ▼
SUBSCRIBER ──── marketing level only ── NOT in the CRM
      │            ("a bite" - they interact)
      ▼
LEAD ────────── in the CRM, no Portal access
      │
      ▼
PROSPECT ────── in the CRM, optional Portal access, sales assets
      │
      ▼
CLIENT ──────── highest CRM Target role; active profitable relationship
```

**There is no hard rule that a Target must pass through every level.** A business may
bring people in directly as Clients, or as Prospects then Clients, skip Leads entirely,
etc. Each business decides which levels fit its use case and builds workflows around
that. Level transitions are typically driven by Automations on thresholds the business
defines ("ready for your CRM or not ready" is a per-business decision).

## The Roles in detail

### Subscriber (marketing level - NOT a CRM role)

- Lives in a **Marketing Audience** - receives email marketing / Drip Campaigns.
- **NOT in the CRM.** No Contact/Company record. You have their email + whatever name
  they gave; nothing more. Found in the Marketing Audience list, never in Contacts.
- Analogy: fishing - thousands in the lake, you're throwing lures.
- Typically the *first, most surface* relationship - they came through a signup
  (Subscriber Form) with only mild interest.
- **Identity resolution:** if a Subscriber later "bites" and is added to the CRM as a
  Lead/Prospect/Client, the platform recognizes it - they remain a Subscriber in the
  Audience AND now exist in the CRM.
- Lead/Prospect/Client can ALSO be Subscribers simultaneously (you want Clients to
  receive marketing too). Adding to an Audience is optional when adding to the CRM.
- **Cross-link:** this is why the Subscriber Form is a "Pre-Entry Point"
  (see [entry-points](entry-points.md)) - it enters a Target into *marketing*, not into the CRM.

### Lead (CRM role, lowest)

- **In the CRM.** Think: an address book of people you've *somewhat qualified* as
  prospective future Clients - you want to follow up, but there's little interaction yet.
- Canonical example (Mike): driving down the street listing businesses you'd like to
  talk to - record them, add them as Leads, then use CRM tools to schedule Follow-ups
  and reminder events to initiate the relationship.
- **NO Portal access.** No username/password. The relationship hasn't developed that far.
- Can: schedule events/Follow-ups, be added to Audiences, keep Notes, be converted
  to Prospect or Client.

### Prospect (CRM role, middle)

- **In the CRM**, one level beyond Lead.
- **CAN be given Portal access** (optional) - e.g., to show case studies or work
  samples, using the Portal as a sales tool to push them toward Client.
- **Sales assets are available:** Estimates, Proposals, Contracts/Documents for
  signature - everything needed to close before the Client phase.
- **CRITICAL LIMIT: you cannot create a Project for a Prospect.** A Project means an
  exchange-of-value working relationship - that is, by definition, a Client.

### Client (CRM role, highest)

- The highest role available for CRM Targets. Definition: an **active, profitable
  relationship** - they pay you, you do business.
- Portal access optional (most choose yes) - but many interactions work fine over
  email and non-logged-in / direct-link tools.

### Roles carry functionality limits (design-critical)

Roles are not just labels - they gate what the platform allows:

| Capability | Lead | Prospect | Client |
|---|---|---|---|
| In the CRM | | | |
| Portal access | | optional | optional |
| Estimates / Proposals / Documents | | | |
| **Projects** | | **(hard rule)** | |
| Circles membership | | | (see [circles](circles.md)) |

**Nomenclature caveat (Mike):** every industry uses "lead"/"prospect" differently - 
these definitions are SuiteDash's interpretation; the structure follows standard
business logic. Don't get caught up in naming; the *ladder and its limits* are what matter.

**Voice rule (Mike, 2026-08-13):** the Workflow Designer should NOT talk in terms of
"Prospect"/"Client" (the Role names) when narrating scenarios. The safer generic term is
**"prospective client"** - it covers all scenarios without committing to a specific Role
ladder position. Reserve "Prospect"/"Client" (capitalized) for references to the actual
platform Role mechanism (e.g., "convert to the Client Role"); everywhere else - 
stage descriptions, node descriptions, "why" explanations, summaries - say
**"prospective client."**

**The rationale (Mike) - a general design philosophy:** understanding the Roles and
how they work is a *comprehension burden*. **People catastrophize when they don't
understand something immediately** - so we take out every point of friction we can.
Speaking in Role names forces the user to learn the Role ladder just to read their own
workflow; "prospective client" reads correctly with zero learning. **General principle
for the Designer: never make the user comprehend a platform-internal concept in order
to understand their own workflow.** Explain in business terms first; platform mechanics
appear only in configuration steps where they're actually being configured.

## Companies vs. Contacts

- Best lens: **the tax standpoint.** Doing business with a Company = invoice issued to
  the Company, paid from a Company bank account - the entire money trail is
  company-to-company. Assign Invoices and Projects to the Company.
- A **Contact** = an individual person (sole proprietor, no company setup) - you issue
  the Invoice directly to the person, first name + last name.

## Primary Contact

- A Company can't be interacted with directly - *"companies don't have fingers and
  don't type on keyboards."* Every Company needs a **Primary Contact**: a person with
  first name, last name, and (most importantly) an **email address**.
- The Primary Contact **interacts AS the Company** - that is the entirety of the
  relationship.
- **Swappable ad infinitum:** when the person leaves (Mike: "moves upstate to raise
  alpacas and live in a yurt"), assign a new Primary Contact and business continues - 
  all Invoices, Projects, and CRM history stay attached to the Company, untouched.
- Analogy: the Company is the car; the Primary Contact is whoever currently sits in
  the driver's seat.

## Multiple Companies + Profile Switcher

- One person can be Primary Contact for **many** Companies simultaneously.
- On login, the **Profile Switcher** lets them choose which Company to represent - 
  "sitting down in the seat of the car and driving the company." It's like putting on
  a mask: they ARE Company A now; switch, and they're Company B.
- They can also switch to represent **themselves personally** as an individual Contact.
- Canonical use case (Mike): a CPA doing taxes for three Companies plus the personal
  taxes of the entrepreneur who owns all three.
- **Encapsulation guarantee:** no crossing of assets, no data leakage between profiles - 
  everything is clean and insulated.
- Removing someone as Primary Contact revokes that access cleanly - no residual data;
  the new Primary Contact takes over via their own Profile Switcher.

## Coordinator

- A **Staff Member** (can be you) who is the **point of contact for each CRM Target**.
- **Required field** - every CRM Target always has exactly one Coordinator assigned.
- Gives a definite, dynamically-assignable point of contact per Target.
- Can be changed manually **or via Automation** - canonical pattern: staged onboarding
  where Phase 1 = Coordinator A, Phase 2 = Coordinator B (a specialist); the phase-
  transition Automation includes a "set Coordinator" step and the handoff is instant.

## Staff Roles - the internal ladder (article 291, last updated 2025-12-19)

Staff (Internal) roles, highest to lowest - the platform enforces **"up the ladder"
changes only**: you can promote a user (Teammate → Project Manager → Admin) but
**cannot demote**; the only way down is delete-and-re-add the user (demotion breaks
visibility of assets the user was already added to):

1. **Super Admin** - owns the license; full access incl. Manage Account; **exactly one
   per account, unchangeable**
2. **Admin** - nearly everything; cannot touch the Super Admin's details, Manage
   Account, or white-label options/integrations. (**Admin Manager** toggle: like Admin
   but CAN be given white-label access; multiple allowed - article 621)
3. **Project Manager** - Admin-level in **Projects + CRM** only; no Office areas, no
   Admin Settings
4. **Office Manager** - Admin-level in **Office + CRM** only; no Projects section, no
   Admin Settings
5. **Teammate** - limited Projects access; only assigned Projects, limited within them
   (no Client Talk); **cannot be Project Leader**
6. **Salesperson** - see next section
7. **Freelancer** - like Teammate minus Team Talk, Files, Live Chat

## Salesperson (the field AND the Role) - enriched 2026-08-30

**Two meanings, one name** (official nomenclature capitalizes it):

- **The Staff Role (article 291):** a lower-level internal user - Teammate-like in
  Projects (assignable to Projects/Tasks), PLUS broad **CRM access**: can create
  Companies, Contacts, Follow-ups, Goals; can **edit/delete only Companies & Contacts
  they themselves created**; unique ability to **"Claim"** Contacts.
- **The per-Target assignment field (articles 421, 95, 84, 433):** every Target can
  have an **assigned Salesperson** - a second staff-assignment field **alongside
  Coordinator** (Coordinator = point of contact; Salesperson = sales ownership +
  visibility). Assigned on contact/company create screens, via Kickoff Forms (84),
  or via the **Set Salesperson** Automation action (433, last updated 2026-08-05).

**The Claiming / visibility model (article 421, last updated 2024-10-25):**
- Default: all Contacts/Companies are visible to all Salespersons. **"Claiming"** a
  Contact/Company **hides it from all OTHER Salespersons** - built for insulated,
  commission-based sales teams. The restriction binds **only the Salesperson Role**;
  Admins & Office Managers always see everything.
- A Target can be Claimed by **only ONE** Salesperson but can simultaneously have a
  **different Coordinator**. If the Salesperson *is* set as Coordinator, the Claim is
  automatic. A Contact can additionally be **Shared** with other Salespersons
  (view-only; they can't see visibility options).
- **Shared Mode vs. Exclusive Mode** (CRM > Settings) governs multi-Company Networks:
  *Shared* = each Company in a Primary Contact's network can be claimed by a different
  Salesperson (who then share visibility of the common Primary Contact); *Exclusive* =
  ONE Salesperson gets the **entire Network** (Primary Contact + all their Companies) - 
  triggering an Exclusive claim **instantly replaces** any other Salesperson assigned
  anywhere in that Network. This is why article 433 warns that the Set Salesperson
  Automation "can have an automated downstream effect."
- **Self-claim paths:** a Salesperson creating a Contact/Company (or whose Kickoff
  Form is submitted) auto-claims it; the "Claimed by" option is hidden from them.
- Commission pattern (433): an invoice-paid Automation can update a Custom Field on the
  Client's **Salesperson** (e.g., `[[current_value]] + [[inv_payment]] * 0.25` = 25%
  commission accrual).
- **DDP categories exist for both Coordinator and Salesperson** (article 294) - both
  fields are first-class mergeable data.

## Not yet confirmed

- Whether Roles can move backward, for example Client back to Prospect.
- When a design should set the Salesperson rather than the Coordinator. A common split: the Salesperson owns the deal, the Coordinator owns the relationship.

## Next

- [Satellite index](index.md)
- [Circles](circles.md)
- [Entry Points](entry-points.md)
- [Generic chain 10, Lead Nurture to Client](../chains/generic/generic-10-lead-nurture-to-client.md)
