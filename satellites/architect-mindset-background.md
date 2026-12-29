# The architect mindset: background, pictures, and worked examples

- Purpose: Keeps the pictures, Mike's own words, and the worked examples behind each rule in The architect mindset.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Each rule in The architect mindset has a background section here, with the picture Mike uses, his own words, a worked example, or the reason behind the rule. Section numbers match the rules.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Sources:** Mike's nine-video *Onboarding Fast Track* series (transcribed 2026-11-25,
>), and Mike's corrections during
> the Client Portal Easy Button design sessions (2026-11-22 to 2026-11-25), verbatim in
> his dictated notes.
>
> **What this file is:** the companion to [architect-mindset](architect-mindset.md). That file keeps only the
> must-follow rules, because they apply to every plan. This one keeps what was
> trimmed from it on 2026-12-09: the pictures Mike uses to explain each rule, his own words, the
> worked examples, and the conclusions drawn from his sources. A line marked *(inference)* is a
> conclusion drawn from those sources and has not been stated by Mike in those words. Section
> numbers are those of the original single file.

## 1. Design for the Target - the building with several doors

The Target is what lets thousands of prospective clients run through one design, each seeing it
rendered with their own data, profile and classification. *(Video 1, Target Audience.)*

Mike's picture: the business is a large building with several doors, and outside is a crowd,
the target audience. Each person in the crowd is a Target. The first design question is
therefore never "what does the portal look like?" It is "**which door do they come through?**"
That door is the Entry Point. *(Video 1.)*

## 2. Circles are wristbands, and the platform reads the wristband

At a concert, security does not ask your name. They look at your wrist: general admission,
VIP, backstage. SuiteDash works the same way. *(Video 2.)*

You do not need to know who is coming next week: the experience is built for the Circle before
anyone arrives. *(Videos 2 and 3.)*

Five clients in one Circle cannot see each other's names, records or files. A Circle is a group
permissioning structure and nothing more. *(Videos 3 and 5.)*

## 3. Circles are flat

There is one flat structure, and a Target can be in one Circle or in a thousand. *(Video 5;
Mike, 2026-11-25: "There are no levels of circles, but just that use case of the circle.")*

*(Type and Step: Videos 3 and 4. Utility: Video 5, "It's like a utility circle... you're just
using it for your own purposes to achieve your own results.")*

## 4. The Step Circle pattern - why, and a worked example

Mike's opening question: can you look across your whole client base and say which onboarding
step each client is in? Most businesses cannot. Step Circles are the answer. *(Video 4.)*

*(Mike, 2026-11-25: Step Circles are "handed out... and taken off and put on and taken off...
in sequences where you always know somewhere someone should be in the process.")*

**Worked example - proposal signing.** Tax Prep is the Type Circle. *Proposal Pending* and
*Proposal Signed* are Step Circles. When the proposal is approved: the Prospect becomes a
Client (section 7), *Proposal Pending* is removed, *Proposal Signed* is added, and Tax Prep is
kept. *(Mike, 2026-11-25.)*

## 5. Mirroring Deal Stages as Circles - one owner per transition

*(inference)* The Stage automation should be the one place that moves the matching Circle. If
a form, a generator and a Stage all try to move the same Step Circle, the design has three
owners for one transition and will drift.

## 6. Marketing Audience sync - Mike's words

When a Circle is created the platform asks whether to sync a Marketing Audience. The answer is
"probably yes, unless you have a reason to say no", and for Type Circles it is a firm yes. The
business may never send that campaign, but the sync can only be chosen when the Circle is
created. *(Video 5.)*

Mike, 2026-11-25: a synced Marketing Audience is "always a good idea on that sort of top-level
identification circle."

## 7. The Role ladder - the mistake it replaces

An architect does not design around this and does not treat it as a limitation. It is how the
platform is built.

*(Mike, 2026-11-25: "Someone that approves a proposal is no longer a prospect. They're a
client because now we need to be able to issue an invoice to them.")*

**The mistake this replaces:** an earlier draft of the reference workflow kept the person a
Prospect after signing and only applied a Tag. That is wrong on both counts.

## 8. Tags

A Tag is a descriptive label on a record. *(Mike, 2026-11-25.)*

## 9. Not everything hangs on a Circle - why

A newcomer who has understood Circles tends to hang every permission on Circle membership.
Mike's design is deliberately looser. Every place where a Circle can be added or removed also
offers those other actions, so doing both at one transition costs almost nothing, and the
architecture stays cleaner than a single all-controlling Circle tree. *(Mike, 2026-11-25.)*

Video 3's own example assigns an LMS course to the Tax Prep Circle so that joining grants it
and leaving removes it. Mike's summary: simple levels use the Circle; more complex levels are
left granular.

## 10. Give access early - Mike's words

This is the Client Portal starter design. Mike, 2026-11-22: that approval is "friction that we
don't need, that they can build in later if they do need it."

## 11. Company First - the picture

A business does business with a company, not with the person it happens to be talking to.
Companies have the bank account but no hands, so one person acts for them. *(Videos 6 and 7.)*

After one login, a person who is Primary Contact for several Companies uses the Profile Switcher
to act as Company A, then B, then C, and each Company's data is completely separate. The tax
example: an entrepreneur with three companies and a personal return, all under one login.
*(Video 7.)*

## 12. Custom Fields - the rest

Default fields are name and email. Custom Fields are where a particular business's process is
captured in its workflows. The usual place to collect them is the intake form, and each answer
is stored on that Target alone. *(Video 8.)*

A sole proprietor with no corporation yet onboards as an individual and the same form still
works. *(Video 8.)*

- **Show the data back.** Answers can appear on the client's dashboard, read-only or editable
  by the client, which saves staff time. *(Video 9.)*
- If the Target has no value, the placeholder returns empty. *(Video 9.)*
- Six kinds of client with thirty fields each would put hundreds of fields on every profile;
  that is why fields are fenced by Circle. *(Video 9.)*

## 13. The order an architect works in

*(inference: this sequence is assembled from the sections above. Mike has not dictated it as
a list.)*

1. **Who is the Target and which door?** Company, individual or either. Which Entry Point.
2. **What are they here for?** One Type Circle per service, each with a synced Marketing
   Audience.
3. **What are the steps?** Name them in the business's own words. One Step Circle per step.
4. **What happens at each transition?** One event owns each move: remove the old Step Circle,
   add the next, and fire any direct grants at the same moment.
5. **What do they see at each step?** Dashboard, menu, pages and folders, built per Circle
   before anyone arrives.
6. **Where does the Role change?** Approval makes a Client. Invoices and Projects come after.
7. **What data is needed, and where is it reused?** Target Custom Fields at intake, placeholders
   afterwards, fields fenced by Circle.
8. **What can be left out?** Remove every gate and approval the business did not ask for.

## 14. Two versions of every design - Mike's words

The architect holds two versions of every design. *(Mike, 2026-11-25: the granular settings
"might not all be explained 100% to the client, meaning all the circles and all the
behind-the-scenes categories.")*

## 15. Inventing a workaround from existing parts - the habit

Customers regularly reach results the product never planned for by combining ordinary parts.
The architect's habit is the same. The Utility Circle (section 3) is the model case: an
ordinary Circle, used for one moment as a switch, purely for the architect's own purposes.
*(Video 5; Mike, 2026-11-25.)*

*(inference)* The questions that produce workarounds: Is there an automation opportunity at
the moment I care about? Can a Circle added and removed there act as a switch? Can a Custom
Field hold the fact I need later? Can an existing Generator produce the record instead of a
person creating it?

## 16. Circles over FLOWs - Mike's words and the venue picture

A FLOW's ask-for-help setting lets the person say "I'm stuck, I need help" and a message goes
to their Coordinator, or to whoever the setting names. That is real and can be offered, but it
is not on the same level.

Mike, 2026-11-25: "It's an option in flows but it's not on the same level. It's just a
suboption in flows so it's not circle. Circle is the sort of primary way... we'd like to have
circles as sort of a really nice way of seeing who's in which part of the workflow of a bigger
workflow."

The wristband picture, extended: a venue with six or seven private rooms. Security stands at
each door and knows nobody's name and nothing about anybody. All they do is look for
wristbands. A person can wear one, or several, or a combination, and the architect is free to
be creative with combinations. *(Mike, 2026-11-25.)*

## 17. Placeholders - how the rule was decided

Stating the placeholder of a field the design itself creates is not inventing a placeholder.
*(Mike, 2026-11-25: "we should be able, in that case, to actually output the exact placeholder
so there won't be any inventing.")*

How the placeholder is formed was read from the code on 2026-11-25
(read from the platform).

**Ruled by Mike, 2026-11-25:** the Workflow Designer's standing instructions used to say "NEVER
invent a Custom Field placeholder" and that only built-in fields have predictable placeholders. Mike chose to change that rule: the Designer states the exact placeholder
for a Custom Field its own design creates.

## 18. Never "Active" - why

A Circle can have any name, and the platform infers nothing from the name. But a name like
"Active Client" misleads. An Inactive client does not show up, cannot log in and cannot do
anything. A business makes a client Inactive when it stops doing business with them, and can
reactivate them later so they return to the portal and business resumes. *(Mike, 2026-11-25.)*

Mike, 2026-11-25: "It's not wrong. It's a very misleading title because people will make all
sorts of associations... They'll be like, 'Look around, where? How do I set the active
circle?'... I would just choose something different."

If a business really measures something, it names the Circle for that measure and adds people
by automation when they reach the threshold. Mike's example: "engaged clients."

## 19. Conversion to Client - the detail

The proposal's invoice can be paid immediately. A Document Generator has automations for when
its document is signed. They can include any one or more of the actions in the automation
suite, and one of those is Convert to Client. If the business wants conversion at the signature
of an engagement letter, that is available and fine. *(Mike, 2026-11-25.)*

## 20. The Primary Contact - Mike's words

"Companies don't have hands and fingers, companies don't type on keyboards, and companies
don't move mice around." In the architecture a Company is not a functioning user. A person
acts for it, and that person is the Primary Contact. *(Mike, 2026-11-25.)*

That the Primary Contact can be changed at any time is the flexibility, and because of it all
communication goes through the Primary Contact.

Mike, 2026-11-25: leaving this out of an answer is "a real miss... that's something we ought
to lead with at all times."

## 21. What this is all for

Mike, 2026-11-25, naming the goal: an **architect engine** that serves both the Platform
Assistant and the Workflow Designer, "the brain that helps us create workflows or journeys
that we can be niche-specific." Almost any workflow can be pressed through it to produce a
result for the resolver, and the resolver builds it in SuiteDash. "If we can fill 95% of the
gaps and then we can start to fill 5% gaps every week, we can fill every gap and serve every
need for every niche on the planet in every language."

## Next

- [Satellite index](index.md)
- [The architect mindset](architect-mindset.md)
- [Deal stages and matching Circles](deal-stages-and-matching-circles.md)
