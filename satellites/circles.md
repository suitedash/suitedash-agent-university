# Circles: the permissioning model behind the experience

- Purpose: Explains what SuiteDash Circles are, who can be in them, the Type, Step, and Utility uses, and everything Circles control.
- Last updated: Monday, December 28, 2026 (Eastern)

TL;DR: Circles are SuiteDash's group permissioning structure. Build the experience around Circles before anyone arrives, then move people in and out of Circles as they move through the workflow. Use Type Circles for what a client is here for and Step Circles for where they are now. Only Prospects and Clients can be in Circles.

## What a Circle is

Circles pass permissions and access to everyone inside them. They are the main way to categorize CRM Targets and shape their experience. Roles (Lead, Prospect, Client) are one way to categorize. Circles are the other, and far more flexible, way.

Thinking of Circles as "just segmentation" uses a small part of the feature. The real power is building a complete experience around a Circle instead of around one Contact, and then granting or removing that whole experience with one action.

## Membership rules

- **Only Prospects and Clients can be in Circles.** Leads cannot, so do not design Circle-based experiences for Leads.
- **Companies and Contacts** can both be Circle members.
- **A Target can be in many Circles at once.** Each Circle adds its own access.
- **New portals come with "All Clients" and "All Prospects".** Reference them. Never recreate them.
- **Members cannot see each other.** People in the same Circle cannot message or chat each other and do not know the others exist. A Circle is a permission container, not a community.
- **Changes are instant.** Remove someone from a Circle and a Shared Folder they could see disappears completely.

## The wristband picture

Security at a concert looks at your wristband, not your name. At login, the platform checks which Circles the Target is in and shows the experience designed for those Circles.

Circles answer three questions: where the person can go (pages, Dashboards, portal areas), what they can see (content, down to single rows on a page), and what they can do (menu items and actions).

## Three uses of one flat structure

Circles have no levels. Type, Step, and Utility describe how a Circle is used.

**Type Circles** say what kind of client this is, for example Payroll, Tax Prep, or Wealth Management. The same client may be in all three. Type Circles route people into the right workflow and experience.

**Step Circles** say where the Target is now. For a ten-step payroll process, create "Payroll Step 1", "Payroll Step 2", and so on. At each transition, automations remove the previous Step Circle and add the next. The experience follows the position, and staff can see where everyone is.

**Utility Circles** are one-time flags. The Target is placed in the Circle for a moment so something can happen, then removed.

For position, say "step". "Stage" is reserved for Deal Pipeline Stages and "Phase" for Project Phases.

## The staff board

Build a staff Dashboard with one **CRM Filter Block** per Step Circle. Each block lists only the Targets in that step, so staff see a live board of every client's position and can click through to message or follow up. No manual tracking.

## Synced Marketing Audiences

Whenever a design creates a Type Circle, recommend a Circle-synced Marketing Audience for it by default. It costs nothing, follows membership automatically, and can only be chosen when the Circle is created. Skip it only if the owner is certain the Circle will never be messaged, or for Step and Utility Circles, which mark mechanism rather than a group to write to.

A standalone Audience is different. It is its own list of Subscribers, who need not be in the CRM, and it needs a Subscriber Form so people can join. See [Entry Points](entry-points.md).

## Build in advance

Experiences are designed around Circles before any specific person exists. The workflow then moves Targets in and out of Circles, and the designed experience follows. Think in Circle transitions, not per-person settings.

## How membership changes

By hand: drag Contacts into a Circle, use bulk assign or unassign (remember to click Update), use the Contact's Dashboard, or import a CSV with Circles. A Kickoff Form can place incoming Targets into one or several Circles at entry.

By automation: Add to Circle(s) and Remove from Circle(s) are available at Automation Opportunities across the platform.

## What Circles control

- **Dashboards.** Assigned by Circle, which outranks Role assignment. See [Portal Content](portal-content.md).
- **Rows, columns, and blocks** inside Dashboards, Portal Pages, Proposals, and Documents.
- **Portal Pages and Start Pages.** Access to whole pages, and the page shown first at login.
- **Landing Pages.** Private blocks on public pages, shown only to logged-in visitors in the right Circle.
- **Menu items.** Shown or hidden by Circle, with show and hide rules. See [Custom Menus](custom-menus.md).
- **Shared Folders.** Access granted by Circle.
- **Custom Fields.** A field linked to a category that is linked to a Circle appears only for members of that Circle.
- **Bulk invoicing.** Assign a Circle to an Invoice and every member gets their own Invoice.
- **Appointments, messaging, and marketing.** Which can be booked, who can be messaged, and what marketing is received.
- **CRM list filtering.** Filter Contacts by one or more Circles.
- **Generators.** Content inside generated Proposals and Documents, and Recurring Invoice Generators that bill a whole Circle.

## Circles shape content inside Proposals and Documents

The content editor has access controls on Rows, Columns, and Blocks, wherever the editor is used. Each one shows or hides that part based on Circle membership. So one Proposal can hold content for several Circles.

A Generator runs for one Target. It reads that Target's Circles and builds the output with only the content those Circles should get. The result is a document built for that Target, not one document with locked parts. This is how one Proposal Generator can present different tiers to different kinds of client.

## Deal Stages as Circles

If the business uses Deals, give each Pipeline Stage a Circle with the same name, and let the Stage's enter and leave automations move the Circle. See [The architect mindset](architect-mindset.md), section 5.

## Naming

Name Type Circles for the service and Step Circles in the "X Step N" style. Never name a Circle Active, Inactive, or "Active Client". See [The architect mindset](architect-mindset.md), section 18.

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
