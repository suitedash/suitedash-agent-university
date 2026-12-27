# The Automation Model: how SuiteDash workflows run

- Purpose: Explains the machinery that runs SuiteDash workflows: Automation Opportunities, the Target variable, timing with Based-On Dates, Auto-Templates, Schedules, and FLOWs.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: An Automation Opportunity is any event the platform can detect, and automations attached to it run when it happens. Everything is configured except who the Target is, so one setup runs for everyone. Timing hangs off a Based-On Date with Relative Dates before or after it. Auto-Templates package automations, Schedules time them, and FLOWs guide a person through steps.

## Why automation works well in SuiteDash

SuiteDash keeps the data, the features, and the trigger points in one platform. An action in one toolkit, by a staff member or a client, can start actions or data changes in another toolkit, with no integration in between.

## Automation Opportunities and the Target variable

An **Automation Opportunity** is any event that can start automations: a completion, a payment, a signature, a click, a status change. The automations run when the event is completed, by the Target or marked complete by staff. The full list is in [Automation Triggers](automation-triggers.md).

**The Target is the only variable.** Every automation is fully configured except who the Target is. One configuration runs for hundreds of Targets, the same way each time, filled with each Target's own data.

Picture the workflow as a road and the Automation Opportunities as markers. Each car is a Target. As each car passes a marker, the automations fire with that car's data. Target A's proposal carries Target A's name.

This is the same idea as Circles and dynamic content: configure everything except who, and the platform supplies the who.

## Based-On Dates and Relative Dates

**A Based-On Date is the anchor. Relative Dates sit before or after it.** Use these two terms for every timing mechanism: Schedules, Trigger Logic date conditions, Task Template due dates, and drip sends. Do not use "Calculated Dates".

- A drip campaign is the simple case: signup is the Based-On Date, and sends at 7, 10, and 14 days after are Relative Dates.
- The Based-On Date can be in the future, and Relative Dates can be negative. For a wedding on June 15, reminders and staff tasks before the day use negative Relative Dates, and follow-ups after use positive ones.
- Build the before-and-after pattern once and place it on any Based-On Date.

Based-On Date sources:

1. **The date of generation**, when the automation runs. Negative offsets make no sense here.
2. **A Custom Field value.** A form early in the workflow asks for the date, stores it, and later steps use it. Each new client supplies their own date.
3. **A date the platform passes for each Target**, such as an appointment booking.

Example: a Task Template sets Task due dates as Relative Dates. A Project Generator applies them to the Based-On Date, and a complete Project appears with tasks dated correctly before and after the event.

## Auto-Templates

An **Auto-Template** is a set of automations saved as one package and run together when triggered. The target type, CRM Target or Staff, is chosen when it is created and decides which automations can go inside. It holds any number of automations: emails, Circle changes, Generators, and more. Like everything else, it is defined except for the Target.

**Best practice: build each set of automations as an Auto-Template first, then call it by name from each Automation Opportunity.** One template can serve many triggers. Editing it once updates every place that calls it, and the Auto-Template list shows every packaged automation in one place.

Applying a saved Auto-Template inside a trigger adds to what is already there and does not overwrite it. If the template holds an automation that is not available at that trigger, only the available ones load.

### Ways an Auto-Template runs

1. **By hand.** From a Contact's or Company's Dashboard, in bulk from the Contacts or Companies grid, or for a whole Circle. Typical use: a client picks a package by phone, staff apply the onboarding template in a few clicks, and the whole onboarding runs.
2. **Click-to-Trigger.** Menu items, Button Blocks, images, icons, Checklist Item links, and links can run an Auto-Template. New menu items need Thrive or Pinnacle. A common pattern offers options A, B, and C as three buttons, each wired to its own template, so the person picks a path with one click. In emails, each recipient's personalized link runs the template on that recipient.
3. **Trigger Logic.** Conditions attached to the template, checked by a daily sweep:
   - **IF a Custom Field has a value**, with operators that fit the field type.
   - **IF today's date equals** a specific date, a date each year, a Custom Field date, a Custom Field date each year, or a Custom Field date plus or minus an offset.
   - **EVERY** day, week, month, or year, with a start date and optional end date.
   - Several IF statements per template.
   - The scope can be all users, or limited by Circles or individual Clients and Prospects.

## Three different kinds of "logic"

1. **Trigger Logic** on Auto-Templates fires automations on matching Targets during daily sweeps, with no form involved.
2. **Form Conditional Logic** shows or hides fields while someone fills in a form. It fires no automations. Not available for the File Upload field. The Company Name field appears only if open-ended Company Name input is allowed.
3. **Per-answer Form Automations** run different automations after submission depending on the answer chosen. This is how a form branches a workflow.

Form logic shapes what the person sees while filling in the form. Per-answer automations decide what runs after they submit. Trigger Logic decides what runs with no form at all.

## Schedules

A **Schedule** is a set of timed automation steps, each with its own Relative Date, hung on a Based-On Date.

- **Direct Schedule.** The Based-On Date is a specific date or a date Custom Field.
- **Dynamic Schedule.** The Based-On Date comes from a scheduled item, such as an appointment booking. The date and time zone are applied automatically and cannot be edited.

Other anchors include the date the Target is added to the Schedule. Schedules for CRM Targets list only Prospects and Clients. Targets are added by hand or by the Add to Schedule action.

**Re-enrollment rule:** a scheduled step that has already run will not run again. To run a Schedule for the same Target again, remove them and add them back.

A Schedule step can do more than send email or SMS. It can send Documents for signature, Proposals, Projects, and anything else in the Automation Suite.

### The self-managing reminder pattern

The most common use of a Schedule is a reminder sequence that can start almost anywhere, for example when an Invoice or Project is created.

1. When the person completes the action, such as paying or signing, remove them from the Schedule. Reminders stop the moment they act.
2. If they reach the last reminder without acting, remove them and add them to a firmer Schedule.
3. The last step of that Schedule hands off to a person, with an internal email or a Task asking a staff member to call.

Gentle nudges, then firmer reminders, then a person, all automatic. Moving people between Schedules is the time-based twin of moving them between Circles.

### Three time-based tools

| Tool | What it sends or creates | Who it acts on |
|---|---|---|
| **Schedule** | Timed automations: emails, SMS, Generators, Documents | CRM or Staff Targets |
| **Drip Sequence** | Timed marketing emails to an Audience. An Automation Drip variant, on Pinnacle, runs timed automations for known Prospects and Clients | Audience Subscribers |
| **Follow-up Generator** | Calendar Follow-ups, which are staff reminders to email or call | CRM Targets |

Same timing idea, three different outputs: platform actions, marketing emails, and staff reminders.

## FLOWs

A **FLOW** is a guided sequence of steps a Contact or Staff Member completes, such as forms, file uploads or downloads, appointments, and eSignatures. The person does the steps, and the platform orders and gates them. Auto-Templates are bursts of machine actions, Schedules are timed actions, and FLOWs guide a person. They work together, because completing a FLOW Step or a FLOW can run automations.

- **On-Boarding FLOW.** Steps a new Prospect, Client, or Staff Member must complete before continuing. It appears at first login.
- **On-Demand FLOW.** Assigned later, case by case. The person gets a notification that opens it.
- The type is chosen at creation and cannot be changed later.
- **FLOWs need the Pinnacle plan.** Offer a Checklist sequence as the alternative on other plans.

Steps are required by default. A skipped step counts as complete and runs its automations. **Automations on the final step do not run**, so put completion automations on FLOW Completed. Duplicating a FLOW does not copy its automations.

The seven step types: Read and eSign, Content or Embed, File Upload, File Download, Appointment Block, Form Step, and Checklist.

A **FLOW Cannon** emails a secure link to a published FLOW so the recipient can complete it without logging in. It needs the PLUS Bundle Power-Up, on top of FLOWs needing Pinnacle. Anyone holding the link can open the FLOW until it expires, so for sensitive FLOWs assign the FLOW directly, which requires login. If expiry is off, the link stays valid. An optional password is not in the email and must be shared separately. Form Cannons work the same way for forms.

## How the pieces fit

1. A Target enters the CRM through an [Entry Point](entry-points.md).
2. An Automation Opportunity fires, with everything predefined except the Target.
3. [Automation Suite](automation-actions.md) actions run: Generators create records, Circle changes reshape the experience, Schedules start timed sequences, Auto-Templates run packages, and Coordinator, Custom Field, or Role changes update the record.

## Not yet confirmed

- Whether removing and re-adding a Target to a Dynamic Schedule after a rescheduled appointment picks up the new date.
- Whether Subscription Paid fires on renewal payments.
- Which scheduled items besides appointments pass a per-Target Based-On Date.

## Next

- [Satellite index](index.md)
- [Automation Triggers](automation-triggers.md)
- [Automation Actions](automation-actions.md)
- [Generators](generators.md)
