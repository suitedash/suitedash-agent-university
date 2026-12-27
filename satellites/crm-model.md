# The CRM model: Roles, Companies, Contacts, and staff assignments

- Purpose: Explains the SuiteDash Role ladder and its limits, Companies and Primary Contacts, the Profile Switcher, Coordinators, and Salespersons.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: People move from the unknown audience toward Client through Subscriber, Lead, Prospect, and Client, but no step is required. Each Role limits what the platform allows: Leads have no portal and no Circles, and only Clients can have Projects. A Company acts through its Primary Contact. Every Target has one Coordinator.

## The journey toward Client

The target audience is the mass of people who do not know the business yet. The CRM moves them toward **Client**, an active, profitable relationship.

| Level | Where they are | What they can have |
|---|---|---|
| **Subscriber** | Marketing only. Not in the CRM | Email marketing and Drip Sequences in a Marketing Audience |
| **Lead** | In the CRM | Follow-ups, Notes, Tags, Audiences. No portal, no Circles, no Estimates, Proposals, or Documents, no Projects |
| **Prospect** | In the CRM | Optional portal access, Estimates, Proposals, Documents for signature, Circles. No Projects. No Invoices |
| **Client** | In the CRM, highest Role | Everything, including Projects and invoicing |

No rule says a Target must pass through every level. A business may bring people in as Clients, or as Prospects and then Clients, or skip Leads. Each business decides which levels fit, and transitions usually happen by automation or by staff at thresholds the business defines. The move from Lead to Prospect is done by staff. Proposal approval converts a Prospect to a Client.

## The Roles in detail

**Subscriber.** Lives in a Marketing Audience and receives marketing email. There is no Contact or Company record, only an email and whatever name they gave. If a Subscriber later enters the CRM, the platform recognizes them: they stay a Subscriber in the Audience and now also exist in the CRM. Leads, Prospects, and Clients can be Subscribers at the same time, which is useful because Clients should keep receiving marketing.

**Lead.** An address book of people somewhat qualified as future clients, worth following up but with little interaction yet. Example: noting businesses seen while driving around, adding them as Leads, and scheduling Follow-ups. Leads have no username or password.

**Prospect.** One step beyond Lead. A Prospect can be given portal access, for example to see case studies, so the portal works as a sales tool. Estimates, Proposals, and Documents for signature are available. A Project cannot be created for a Prospect, because a Project means a working relationship, which is a Client.

**Client.** The highest Role for CRM Targets: they pay, and business is being done. Portal access is optional, and many interactions also work by email or direct links.

Industries use "lead" and "prospect" differently. These are SuiteDash's meanings. The ladder and its limits are what matter.

## Say "prospective client" in explanations

When describing a scenario, say **prospective client** rather than the Role names. Use the capitalized Role names only when referring to the platform mechanism, for example "convert to the Client Role". People lose confidence when they must learn an internal concept to understand their own workflow. Explain in business terms first, and put platform mechanics in the setup steps.

## Companies and Contacts

Think of it from the billing side. When the business works with a Company, the invoice goes to the Company and is paid from a Company account. Assign Invoices and Projects to the Company. A Contact is an individual person, such as a sole proprietor, and the invoice goes to that person.

## Primary Contact

A Company cannot log in or type. Every Company needs a **Primary Contact**: a person with a name and, most importantly, an email address. The Primary Contact acts as the Company. All communication with the Company goes to the Primary Contact, and only to that person. There is exactly one Primary Contact per Company at a time.

The Primary Contact can be changed as often as needed. When the person leaves, a new Primary Contact takes over, and all Invoices, Projects, and CRM history stay with the Company. Picture the Company as the car and the Primary Contact as whoever is in the driver's seat. See [The architect mindset](architect-mindset.md), section 20.

## Several Companies and the Profile Switcher

One person can be Primary Contact for many Companies. At login, the **Profile Switcher** lets them choose which Company to represent, and they can also act as themselves. Example: a CPA handles taxes for three companies and the personal return of the owner of all three.

Profiles stay separate. Nothing crosses between them. Removing someone as Primary Contact removes that access cleanly, and the new Primary Contact uses their own Profile Switcher.

## Coordinator

The **Coordinator** is the Staff Member who is the point of contact for a CRM Target. Every Target always has exactly one. It can be changed by hand or by automation. A common pattern is staged onboarding: one Coordinator for the first part, then a specialist, with the handoff done by a Set Coordinator action at the transition.

## Salesperson

Salesperson has two meanings:

- **A staff Role.** A Salesperson can work on assigned Projects and has broad CRM access, but can edit or delete only Companies and Contacts they created, and can "Claim" Contacts.
- **A per-Target field.** Each Target can have an assigned Salesperson, next to the Coordinator. The Coordinator is the point of contact. The Salesperson owns the sale. It can be set when the record is created, by a Kickoff Form, or by the Set Salesperson action.

By default all Salespersons see all Contacts and Companies. Claiming hides a record from other Salespersons, which suits commission-based teams. A claimed Contact can also be shared with other Salespersons as view-only. Admins and Office Managers always see everything. A Target can be claimed by only one Salesperson and still have a different Coordinator.

For accounts with several Companies under one Primary Contact, a CRM setting chooses Shared Mode or Exclusive Mode. In Exclusive Mode, one Salesperson gets the whole group, and claiming instantly replaces other Salespersons in that group. Because of that, treat Set Salesperson as an action with possible side effects, and mention it when the owner uses Salespersons.

## Staff Roles

From highest to lowest: Super Admin (one per account, cannot be changed), Admin, Project Manager, Office Manager, Teammate, Salesperson, Freelancer. Staff Role changes go up only. Moving someone down means removing and re-adding the user. Teams are the staff-side equivalent of Circles.

## Not yet confirmed

- Whether Roles can move backward, for example Client back to Prospect.
- When a design should set the Salesperson rather than the Coordinator. A common split: the Salesperson owns the deal, the Coordinator owns the relationship.

## Next

- [Satellite index](index.md)
- [Circles](circles.md)
- [Entry Points](entry-points.md)
- [Generic chain 10, Lead Nurture to Client](../chains/generic/generic-10-lead-nurture-to-client.md)
