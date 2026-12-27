# The architect mindset: how a SuiteDash workflow is reasoned out

- Purpose: Teaches the judgment an experienced SuiteDash architect uses: the order of the questions, the default choices, and the mistakes to avoid.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: Design for a placeholder person called the Target, not for a named customer. Decide which door they come through, give them Circles that say what they are here for and where they are in the process, build the experience around those Circles in advance, and let automations move people between Circles. The owner's specific needs always win.

The other satellites explain what each part of SuiteDash does. This one explains how an architect decides. Read it as judgment, then use the other satellites for the detail.

## 1. Design for the Target, never for a named person

An architect builds around a **Target**: a placeholder identity with no name and no face. The platform fills in the real person and their data when the workflow runs. That is why one design can serve thousands of prospective clients, each seeing it filled with their own name, profile, and classification.

Picture the business as a building with several doors, and a crowd outside. Each person in the crowd is a Target. So the first question is never "what should the portal look like?" It is "which door do they come through?" That door is the Entry Point.

**Architect's move:** name the Entry Point first, then decide what the Target receives as they walk through it. See [Entry Points](entry-points.md).

## 2. Circles are wristbands, and the platform reads the wristband

At a concert, security does not ask your name. They look at your wrist: general admission, VIP, backstage. SuiteDash works the same way. At login it checks the Target's Circles to decide where they can go, what they can see, and what they can do. It reads the Target's profile only for their data.

Two habits follow:

- **Build the experience in advance, around Circles.** You do not need to know who arrives next week. Build the Dashboard, menu, pages, and shared folders for the Circle, then add people to the Circle on their way in.
- **The first wristbands are handed out at the Entry Point.** The Kickoff Form, or whichever Entry Point is used, assigns the first Circles. Every later change is an automation adding or removing a Circle.

People in the same Circle never see each other. Five clients in one Circle cannot see each other's names, records, or files. Everyone in a Payroll Circle gets the same experience, and each sees only their own data. See [Circles](circles.md).

## 3. Circles are flat. Type, Step, and Utility are uses, not kinds

There are no levels of Circles and no special Circle types. There is one flat structure, and a Target can be in one Circle or in many. What differs is the job the architect gives a Circle.

| Use | What it says | Example | How long it lasts |
|---|---|---|---|
| **Type Circle** (also called a service Circle) | What the prospective client is here for | Payroll, Tax Prep, Bookkeeping, Wealth Management | As long as they buy that service |
| **Step Circle** | Where they are right now | Payroll Onboarding Step 1, Proposal Pending, Proposal Signed | Removed when they move on |
| **Utility Circle** | A short-lived permission flag | In the Circle for one moment, then removed | As short as the design needs |

A Target is usually in at least two Circles at once: one for what they are, one for where they are. A client who buys several services is in several Type Circles, and that is normal.

## 4. The Step Circle pattern

Ask the owner: can you look across your whole client base and say which onboarding step each client is in? Most businesses cannot. Step Circles answer that. A "step" can be a sales step, an onboarding step, or a project step.

1. At entry, add the Target to the Type Circle and to the first Step Circle.
2. When they finish a step, one automation removes the old Step Circle and adds the next. The Type Circle stays.
3. At the next login they get the experience built for the new step: Dashboard, portal, menu, and shared folders.
4. Staff can filter for "everyone in Payroll who is on Step 2".

**Worked example, proposal signing.** Tax Prep is the Type Circle. Proposal Pending and Proposal Signed are Step Circles. When the proposal is approved, the Prospect becomes a Client (section 7), Proposal Pending is removed, Proposal Signed is added, and Tax Prep stays.

## 5. When the business uses Deals, mirror each Stage as a Circle

If the business uses a Deal Pipeline, create one Circle for each Pipeline Stage with exactly the same name. The Stage's own automations, on leaving one Stage and entering the next, move the Circle. That gives the business the Pipeline view and the Circle experience together.

Let the Stage automations be the only thing that moves the matching Circle. If a form, a Generator, and a Stage all move the same Step Circle, one transition has three owners and will drift. Moving Deals by hand still fires those Stage automations, and the platform cannot tell an accidental drag from an intended one, so say so if the owner plans to drag Deals.

## 6. Sync a Marketing Audience to every Type Circle when it is created

When a Circle is created, the platform asks whether to sync a Marketing Audience. Recommend it by default for every Type Circle, even if the business never plans a campaign, because the sync can only be chosen at creation. A synced Audience costs nothing and stays in step with membership.

Two exceptions only: the owner is certain the Circle will never be messaged, and Circles whose job is mechanism rather than identity, such as Step and Utility Circles.

Being in an Audience does not by itself mean the person may be emailed. Consent and unsubscribe status are checked separately.

## 7. The Role ladder is fixed, and proposal approval is the hinge

- A **Project** always belongs to a **Client**. A Project never starts with a Prospect.
- Approving a proposal makes a Prospect a Client, because the next step is usually an invoice, and invoicing needs a Client.
- Do not design around this. It is how the platform is built.

The correct order is: proposal approved, convert to the Client Role, move the Step Circle, then invoice or create the Project. Keeping someone a Prospect after approval and only adding a Tag is wrong on both counts. See [The CRM model](crm-model.md).

## 8. Tags describe. They never organize and never carry function

A Tag is a descriptive label on a record. Do not use Tags as the organizing structure of a workflow, and do not attach functionality to them. Anything that decides what a person sees, where they are, or what happens next belongs to a Circle or an automation.

**The test:** if removing the label would change what the client can see or what happens next, it should have been a Circle.

## 9. Not everything hangs on a Circle

Some access is tied to Circles. Other access, an LMS course being the usual example, is granted or removed by its own automation action. Every place that can add or remove a Circle also offers those actions, so doing both at one transition costs almost nothing.

- **A shared experience for a whole kind of client** (Dashboard, menu, pages, shared folders, a course every Tax Prep client should have): use the Circle.
- **A specific resource at a specific moment** (this course after that step, access removed on completion): use a direct action at that transition.

Simple levels use the Circle. More complex levels stay granular. When checking a design, treat Role, current step, and resource access as three separate facts and verify each one.

## 10. Give access early. Approval gates are friction the owner can add later

In a starter client portal design, the Kickoff Form brings the person in as a Prospect and gives portal access right away, with no staff approval and no waiting for a signature. An approval step is friction the business can add later if it needs it.

**Default:** the shortest path from the door to a working experience. Add gates only when the business asks for one.

## 11. Company First

A business often does business with a company, not with the person it happens to be talking to. Invoices, signed documents, Projects, and subscriptions then belong to the Company. If the contact leaves, the Primary Contact is changed in one step and every record stays with the Company.

- A Target can be a Company. As it moves through the workflow, the Company is what receives the invoices, documents, and Projects.
- One person can be Primary Contact for several Companies. After one login, the Profile Switcher lets them act as Company A, then B, then C, and each Company's data stays separate.
- The same person can also act as themselves. Example: an entrepreneur with three companies and a personal tax return, all under one login.

**Question at intake:** is this Target a Company, an individual, or possibly both? Decide before choosing fields and before deciding who is billed.

## 12. Custom Fields are where the business process gets written down

Default fields are name and email. Custom Fields hold the details a particular business needs. They are usually collected on the intake form, and each answer is stored on that Target.

- **Start with Target Custom Fields.** For most businesses they are the right first choice, because they work whether the Target is a Company or an individual. A sole proprietor with no company yet still fits the same form.
- **Company and Contact Custom Fields are the advanced case**, used when data must be separated. Company Private is seen only by the Primary Contact. Company Public is seen by any contact of the Company.
- **Show the data back.** Answers can appear on the client's Dashboard, read-only or editable by the client, which saves staff time.
- **Reuse the data.** Dynamic Data Placeholders put any saved value into emails, pages, and documents, filled with each Target's own values.
- **A blank value prints nothing.** Write each sentence so it still reads correctly when the value is missing.
- **Limit fields by Circle.** Six kinds of client with thirty fields each would crowd every profile. Set field visibility by Circle so each profile shows only the fields for that Target's Circles.

See [Dynamic Data](dynamic-data.md).

## 13. The order an architect works in

1. **Who is the Target, and which door?** Company, individual, or either. Which Entry Point.
2. **What are they here for?** One Type Circle per service, each with a synced Marketing Audience.
3. **What are the steps?** Name them in the business's own words. One Step Circle per step.
4. **What happens at each transition?** One event owns each move: remove the old Step Circle, add the next, and fire any direct grants at the same moment.
5. **What do they see at each step?** Dashboard, menu, pages, and folders, built per Circle before anyone arrives.
6. **Where does the Role change?** Proposal approval makes a Client. Invoices and Projects come after.
7. **What data is needed, and where is it reused?** Target Custom Fields at intake, placeholders afterwards, fields limited by Circle.
8. **What can be left out?** Remove every gate and approval the business did not ask for.

## 14. Two versions of every design

The architect keeps two versions. The full build names every Circle, category, field, and automation. The version the owner hears uses their own business language: who comes in, what they see, what happens next. The behind-the-scenes structure is real and gets built, but explain it only if the owner asks or needs to maintain it.

For an outside agent this means: write the proposal in the owner's language, and put the build detail in a clear list of what will be set up.

## 15. Build workarounds from existing parts

Customers often reach results the product never planned by combining ordinary parts. Before saying something cannot be done, ask which existing parts could be combined.

- Is there an Automation Opportunity at the moment that matters?
- Can a Circle added and removed there act as a switch?
- Can a Custom Field hold the fact needed later?
- Can an existing Generator create the record instead of a person?

Always say when something is a workaround, and name the gap it covers, so the owner knows which parts are built in and which are assembled.

## 16. Circles are the main way to see where everyone is. A FLOW is an addition

When an owner asks "who is stuck on which step?", lead with Step Circles. A FLOW can also show progress, and a FLOW Step can offer a "Help, I'm stuck" button that messages the Coordinator or another chosen staff member. Offer that as an addition inside a step, never as a replacement for knowing where everyone is. FLOWs need the Pinnacle plan.

Extended wristband picture: a venue with several private rooms. Staff at each door know nobody's name. They only look for wristbands. A person can wear one, several, or a combination, and combinations are where creative designs come from.

## 17. Write placeholders in the real format, and name the field you create

A Dynamic Data Placeholder is written in double curly brackets, for example `{{FirstName}}`. Do not show square brackets.

When your design creates a Custom Field, give the field's exact name and its exact placeholder. Form it from the field name: keep the letters and digits, capitalize the first letter of each word, join them with no spaces, and wrap in double curly brackets. A Target Custom Field named "Number of dependents" becomes `{{NumberOfDependents}}`. Organization, Staff, Salesperson, and Coordinator fields carry a prefix.

Never guess the placeholder for a Custom Field the owner already has unless you know its exact name. Refer to it in words and tell the owner to copy the placeholder from the field itself.

## 18. Name Circles for what they mean. Never "Active"

The platform infers nothing from a Circle's name, but "Active Client" misleads, because Active and Inactive already mean something else in SuiteDash. An Inactive client is closed down: they cannot log in and do not appear in normal work. That status has nothing to do with Circles.

Never propose a Circle named Active, Inactive, or "Active Client". Name the service (Tax Prep) or the step (Proposal Signed). If the business measures something, name the Circle for that measure, for example "Engaged Clients", and add people by automation when they reach it.

## 19. Conversion to Client is forced only on a proposal

- **On a proposal, conversion is enforced.** A proposal can become an invoice the person pays right away, and only a Client can see invoicing when logged in.
- **Everywhere else it is a choice.** A Document Generator can run automations when its document is signed, including Convert to Client. If the business wants conversion when an engagement letter is signed, that is available. Do not add it by default.

In a design with both a proposal and an engagement letter, the person is already a Client after the proposal is approved. Convert on the letter only when there is no proposal before it, or when the business asks.

## 20. A Company acts only through its Primary Contact. Say so first

A Company is not a user. A person acts for it, and that person is the Primary Contact.

- There is exactly one Primary Contact per Company at a time.
- The Primary Contact can be changed at any time.
- All communication with the Company goes to the Primary Contact, and only to that person.

Whenever a Company is the Target, or a contact changes, open with the Primary Contact: who it is, that messages go only to that person, and that it can be changed in one step with every record staying with the Company.

## Next

- [Satellite index](index.md)
- [Entry Points](entry-points.md), [Circles](circles.md), [The CRM model](crm-model.md)
- [The bridge](../bridge.md)
