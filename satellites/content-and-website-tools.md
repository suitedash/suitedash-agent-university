# Content and website tools: which one, and when

- Purpose: Explains how to choose among Pop-Up Notices, the Knowledge Base, Content Stacks, websites, announcements, and QR codes.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Content and website tools each fit a different job: notices, a Knowledge Base for answers, Content Stacks, websites, announcements, and QR codes. Choose by what the client needs to see and where.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's Architect interview, December 25 and 26, 2026. Product facts were checked against the
> production code on December 26, 2026. Dashboards, Portal Pages, Start Pages and Landing Pages
> are in [portal-content](portal-content.md).
>
> **How to read the labels:** *(Mike)* is his own words. *(Mike, call summary)* is the interview
> call's summary of his answer, not word for word. *(checked)* was read in the code.
> marks something not built, limited to some accounts, or unconfirmed.

## Pop-Up Notices: "you still need to do this" (Mike, 2026-12-25)

A Pop-Up Notice sits on a layer of its own: the client sees it whichever Dashboard they are
assigned to. **Circles decide who sees it.**

**The pattern**, with a payment method as the example:

1. Create a Circle for the open action: "Need Payment Method".
2. Build the notice in advance and assign it to that Circle.
3. When the workflow reaches the point where the client must act, an automation adds them to the
   Circle. The notice is the next thing they see.
4. When they do it (Card on File Added), an automation removes them from the Circle, and the
   notice stops.

This works only when **something can detect that the client finished**. Uploading files to a File
Request cannot ([calendar-files-and-forms-tools](calendar-files-and-forms-tools.md)).

- **Also good for:** office closures and openings, and dated reminders such as an approaching tax
  season. A notice can be scheduled by date.
- **How often:** Mike shows a notice twice. People close the first one by reflex, and more than
  twice starts to annoy. For something nobody may miss, it can be set to always show.
- **How big a role:** a useful extra for most journeys, by the business's preference. Never the
  only way a client learns something.
- Asked about a client who is late with documents, Mike first said he would not use a notice, then
  described the pattern above. *(inference)* Read the two together as: build the notice into the
  journey, and do not use one as a one-off chase.
- Limiting a notice to certain pages is not offered on the business's own notice form.
  *(checked)*

## Announcements are posted by hand (Mike, 2026-12-26)

Announcements are not a step in a workflow. The business posts them when it has news. A design can
still **deliver a small set of ready-written announcements with the workflow**, for the business to
use when it chooses.

## Knowledge Base or Portal Pages (Mike, 2026-12-25)

- **About 10 pages is the edge.** From there, choose a Knowledge Base; in the teens and twenties
  clients need to search. Portal Pages are not searchable or connected that way.
  *(Mike, call summary)*
- **The more important reason:** a **Silo** can use a Knowledge Base as its source, and Silos are
  what an A.I. Agent answers from. *(Mike, call summary)* Published articles are used, and edits
  are followed. *(checked)*
- **When clients first see it** depends on the business. If the Knowledge Base is a big part of
  why the portal exists, put it up front or link it with a tile.
- **Public or private follows where it is placed.** On a public website or Landing Page it is
  public. On a Portal Page it is private.
- **Own domain:** Mike wants `help.theirbusiness.com` to open the Knowledge Base directly. Today
  its address is always a path, `/kb/name`. A website whose home page holds the Knowledge Base
  block comes close, but category and article links still use `/kb/`. *(checked; on the gap list)*
- A support desk cannot be connected to a Knowledge Base, and A.I.-suggested ticket replies do
  not read one. *(checked; on the gap list)*
- A private block on a public page shows a visitor nothing at all. There is no teaser that asks
  for an email. *(on the gap list)* Build the teaser as its own public block with a form or a
  button.

## Content Stacks: the same content in two or more places (Mike, 2026-12-25)

- **Two or more places** is enough to make a Stack worth building. Edit it once and every place
  follows.
- **Header and footer Stacks** are the main case: one header at the top of five or ten pages, and
  on public and private websites.
- **One Stack can show different clients different things.** Each block has its own Access Options.
  Example: a business with four services keeps one refund-policy Stack with four text blocks, each
  visible to that service's Circle. Each client reads only their own policy, wherever the Stack is
  placed. *(Mike first doubted this was possible; it was then confirmed.)*

## Encourage a business to bring its website into SuiteDash (Mike, 2026-12-25)

When a business already has a website it likes, suggest that it consider moving it into SuiteDash,
because that gives it the most from the platform. Encourage. Do not push, and never make the move a
condition of the design.

- Mike mentioned a media dashboard that will use A.I. to keep a website's information current,
  with the business's approval. It is in development. Do not offer it as available.
- Which pages a first website needs depends on the business.

## Private website or Dashboard with a custom menu (Mike, 2026-12-25)

They are close, and often interchangeable. The difference is the frame:

- **Dashboard:** the client is inside the portal, with its menu at the left and bar at the top.
- **Private website:** fills the browser like any website, with the business's own header, footer
  and menu, and requires login. *(Mike; checked)*
- When a client opens a built-in screen such as Invoices, Files or Projects, expect the standard
  portal frame. Keeping the website's frame there depends on a switch SuiteDash controls.
  *(checked)*

## QR codes (Mike, 2026-12-26)

Suggest a QR code whenever the business mentions **events, signs, print or a front desk**. Point it
at the workflow's Entry Point, usually a Landing Page or a form.

## Never recommend Work Spaces (Mike, 2026-12-25)

"The architect should never recommend workspaces. It's a deprecated feature." Some accounts still
have it. Mike wants a completely new replacement, where assigned people and A.I. Agents exchange
files and talk. It is not built, and nothing carries over from today's Work Spaces, so do not
design around it.

Open: what to recommend when a business and its client need to write something together.

## Next

- [Satellite index](index.md)
- [Portal Content](portal-content.md)
- [Custom Menus](custom-menus.md)
