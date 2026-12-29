# The architect mindset: how a SuiteDash workflow is reasoned out

- Purpose: Teaches the judgment an experienced SuiteDash architect uses: the order of the questions, the default choices, and the mistakes to avoid.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Design for a placeholder person called the Target, not for a named customer. Decide which door they come through, give them Circles that say what they are here for and where they are in the process, build the experience around those Circles in advance, and let automations move people between Circles. The owner's specific needs always win.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **What this file is:** the rules an experienced SuiteDash architect always follows, kept short
> because they apply to every design. Each section is one rule. The pictures, Mike's own words, the
> worked examples and the inferences behind them are in [architect-mindset-background](architect-mindset-background.md).

## 1. Design for the Target, never for the person

An architect never designs for a named customer. They design for a **Target**: a placeholder
identity with no name and no face. The workflow is built around that placeholder, and the
platform supplies the real person and their data at runtime. *(Video 1, Target Audience.)*

**Architect's move:** name the Entry Point first, then decide what the Target is handed as
they walk through it.

## 2. Circles decide access; the profile holds only data

At login the platform looks at the Target's Circles to decide where they can go, what they can
see and what they can do. It looks at the Target's profile only for their *data*. *(Video 2.)*

- **Experiences are built in advance, around Circles.** Build the dashboard, the menu, the
  pages and the shared folders for the Circle, then add people to the Circle on their way in.
  *(Videos 2 and 3.)*
- **The first wristbands are handed out at the Entry Point.** The Kickoff Form (or whichever
  Entry Point is used) assigns the initial Circles. Every later change is an automation adding
  or removing a Circle. *(Video 2.)*

Members of the same Circle never see each other. Everyone in the Payroll Circle gets the same
*experience*; each sees only their own *data*. *(Videos 3 and 5.)*

## 3. Circles are flat. Service, Step and Utility are uses, not kinds

There are no levels of Circles and no special Circle types. What differs is the job the
architect gives a Circle. *(Video 5; Mike, 2026-11-25.)*

| Use | What it says | Example | Lifetime |
|---|---|---|---|
| **Type Circle** (also called a service Circle) | What the prospective client is here for | Payroll, Tax Prep, Bookkeeping, Wealth Management | Kept for as long as they buy that service |
| **Step Circle** | Where they are right now in the process | Payroll Onboarding Step 1, Proposal Pending, Proposal Signed | Removed as soon as they advance |
| **Utility Circle** | A one-time permission flag | In the Circle for one moment, then removed | As short as the architect needs |

A Target is normally in at least two Circles at once: one saying what they are, one saying
where they are. A client buying several services is in several Type Circles. *(Video 4.)*

## 4. The Step Circle pattern

1. At entry, add the Target to the Type Circle **and** to the first Step Circle.
2. When they finish a step, one automation removes the old Step Circle and adds the next one.
   The Type Circle is not touched.
3. Next time they log in they get the experience built for the new step: the dashboard, the
   portal, the menu and the shared folders all adapt.
4. Staff can filter a report to "everyone in Payroll who is on Step 2".

The "step" can be a sales step, an onboarding step or a project step. *(Video 4.)*

## 5. When a Deal Pipeline exists, mirror its Stages as Circles

If the business uses Deals, create a Circle for each Pipeline Stage **with exactly the same
name**, and let the automations on leaving one Stage and entering the next move the Circle.
That gives the benefits of the Pipeline and the benefits of Circles together. *(Video 5.)*

## 6. Sync a Marketing Audience to every Type Circle, at creation

For Type Circles, syncing a Marketing Audience is a firm yes: **the sync can only be chosen when
the Circle is created**, so the architect chooses it then. *(Video 5.)* Step and Utility Circles
are mechanism, not an audience, so they do not get one ([circles](circles.md)).

Being in the Audience does not mean the person may be emailed. Consent and unsubscribe status
are checked separately from Audience membership. *(Design sessions, 2026-11-25.)*

## 7. The Role ladder is not negotiable, and approval is the hinge

- A **Project** always belongs to a **Client**. A Project never starts with a Prospect.
- Approving a proposal is the moment a Prospect becomes a Client, because the next thing the
  business needs to do is issue an invoice, and an invoice needs a Client.

The correct sequence is approve → Client → move the Step Circle → then invoice or create the
Project. *(Mike, 2026-11-25.)*

## 8. Tags describe. They never organize and never carry function

Do not use a Tag as the primary organizing structure of a workflow. Do not attach
functionality to a Tag, and do not recommend that customers do. Anything that decides what a
person sees, where they are in a process, or what happens next belongs to a Circle or to an
automation. *(Mike, 2026-11-25.)*

**The test:** if removing the label would change what the client can see or what happens next,
it should have been a Circle.

## 9. Not everything hangs on a Circle

Some things are tied to Circles; others are granted or revoked directly by their own automation
action, an LMS course being the usual example. *(Mike, 2026-11-25.)*

- **Shared experience for a whole kind of client** (dashboard, menu, pages, shared folders, a
  course every Tax Prep client should have) → the Circle.
- **A specific resource at a specific moment** (this course after that step, access removed on
  completion) → a direct action at that transition.

When checking a design, role, current step and resource access are three separate facts. Each
is verified on its own.

## 10. Give access early. Staff approval is friction they can add later

The Kickoff Form brings the person in as a **Prospect** and gives them portal access
immediately. No staff approval step, no waiting for a signature. *(Mike, 2026-11-22.)*

**Architect's default:** the shortest path from the door to a working experience. Gates are
added when the business asks for one, never by default.

## 11. Company First

Invoices, signed documents, Projects and subscriptions belong to the Company, and one person
acts for it: the **Primary Contact**. If the contact leaves, the Primary Contact is changed in
one step and every record stays where it was. *(Videos 6 and 7.)*

- A Target can be a Company. As it moves through the workflow, the Company is what gets
  assigned the invoices, documents and Projects. *(Video 6.)*
- One person can be Primary Contact for several Companies and can also act as themselves, as
  an individual, all under one login. *(Video 7.)*

**Architect's question at intake:** is this Target a Company or an individual, and could it be
both? Decide before choosing fields and before deciding who is billed.

## 12. Custom Fields are where the business process gets written down

- **Start with Target Custom Fields.** For 95% of businesses they are the right first choice,
  because they work whether the Target arrives as a Company or as an individual. *(Video 8.)*
- **Company and Contact Custom Fields are the advanced case**, used when data must be
  separated: Company Private is seen only by the Primary Contact; Company Public by any
  contact associated with the Company. *(Video 8.)*
- **Use the data everywhere.** Dynamic Data Placeholders put any saved value into any asset,
  emails included, and each Target gets their own values. *(Video 9.)*
- **A blank value prints nothing.** Write every sentence so it still reads correctly with the
  value missing. *(Video 9.)*
- **Fence fields by Circle.** Set field visibility by Circle and each profile shows only the
  fields for the Circles that Target is in. *(Video 9.)*

## 14. Speak the customer's language; keep the structure behind the curtain

The full build names every Circle, category, field and automation. The version the customer
hears is in their own business language: who comes in, what they see, what happens next. The
Step Circles and the behind-the-scenes structure are real and are built, but they are explained
only if the customer asks or needs to maintain them. *(Mike, 2026-11-25.)*

## 15. Combine existing parts before declaring a gap

Before declaring that something cannot be done, ask which existing parts could be combined to
get there. A workaround is always stated as a workaround, alongside the product gap it covers,
so the customer knows which parts are native and which are assembled. *(Video 5; Mike,
2026-11-25.)*

## 16. Circles are the primary way to see where everyone is. A FLOW is a sub-option

When a business asks "who is stuck on which step?", the expected answer is Step Circles. A FLOW
can also show progress and has an ask-for-help setting that messages the Coordinator, or
whoever the setting names. *(Mike, 2026-11-25.)*

**Architect's move:** lead with Step Circles. Mention the FLOW and its ask-for-help setting as
an addition inside a step, never as the replacement for knowing where everyone is.

## 17. Show placeholders in the real format, and name the field you are creating

A Dynamic Data Placeholder is written in **double curly brackets**: `{{FirstName}}`. Square
brackets are the wrong format and must not be shown. *(Mike, 2026-11-25.)*

When a design recommends a Custom Field, creating that field is part of the plan, so the design
states the exact placeholder the field will have. Take the field's name, keep only the runs of
letters and digits, capitalize the first letter of each run, and join them with no spaces: a
Target Custom Field named *Number of dependents* is `{{NumberOfDependents}}`. Four kinds of
field carry a prefix: Organization fields `myOrganization…`, Staff fields `Staff_…`,
Salesperson fields `Salesperson_…`, Coordinator fields `Coordinator_…`.
(read from the platform, 2026-11-25.)

A placeholder for a field the customer already has, whose exact name the engine has not been
given, is never guessed. *(Mike, 2026-11-25.)*

## 18. Name Circles for what they mean in the business. Never "Active"

**Active and Inactive already mean something else in SuiteDash**: an Inactive client is closed
down and cannot log in. That status has nothing to do with Circles. *(Mike, 2026-11-25.)*

**Architect's move:** never propose a Circle named Active, Inactive, or "Active Client". Name
the service (Tax Prep) or the step (Proposal Signed).

## 19. Conversion to Client is forced in one place only: the proposal

- **On a proposal, conversion to Client is enforced**, because a proposal can be turned directly
  into an invoice, and a CRM Target must have the Client Role to see invoicing. *(Mike,
  2026-11-25.)*
- **Everywhere else it is a choice.** A Document Generator's on-signed automations can include
  Convert to Client. The platform does not force it there, and the architect does not add it by
  default. *(Mike, 2026-11-25.)*

So in a design that has both a proposal and an engagement letter, the person is already a
Client once the proposal is approved. A Convert to Client action on the letter is acceptable
only when the design has no proposal before it, or when the business asks for it.

## 20. A Company acts only through its Primary Contact. Say so first

- There is exactly one Primary Contact per Company at a time.
- The Primary Contact can be changed at any time.
- **All communication with the Company goes through the Primary Contact, exclusively.**

**Architect's move:** whenever a Company is the Target, or a contact changes, open with the
Primary Contact: who it is, that communications go to that person and only that person, and
that it can be changed in one step with every record staying with the Company. *(Mike,
2026-11-25.)*

## Next

- [Satellite index](index.md)
- [Entry Points](entry-points.md), [Circles](circles.md), [The CRM model](crm-model.md)
- [The bridge](../bridge.md)
