# Calendar, file, and quiz tools: which one, and when

- Purpose: Explains how to choose among Appointment Generators, Meeting Generators, File Requests, File Transfers, Folder Generators, quizzes, and forms.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Use an Appointment Generator when the client books time with the business, and a Meeting Generator for meetings the business arranges. A File Request is the easiest way to collect files, and reminders can continue until the files arrive.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's Architect interview, December 25 and 26, 2026. Product facts were checked against the
> production code on December 26, 2026.
>
> **How to read the labels:** *(Mike)* is his own words. *(Mike, call summary)* is the interview
> call's summary of his answer, not word for word. *(checked)* was read in the code.
> marks something not built, limited to some accounts, or unconfirmed.

## Appointment Generator or Meeting Generator (Mike, 2026-12-25)

One question decides it *(Mike, call summary)*:

- **Many people join the same session at a set time** → **Meeting Generator** (a webinar, a class,
  a group call).
- **Each person needs a private slot** → **Appointment Generator**.

## Appointment Generators: how many (Mike, 2026-12-26)

Every business is different. Make a separate one for each kind of appointment that differs in
length, price or host; a law firm's free first call and its paid consultation are the right kind of
example. Each staff member can have their own, or several.

## Start with sensible hours (Mike, 2026-12-26)

Do not stop to ask a business for its meeting hours before setting up booking. **Start with
sensible hours and let them change it.** This is the same habit as giving access early: remove
friction, and leave the choice open.

## Meeting Generators: what to plan around (2026-12-25)

*(call summary from the help articles; checked where marked)*

- **How people join:** they register through a **Booking Form**, with no portal account needed. A
  host can also add someone to a session by hand. *(checked)* A person can cancel, but cannot
  reschedule.
- **Price:** set once on the Meeting Generator, the same for every session. Paid seats need a
  connected gateway and a one-time item. A subscription cannot be sold as a seat.
- **Refunds** are always done by a person.
- **After a session:** its automations run a few minutes after the end time, once per session, only
  for people who still held a seat, and not for a canceled session.
- **No recurring series.** Staff schedule every session one by one. *(checked; on the gap list)*
  For a 12-week program, say that 12 sessions must be scheduled. When a series is built, Mike's
  strong intuition is that one registration will cover all its sessions.

## File Request: the easiest way to get files (Mike, 2026-12-26)

When a business needs a list of documents from a client, use **one File Request**. It is the
easiest possible way for a client to send files, and the clear choice when clients are not
comfortable with technology.

- **The catch:** the files arrive together and unlabeled. If the file names are unclear, staff have
  to work out which is which. Ask clients, in the request's instructions, to name each file by
  document type; nothing forces them to.
- **Nothing starts when the files arrive.** SuiteDash sends emails and a notification, but a
  completed File Request is not an automation trigger. *(checked; on the gap list)* An automation
  can send a File Request; it cannot react to the answer. So the next step needs a person: a staff
  member checks the files and starts it with an Auto-Template.
- **When the workflow must continue by itself**, collect the files with a form that has upload
  fields. Form Submitted is a trigger, and each field is labeled. *(inference)*

## Reminders until the files arrive (Mike, 2026-12-26)

Put reminders for a File Request on a **Schedule** ([automation-model](automation-model.md), the self-managing
reminder pattern). A Schedule can end in another action, such as moving the client to a "Slow
Response" Circle.

**Stopping them is manual today.** The right design removes the client from the Schedule when
the files arrive, and that trigger does not exist yet. Give staff an Auto-Template that removes the
client from the Schedule and starts the next step, or the client keeps getting reminders after
doing what was asked.

How many reminders before a person calls is the business's decision. Ask; do not decide it for them.

## File Transfer: sending files to anyone (Mike, 2026-12-25)

*(Mike, call summary)* On screen it is **File Transfer**; some help text calls it File Delivery.

- **Large files by email.** Attachments have size limits and are unreliable. The recipient is one
  click from the download, with no login.
- **People outside the portal.** An accountant's client is buying a house, and the client's banker
  needs three years of tax returns. The accountant sends the banker a File Transfer without adding
  them to the CRM.
- **Lead generation.** Delivering a guide is one of the jobs it was made for.
- A password and an expiry are both optional. *(checked)* Open: when Mike would insist on them.
- Automations on a download exist only on **Reusable Transfers**, which are released account by
  account, and only for a recipient who is a contact or a staff member. *(checked)* For a
  lead-generation design, capture the lead with a Kickoff Form first, and let the form's
  automations email the guide.

## Folder Generators (Mike, 2026-12-26)

*(all Mike, call summary)*

- **Worth building when the business has a file structure it repeats**, so nobody rebuilds it by
  hand for each new client.
- **Whose folders?** Contact or company follows who the business deals with; SuiteDash handles
  both. Use a **project's** folders when the files belong to that project, because one company can
  have several projects running.
- **A second project** of the same repeatable kind usually deserves its own set of folders. It is
  not automatic: it depends on whether that structure helps deliver the project.
- **How it is applied:** by hand, by an automation, through a Kickoff Form, or through a Project
  Generator.

**Order matters: folders first, uploads after.** A File Upload block can name a destination folder
that does not exist yet. Apply the Folder Generator earlier in the workflow, and by the time the
client reaches the upload, the folder is there. That is how a portal can be fully built before the
client exists.

- If the folder is missing, the File Upload block creates that path when the client uploads.
  *(checked)* The Folder Generator still matters for the full structure and for files placed in it.
- This is the **File Upload block** on pages and Dashboards. An upload field inside a **form**
  has no destination folder setting. *(checked)*

## Quiz or form (Mike, 2026-12-26)

"They're really not the same thing."

- **Quiz:** verifies knowledge, teaches, or works as a survey. Answers are mostly multiple choice.
- **Form:** collects data. A free-text answer is more powerful for understanding a lead, because
  they "describe natively what they want".

Open: Mike did not say when one good question on a form is enough and when a lead should take a
full scored quiz.

**Quizzes may be called surveys.** Older documentation forbids it; Mike overruled that. Describe it
as a survey-style quiz: there is no setting named Survey. *(checked)*

**The two scoring modes** *(checked)*:

| Scoring Mode | What it does |
|---|---|
| **Knowledge Check** | Grades answers; the business chooses whether the correct ones are shown |
| **Outcome** | Answers carry points, the points add up to a total, and the total leads to a named result with an explanation and an optional button |

**Outcome is the lead-generation quiz:** published on a public page, taken by a lead without a
login, ending in a result written for them and a button to the next step. *(Mike, call summary)*
**Outcome was built as a test release for SuiteDash's own accounts, and a general release was
not confirmed on December 26, 2026.** Do not design a customer's workflow on it until it is.
Per-answer automations on a form or a Quiz Form cover the same need today ([quiz-qualified](../chains/generic/generic-04-quiz-qualified.md)).

## Next

- [Satellite index](index.md)
- [Generators](generators.md)
- [The Automation Model](automation-model.md)
