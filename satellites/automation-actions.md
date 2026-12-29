# Automation Actions: the Automation Suite

- Purpose: Lists what a SuiteDash automation can do, grouped by area, and the habit of pairing every action that opens something with the action that closes it.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: The Automation Suite is the set of actions an automation can run: messages, CRM changes, Circle changes, timed sequences, Generators, and access grants. Many actions come in pairs, such as add and remove. Design both halves so the workflow manages itself.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Screenshot of the live "Configure Automations" modal, dumped by Mike 2026-08-13 - 49 actions, verbatim UI names
> and subtitles. Mike's guidance: the actions are largely self-explanatory; the help
> documentation was used to flesh out detail afterward.
>
> **Status:** Complete inventory captured (49 actions). Companion:
> [automation-triggers](automation-triggers.md) (when things fire), [automation-model](automation-model.md) (the machinery).

## Communication

| Action | UI subtitle | Notes |
|---|---|---|
| **Send Email to Target** | Send to the "Target" of the Automation | The canonical Target-facing email |
| **Email Internal(s)** | Send to one or more Internals | Staff-side alerts (sometimes called "Email to Staff") |
| **Email External(s)** | Send to one or more Externals | People OUTSIDE the platform - vendors, partners, referrals |
| **Send SMS** | Send text message via Twilio | |
| **Send Portal Access Invitation Email** | Invite user to access Portal | The Portal invite - key onboarding step |
| **Fire Email Cannon(s)** | Trigger Email Cannon(s) to fire | Pre-built Email Templates fired on demand |
| **Fire Form Cannon(s)** | Trigger Form Cannon(s) to fire | Deliver a Form to the Target automatically. 2026-08-30: email + secure no-login link per recipient (data auto-associates to their profile); PLUS Bundle Power-Up; Immediate One-Time Send vs. For use in Automations (only the latter appears in firing menus); expiry/password/completion-notification settings; a deleted Cannon will NOT send even if already wired into automations (a derived KB summary, Jan 2026 - secondary) |
| **Fire FLOW Cannon(s)** | Trigger FLOW Cannon(s) to fire | Resolved 2026-08-30 (help doc 632): email carrying a secure "Magic Login" link to a PUBLISHED FLOW - the recipient completes the full multi-step FLOW WITHOUT logging in; data auto-associates via per-recipient coded links. PLUS Bundle Power-Up; two send modes (only "For use in Automations" Cannons appear here); expiry/password/notification settings; every firing logs Live Stream + notification + audit trail. Multiple selectable. Full capture in [automation-model](automation-model.md) FLOW section |
| **Webhook Notification** | Fire a webhook to your endpoint | Outbound integration escape hatch |
| **Create Note** | Create a CRM Note for the Target | |

## CRM & Classification

| Action | UI subtitle | Notes |
|---|---|---|
| **Convert to Client** | Change Prospect into Client | The Role transition - pairs with the no-Projects-for-Prospects gate |
| **Add/Remove Tags** | Add/Remove Tag(s) to the Target | |
| **Set Coordinator** | Change Target's Coordinator | The required point-of-contact field ([crm-model](crm-model.md)) |
| **Set Salesperson** | Change Target's Salesperson | NEW - a second staff-assignment field |
| **Set Custom Field Value** | Set new value for Custom Field(s) | Writes data - e.g., stamping the Based-on Date field |
| **Add to Circle(s)** | Change Circle Affiliation(s) | THE wristband action ([circles](circles.md)) |
| **Remove from Circle(s)** | Change Circle Affiliation(s) | |
| **Add to Marketing Audience** | Change Marketing Audience(s) | |
| **Remove from Marketing Audience** | Change Marketing Audience(s) | |

## Time, Follow-Ups & Schedules

| Action | UI subtitle | Notes |
|---|---|---|
| **Apply Follow-Up Generator(s)** | Auto-schedule one or more Follow-Ups | Fleshed out 2026-08-30 (help doc 91): a Follow-up Generator (= the renamed **Event Generator**, docs 538/67) is a pre-configured SEQUENCE of calendar Follow-ups (email them after 4d, call after 10d…) stamped onto the Calendar at fire time. Based-On Date: Generation Day / Date Custom Field / Specific Date / **Dynamic Date** (appointment booked); each Follow-up is Relative-Dated in days/weeks, time-of-day can use the Target's Time Zone, and each carries its own completion Automations (trigger #41). Full capture in [automation-model](automation-model.md) Generators section |
| **Cancel Remaining Follow-Ups** | Follow-Ups added by Follow-Up Generator | The completion-cancels half of the reminder pattern |
| **Add to Schedule** | Assign Target to Schedule | Enters a Scheduled Automation sequence ([automation-model](automation-model.md)) |
| **Remove from Schedule** | Remove from Schedule | The self-managing escape hatch |

## FLOWs

| Action | UI subtitle | Notes |
|---|---|---|
| **Manage On-Demand FLOWs** | Available for On-Demand FLOWs | Directly assign/unassign On-Demand FLOWs. 2026-08-30 (help doc 632): direct assignment FORCES LOGIN to access the FLOW - the privacy-secure alternative to a FLOW Cannon's "Magic Login" link |
| **Fire FLOW Cannon(s)** | (see Communication) | FLOW delivery mechanism - no-login secure-link email (632) |

## Billing & Generators (money)

| Action | UI subtitle | Notes |
|---|---|---|
| **On-Demand Invoice Generator** | Auto-create a pre-configured Invoice | |
| **Recurring Invoice Generator** | Trigger Generator & Assign to Target | |
| **Accumulating Invoice Generator** | Trigger Generator & Assign to Target | Confirms the three Invoice Generator types |
| **OD Estimate Generator** | Auto-create a pre-configured Estimate | On-Demand Estimate |
| **Manage Subscriptions** | Cancel/Update Subscriptions | Programmatic subscription control |

## Sales & Documents

| Action | UI subtitle | Notes |
|---|---|---|
| **Dynamic Proposal Generator** | Create Proposal & Assign to Target | **Official UI name is "Dynamic Proposal Generator"** - feeds the Proposal Templates terminology question ([automation-triggers](automation-triggers.md) open Q1) |
| **Sales Room Generator** | Generate a personalized Sales Room for the target Contact | Explained by Mike 2026-12-25: an unlisted micro-site for one Contact, reached by a coded link, kept current through a sale that takes several conversations (a proposal, by contrast, stays frozen). This action only creates the room; no action edits one afterward. Running it again keeps the existing room. Keep a room current with Set Custom Field Value and placeholders on its pages. Full guidance: [billing-and-sales-tools](billing-and-sales-tools.md). Not article 525, the LMS Sales Funnel Builder |
| **Generate Document** | Merge Data + Document Generator | Contracts/agreements with merged Target data + eSigning |
| **Deal Generator** | Trigger Generator & Assign to Target | |
| **Create a New Deal** | Create & Assign a Deal to the Target | |
| **Move Deal to Stage** | Change Deal position in Funnel | Pairs with the move-in/move-out Stage triggers |

## Projects & Files

| Action | UI subtitle | Notes |
|---|---|---|
| **Apply Project Generator** | Auto-create a pre-configured Project | The factory fires ([generators](generators.md)) |
| **Apply Task Template** | Assign pre-configured Tasks to a Project | Standalone - Tasks into an EXISTING Project, not just at generation |
| **Change Project Status** | Change the status of a Project | Can e.g. auto-complete Projects (chaining into Project Completed triggers) |
| **Apply Folder Generator** | Apply pre-configured folders/files | |
| **Send File Request** | Trigger an existing File Request | |

## LMS, Quizzes, Checklists & Community

| Action | UI subtitle | Notes |
|---|---|---|
| **Grant LMS Product** | Set Target as Owner of LMS Product | |
| **Remove LMS Product** | Remove as Owner of LMS Product | |
| **Add to Quizzes** | Assign Target to Quiz | Quizzes as automation-assignable assets |
| **Remove from Quiz** | Remove Target from Quiz | |
| **Add to Checklists** | Assign Target to Checklist | |
| **Remove from Checklist** | Remove Target from Checklist | |
| **Add to Community / Space** | Add Target to Communities/Spaces | confirms Community automation path |
| **Remove from Community/Space** | Remove Target from Communities/Spaces | |

## A.I.

| Action | UI subtitle | Notes |
|---|---|---|
| **Auto-Decision** | A.I. Powered Auto-Template Trigger | Explained by Mike 2026-12-25: A.I. weighs many answers together, above all when a free-text paragraph is among them, and picks the Auto-Template to run. One clear answer needs no A.I.: use per-answer form automations. It reads a form's answers only when set up in that form's own A.I. Agent setting; as an ordinary automation step it reads the contact's saved data (checked in the code 2026-12-26). Full guidance: [marketing-support-and-team-tools](marketing-support-and-team-tools.md) |

## Not yet confirmed

- Whether some actions appear only at certain triggers.

## Next

- [Satellite index](index.md)
- [Automation Triggers](automation-triggers.md)
- [Generators](generators.md)
- [The Automation Model](automation-model.md)
