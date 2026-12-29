# Marketing, support, and team tools: which one, and when

- Purpose: Explains how to choose among campaigns, drip sequences, Communities, WORLDs, support tickets, Work Spaces, A.I. Agents, and Auto-Decision.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Drip campaigns belong in a workflow, while regular campaigns are separate marketing work. Build around Circles rather than the person. Auto-Decision fits when a person's answers, above all free text, need judgment before an Auto-Template runs.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's Architect interview, December 25 and 26, 2026. Product facts were checked against the
> production code on December 26, 2026.
>
> **How to read the labels:** *(Mike)* is his own words. *(Mike, call summary)* is the interview
> call's summary of his answer, not word for word. *(checked)* was read in the code.
> marks something not built, limited to some accounts, or unconfirmed.

## Drip campaigns belong in a workflow. Regular campaigns do not (Mike, 2026-12-26)

A regular campaign is something the business sends when it has news. Do not script it into a
workflow. A **drip campaign** can be part of the design.

Each drip step is one of two kinds: an **email** or an **automation**. Day one an email, day two an
email, day three an automation, and that step can run any automation. Plan gates and how drips
compare with Schedules: [automation-model](automation-model.md), the three time-based machines.

## Email Templates: start from the design (Mike, 2026-12-26)

It is "less about writing emails than it is designing emails." Start from a template for its layout
and design, then adapt the writing to fit it.

## Social is separate marketing work (Mike, 2026-12-25)

Every business should be using social, but a workflow design does not include it as the step before
lead capture. When asked where a post should lead, it depends on what is promoted: a webinar goes
to a Booking Form; lead generation usually goes to a Kickoff Form.

The Social Power-Up can be pre-purchased but is not released. Do not design with it.

## Reputation and the feedback form can both have a place (Mike, 2026-12-26)

Having Reputation does not mean dropping the feedback form at the end of a workflow. "That could be
a place for both, sure." Reputation needs its Power-Up. *(checked)*

## Community or Circle (Mike, 2026-12-26)

- **Community:** clients get value from **each other**. Coaching groups, courses, memberships, and
  "anything like that". Communities need their Power-Up. *(checked)*
- **Circle:** never a meeting place. Clients in the same Circle cannot communicate with each other
  or know about each other. "It's completely invisible from the client's end."

Not asked yet: one community with several private spaces or several communities, and whether a
member who stops paying should lose access at once or move to a free space. What a canceled
subscription does and does not remove: [automation-model](automation-model.md).

## Build around the wristbands, not the person (Mike, 2026-12-26)

Mike's fullest statement of why Circles matter (the full model is in [circles](circles.md)):

> "Circles are the primary, powerful primary, uh, mechanism by which we pre-create, uh, custom
> experiences for clients. [...] We use these circles like, um, permission bands, I guess, and, but
> we build around, we build around the bands, not the actual target, not the person. So we build
> all the automations around the bands [...] if the person has this band, then this, then they can
> go here. [...] Or they will be redirected or they will see this or not see this."

**Routing is done with Circles.** Based on the client's situation or their progress, an automation
adds a Circle, removes one, or does both at the right moment. Step Circles show which step of the
workflow each client is on.

## WORLDs or Circles (Mike, 2026-12-25)

*(Mike, call summary)*

- **WORLDs are about staff:** which clients, and which assets such as Document Generators, a staff
  member can see.
- **Circles are about clients only:** grouping them to shape their automations, workflows and
  portal.

**Example:** a head office and four regional offices, five WORLDs. Each region has Document
Generators with its own legal language. WORLDs keep regions from seeing each other's documents,
from choosing the wrong Generator, and from editing one that is not theirs.

**What a business says that points to WORLDs:** offices, regions or departments whose staff must
not see or use each other's clients or documents. WORLDs is a Power-Up. *(checked)* Open:
whether to connect a Circle to each WORLD, and the smallest business that should consider it.

## Support tickets: following up without a click (Mike, 2026-12-25)

The follow-up should start **by itself** when a ticket reaches its final status; no staff member
should have to click send. The built-in status is **Closed**. A business can name one of its own
Resolved.

**Not available to customers yet.** Running an Auto-Template when a ticket enters a status is
limited to SuiteDash's internal test companies. *(checked)* Until it is released, use the
staff-fired Auto-Template in [support-to-success](../chains/generic/generic-05-support-to-success.md).

**When Routing is worth it:** more than two or three support staff, "especially if there's any kind
of specialization". Route by subject, or by level: a new employee is level one and passes harder
questions to level two and up. *(Mike)*

**Which tickets should never get an automatic reply?** There is no general answer. Ask the
business.

## Task statuses, project phases and dropdown lists (Mike, 2026-12-25)

Which lists to change is decided per business. Statuses and phases do different jobs:

- **Task status:** the progress of one task.
- **Project phase:** a large part of a project, holding the tasks that belong to it. Mike's
  example: data collection, refining with the client, internal work, preparing for delivery,
  delivery. Phases tell everyone where the project is.

There is no maximum number of choices in a dropdown; a list of states has 50.

## HR and Time Off: ask when it comes up (Mike, 2026-12-25)

When the conversation touches the business's own team, ask how many staff it has and whether it
wants the HR toolkit with Time Off set up. Do not add it unasked. Time Off is plan-gated.
*(checked)*

## A.I. Agents: start with one (Mike, 2026-12-25)

One Agent is a good start. Add another for:

- **a completely different subject** it must be fluent in; or
- **different access to knowledge.** Silos separate it. A CEO's assistant is connected to a
  CEO-only Silo, and only the CEO can chat with that Agent. Every employee could have an assistant
  that reaches only what that employee should see.

## Auto-Decision: when a person's answers need judgment (Mike, 2026-12-25)

**Auto-Decision** is the automation action where A.I. chooses which Auto-Template to run.

- **Use a plain question** when one clear answer decides the path. Per-answer automations on a form
  do this with no A.I.
- **Use Auto-Decision** when the decision comes from **many answers together**, such as ten
  multiple-choice questions, and most of all when a **free-text paragraph** is among them and
  "you have no idea what they're gonna type".

**Where it runs decides what it reads** *(checked)*:

- Set up in **the form's own A.I. Agent setting**, it reads that submission's answers.
- Used as **an ordinary automation step**, it does not read the form. It reads the contact's saved
  data that the Skill includes, so save the important answers to Custom Fields and include those
  fields in the Skill.

It needs A.I. access and is plan-gated. *(checked)*

## Leave Watches out of designs for now (Mike, 2026-12-25)

"For now I would say that the architect doesn't need to know about watches at this moment." Mike
has not decided how Watches differ from automations in a design. Use automations.

## Next

- [Satellite index](index.md)
- [Circles](circles.md)
- [Automation Actions](automation-actions.md)
- [Generators background](generators-background.md)
