# Circles: the permissioning model behind the experience

- Purpose: Explains what SuiteDash Circles are, who can be in them, the Type, Step, and Utility uses, and everything Circles control.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Circles are SuiteDash's group permissioning structure. Build the experience around Circles before anyone arrives, then move people in and out of Circles as they move through the workflow. Use Type Circles for what a client is here for and Step Circles for where they are now. Only Prospects and Clients can be in Circles.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Sources:** Mike's First Principles training transcript (Circles section), Taylor's
> SuiteDash Academy Circles video, and Mike's usage-doctrine addition - all dumped
> 2026-08-13. Mike identified Circles as **the biggest miss** in the current Workflow
> Designer guidance. This satellite is the keystone of the architect library.
>
> **Status:** Concept + doctrine complete. Touchpoint list deepens with each dump.

## What a Circle IS

**Circles are SuiteDash's dynamic group permissioning structure** (official phrasing).
They pass permissions and access to anyone inside the Circle - and they are **the
primary way to categorize CRM Targets** and control their experience. Roles
(Lead/Prospect/Client) are one way of categorizing; Circles are the other, far more
powerful way. Taylor's framing: thinking of Circles as "just segmentation" is using
10% of the feature - the real power is **pre-creating a cohesive experience around a
Circle instead of around an individual Contact**, then granting or revoking that
entire experience in ONE action (add/remove).

## Membership rules (hard facts)

- **Only Prospects and Clients can be members of Circles.** Leads CANNOT. (Design-
  critical: Circle-based experiences cannot be designed for Leads.)
- **Both Companies and Contacts** can be Circle members.
- **A Target can be in many Circles simultaneously** - 4, 6, 100, doesn't matter.
  Each Circle independently carries its own implications. Permissions are additive.
  Using multiple Circles per Target to control various access points (incl. Menu
  visibility) is **a very powerful strategy** (Taylor, explicit).
- **Fresh portals ship with two default Circles: "All Clients" and "All Prospects"** - 
  never recreate those.
- **Isolation myths dispelled (Taylor):** members of the same Circle CANNOT message
  or chat each other; members **don't know other members exist** - Circle membership
  is invisible sideways. Circles are permission containers, not groups/communities.
- **Changes are instantaneous:** remove a Target from a Circle and a Shared Folder
  they could see doesn't just lock - **it disappears entirely; they never knew it
  existed.**

## The wristband analogy (canonical teaching tool)

A concert wristband: nosebleed-GA red vs. VIP gold. Security doesn't ask your name - 
they look at your wrist. **The platform never asks "who is this person?" - it asks
"which wristbands are they wearing?"** When a Target logs in, the platform checks
their Circle affiliations and presents the experience designed for those Circles.

## The three questions Circles answer

1. **Where they can GO** - which Pages, Dashboards, Portal areas
2. **What they can SEE** - which content (down to individual rows inside a Portal Page)
3. **What they can DO** - which Menu Items they can click, which actions are available

## THE TWO CAPACITIES (Mike's usage doctrine, 2026-08-13) - the core of workflow design

Circles serve **two distinct capacities** in workflow design, and every good workflow
uses both:

### Capacity 1 - TYPE Circles (classification & routing)

Circles that say **what kind of client this is**. Accountant example (Mike): a
**Payroll** Circle, a **Tax Prep** Circle, a **Wealth Management** Circle - *the same
client may be in all three*. Type Circles route Targets into the right workflow and
the right experience (each type gets its own Dashboard, Pages, Menus, Generators).

### Capacity 2 - STEP Circles (workflow position tracking)

Circles that say **where in the workflow this Target currently sits**. With 10 steps
in a payroll workflow, you create **"Payroll Step 1", "Payroll Step 2", "Payroll Step
3"**… At each Automation Opportunity, Automations remove the previous step Circle and
add the next - **constantly changing the wristband as they move**. Two payoffs:
- **Experience follows position:** Menus, Dashboards, Start Pages reconfigure per step.
- **Internal tracking - the pipeline-dashboard pattern:** build a staff Dashboard
  with a **CRM Filter Block** per step Circle (10 blocks = 10 steps). Each block shows
  only the Targets in that step → a **live board of every client's position**, with
  click-through to message, follow up, or tend to them. Staff workflow management
  with zero manual tracking.

### A third use - UTILITY Circles, and "Circles are flat" (Mike, 2026-11-25)

TYPE and STEP are **uses of one flat structure, not kinds of Circle**. There are no levels of
Circles. Mike, 2026-11-25: "There are no levels of circles, but just that use case of the
circle." A TYPE Circle is also called a **service Circle** (Tax Prep, Payroll).

A third common use is the **Utility Circle**: a one-time permission flag. The Target is put in
the Circle for one moment so something can happen, then removed. (Onboarding Fast Track,
video 5: "It's like a utility circle... you're just using it for your own purposes to achieve
your own results.")

**Not everything hangs on a Circle.** Some access is tied to Circles; other access (an LMS
course is the usual example) is granted or revoked by its own automation action at the same
transition, because every place that can add or remove a Circle also offers those actions.
Simple levels use the Circle; more complex levels stay granular. **Tags never do this job:**
a Tag is a descriptive label and never carries functionality. Full reasoning: [architect-mindset](architect-mindset.md); the
proposal-signing example: [architect-mindset-background](architect-mindset-background.md).

### Sync a Marketing Audience to every TYPE Circle (Mike, 2026-09-10)

**Whenever the design creates a TYPE Circle, also recommend a Circle-synced Marketing
Audience for it - by default, as best practice, and without being asked.**

Mike's reasoning: you cannot know in advance that you will never want to email that
group. A situation comes up where you need to, and if the Audience was not synced at
creation time you are back-filling it under pressure. **There is no downside to
creating a synced Audience when you create the Circle** - it costs nothing, it stays
in step with membership automatically, and it is there the day it is wanted.

**The two exceptions, and they are the only two:**

1. The customer knows with certainty that this Circle will never be used for
   messaging.
2. It is a **utilitarian** Circle - a STEP Circle, or anything else whose job is
   mechanism rather than identity. "Onboarding Step 3" is a position marker, not an
   audience of people you would ever write to as a group.

So the rule follows the two capacities above exactly: **TYPE Circles get a synced
Audience; STEP Circles do not.**

**Contrast with a STANDALONE Audience** - one that is its own list rather than synced
from a Circle. That is a different thing, holds Subscribers who need not be in the CRM
at all ([crm-model](crm-model.md)), and needs a **Subscriber Form** to fill it. See
[entry-points](entry-points.md) rule 2: the Subscriber Form is never an entry point and never appears
in a workflow, but it may be named in the needs list so a standalone Audience is not
built with no way to join it.

### Terminology caution (Mike, explicit)

Avoid the words **"step," "stage," and "phase"** as general platform vocabulary - 
**Stage** = Deal Pipeline Stage and **Phase** = Project Phase (both reserved).
**"Step" is the safest** generic term (as in "Automation step"); **"node"** works in
graph-engineering terminology. When naming step Circles, "Payroll Step 1" style is
the model. (This answers the earlier Circle-naming-convention open question.)

## The pre-creation principle (why Circles are THE workflow design primitive)

Mike: *"They allow you to pre-create experiences based around the Circle or Circles
only. You don't need to know who the person is that's going to come through next week
or 5 weeks from now or 8 weeks from now through your workflow. You just build around
the Circles and then you add these people to the proper Circles on their way in, and
they will get the experience that's designed for the Circles they were added to."*

You design experiences around Circles *before any specific Target exists* - then the
workflow moves Targets in and out of Circles and the designed experience follows
automatically. **The workflow designer thinks in Circle transitions, not per-person
configurations.**

## Circles in motion (membership mechanics)

**Manual paths (Taylor):** drag & drop Contacts into a Circle from the Circle page;
**bulk Assign/Unassign** button (then scroll down and click **Update** - classic
gotcha); the Contact's Dashboard dropdown; **CSV import with the Circles list**;
**Kickoff Form assignment - incoming Targets land in designated Circle(s) at entry,
and you can assign MULTIPLE Circles right at the form.**
**Automation paths:** Add to Circle(s) / Remove from Circle(s) actions ride **every
Automation Opportunity** - Circle changes are available at every trigger in the
platform (72-trigger inventory, [automation-triggers](automation-triggers.md)).

## Known touchpoints (where Circles control things)

- **Dashboards** - assign Dashboards by Circle (medium priority, between individual
  and Role assignment; [portal-content](portal-content.md))
- **Rows/blocks inside Dashboards & Portal Pages** - show/hide *specific rows* by a
  second Circle, segmenting viewers within a single page (Content Block Editor)
- **Portal Pages** - permission to entire Portal Pages (unlimited pages per Target).
  Taylor: Portal Pages + Circles = "peanut butter and chocolate" - the most common
  use case is the Circle-assigned **Start Page** (first thing seen at login)
- **Start Pages** - Circle-tied Start Page overrides the post-login Dashboard
  (interstitial pattern)
- **Landing Pages** - private blocks/rows on public pages, visible only to
  authenticated visitors in the right Circle (teaser/conversion pattern)
- **Menu Items & Submenu Items** - shown/hidden by Circle affiliation, with **two-step
  logic**: SHOW to a broad Circle group, HIDE an exclusion Circle subset
  ([custom-menus](custom-menus.md)). Example (Taylor): only certain Circles see Billing info.
  Exceptions: LMS "Learn" menu (follows LMS Product assignment), Support menu
  (module settings), dynamic "My Pages" menu (follows Portal Page access)
- **Shared Folders** - grant access; removal = the Folder vanishes completely
- **Custom Fields (via Custom Field Categories)** - link a Custom Field to a
  Category, link that Category to a Circle: **the field only appears on the Contact's
  Dashboard when they're IN the linked Circle.** Declutters dashboards - fields
  appear/disappear with the wristband. (Taylor's "land the plane" mechanism.)
- **Bulk Invoicing** - assign a Circle when creating an Invoice → the platform
  generates an **individual Invoice for every member** (100 clients, one save)
- **Appointments** - limit which Appointments can be booked
- **Messaging** - limit who the person can message
- **Marketing** - control what marketing they receive
- **CRM List View filtering** - filter the Contacts list by Circle(s) (multiple at once)
- **Generators** - Circle-based visibility controls tiered content in
  Proposals/Documents (see the resolution below for the mechanism); Recurring Invoice
  Generators bill whole Circles per cycle
- **CRM Filter Block** - Dashboard blocks filtered by Circle (the pipeline-
  dashboard pattern, above)
- **Staff-side analog: Teams** - the Staff-side equivalent of Circles
- Not yet confirmed: Community Spaces, Deal Pipeline visibility

## Circles vary CONTENT inside Generator output, not just access (confirmed 2026-09-07)

**THEY DO.**

**The mechanism, from Mike.** SuiteDash's content Block editor carries access controls at three
levels - **Row**, **Column**, and **Block** - and they exist *everywhere the editor is used*,
which is essentially everywhere in the platform. Each control shows or hides that Row, Column
or Block, and everything inside it, based on **Circle affiliation**.

So a single Proposal can hold several versions of itself: content for one Circle, different
content for another, in one document.

**How a Generator resolves it.** A Generator fires against **one Target**. It takes that
Target's metadata - Circle affiliations included - and completes the generation cycle with it,
emitting only the content that Target's Circles are entitled to. The result is not one document
with parts locked; it is a document that was **built** for those Circles.

The distinction matters: Circles do not only control access. They decide which Rows, Columns and Blocks are *composed into* the output at generation time.

The niche chains that teach Circle-tiered Proposals (web design agency, interior design, fitness and wellness, IT and managed services, marketing agency) rely on this.

## Not yet confirmed

- Whether Company and Contact Circle memberships are fully independent, and how a Company-Circle experience appears to a Primary Contact logged in as the Company.
- Whether Circle membership can itself start an automation.
- Practical limits on how many Circles an account should have.

## Next

- [Satellite index](index.md)
- [Circle, Tag, or Custom Field](circle-tag-or-custom-field.md)
- [The architect mindset](architect-mindset.md)
- [Portal Content](portal-content.md)
- [Custom Menus](custom-menus.md)
