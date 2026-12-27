# Automation Actions: the Automation Suite

- Purpose: Lists what a SuiteDash automation can do, grouped by area, and the habit of pairing every action that opens something with the action that closes it.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: The Automation Suite is the set of actions an automation can run: messages, CRM changes, Circle changes, timed sequences, Generators, and access grants. Many actions come in pairs, such as add and remove. Design both halves so the workflow manages itself.

## Communication

| Action | What it does |
|---|---|
| Send Email to Target | Emails the Target of the automation |
| Email Internal(s) | Emails one or more staff members |
| Email External(s) | Emails people outside the platform, such as vendors or referral partners |
| Send SMS | Sends a text message through Twilio |
| Send Portal Access Invitation Email | Invites the person to the portal |
| Fire Email Cannon(s) | Sends pre-built email templates |
| Fire Form Cannon(s) | Emails a form with a secure link the recipient can complete without logging in |
| Fire FLOW Cannon(s) | Emails a secure link to a published FLOW that can be completed without logging in |
| Webhook Notification | Sends a webhook to an outside endpoint |
| Create Note | Creates a CRM Note on the Target |

Form Cannons and FLOW Cannons need the PLUS Bundle Power-Up. Only Form Cannons and FLOW Cannons set to For use in Automations appear in firing menus. A deleted Cannon will not send, even if automations still call it.

## CRM and classification

| Action | What it does |
|---|---|
| Convert to Client | Changes a Prospect into a Client |
| Add/Remove Tags | Adds or removes Tags. Tags are labels only and should not carry function |
| Set Coordinator | Changes the Target's Coordinator |
| Set Salesperson | Changes the Target's Salesperson. Can have side effects in Exclusive Mode. See [The CRM model](crm-model.md) |
| Set Custom Field Value | Writes a value into a Custom Field, for example a new anchor date |
| Add to Circle(s) | Adds the Target to Circles |
| Remove from Circle(s) | Removes the Target from Circles |
| Add to Marketing Audience | Adds the Target to an Audience |
| Remove from Marketing Audience | Removes the Target from an Audience |

## Time, Follow-ups, and Schedules

| Action | What it does |
|---|---|
| Apply Follow-up Generator(s) | Puts a prepared sequence of calendar Follow-ups on the Target |
| Cancel Remaining Follow-ups | Cancels Follow-ups added by a Follow-up Generator |
| Add to Schedule | Starts a Schedule for the Target |
| Remove from Schedule | Stops a Schedule for the Target |

## FLOWs

FLOWs need the Pinnacle plan.

| Action | What it does |
|---|---|
| Manage On-Demand FLOWs | Assigns or unassigns On-Demand FLOWs. Direct assignment requires login, which is the private option |
| Fire FLOW Cannon(s) | Sends a no-login link to a FLOW |

## Billing and Generators

| Action | What it does |
|---|---|
| On-Demand Invoice Generator | Creates a prepared Invoice |
| Recurring Invoice Generator | Starts a recurring invoice for the Target |
| Accumulating Invoice Generator | Starts a running-tab invoice for the Target |
| On-Demand Estimate Generator | Creates a prepared Estimate |
| Manage Subscriptions | Cancels or updates subscriptions |

## Sales and documents

| Action | What it does |
|---|---|
| Dynamic Proposal Generator | Creates a Proposal and assigns it to the Target |
| Sales Room Generator | Generates a personalized Sales Room for the Contact |
| Generate Document | Merges the Target's data into a Document Generator, for contracts and agreements with eSigning |
| Deal Generator | Creates a prepared Deal for the Target |
| Create a New Deal | Creates and assigns a Deal |
| Move Deal to Stage | Moves the Deal in the Pipeline |

## Projects and files

| Action | What it does |
|---|---|
| Apply Project Generator | Creates a prepared Project. Only for Clients |
| Apply Task Template | Adds prepared Tasks to an existing Project |
| Change Project Status | Changes a Project's status, which can lead into Project Completed triggers |
| Apply Folder Generator | Creates prepared folders and files |
| Send File Request | Sends an existing File Request |

## LMS, Quizzes, Checklists, and Community

| Action | What it does |
|---|---|
| Grant LMS Product | Makes the Target an owner of an LMS Product |
| Remove LMS Product | Removes that ownership |
| Add to Quizzes / Remove from Quiz | Assigns or removes a Quiz |
| Add to Checklists / Remove from Checklist | Assigns or removes a Checklist |
| Add to Community / Space | Adds the Target to Communities or Spaces |
| Remove from Community/Space | Removes the Target from Communities or Spaces |

## A.I.

| Action | What it does |
|---|---|
| Auto-Decision | An A.I.-powered trigger that chooses which Auto-Template to run |

## Pair every open with a close

Actions come in pairs: add and remove, grant and remove, apply and cancel. A good design uses both halves. Add to a Schedule and remove when the goal is met. Grant an LMS Product and remove it when access should end. Add a Circle and remove it at the next step. Apply a Follow-up Generator and cancel the rest when the person responds.

## Not yet confirmed

- How Auto-Decision chooses a template.
- What a Sales Room contains. Do not describe its contents in a proposal until confirmed. Name it only if the owner asks for it.
- Whether some actions appear only at certain triggers.

## Next

- [Satellite index](index.md)
- [Automation Triggers](automation-triggers.md)
- [Generators](generators.md)
- [The Automation Model](automation-model.md)
