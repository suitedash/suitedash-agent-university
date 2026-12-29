# Portal Content: Dashboards, Pages, and the Content Block Editor

- Purpose: Explains where the client experience lives in SuiteDash: dynamic content, Dashboard priority, Portal Pages, Start Pages, and Landing Pages.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Build one layout and let the platform fill it with each logged-in person's own data. Assign Dashboards and pages to Circles so the experience changes as people move between Circles. Use Dashboards as home base, Portal Pages for depth, Start Pages for temporary redirects, and Landing Pages for the public.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's First Principles training transcript (Dashboards & Pages video),
> dumped 2026-08-13. Covers: static vs. dynamic content, Dashboards + assignment
> priority logic, the Content Block Editor, Portal Pages, Start Pages, Landing Pages,
> and interlinking strategy.
>
> **Status:** Core captured. This is the "where the experience lives" layer - it
> connects directly to [circles](circles.md) (Circles are the assignment mechanism everywhere
> here) and [entry-points](entry-points.md) (Landing Pages are the public face that hosts forms).

## Static vs. Dynamic Content (the foundational principle)

- **Static content** is hardcoded to one person - useless at scale ("we can't make
  1,000 different pages for 1,000 Clients").
- **Dynamic content:** build ONE generic layout; every piece populates itself based on
  **who is authenticated** - their name, logo, profile picture, Files awaiting them,
  Custom Field data, charts from their account.
- The platform knows who they are by **authentication** (Known Target, logged in) and
  returns the page as if it had been hand-built for them.
- Applies everywhere content is built: Dashboards, Portal Pages, and even Landing
  Pages (via private blocks - see below).
- **This is the content-side expression of the pre-creation principle** ([circles](circles.md)):
  design once, the platform personalizes per viewer.

## Dashboards

- The **native Dashboard menu item** sits at the top of the menu for you, Staff, and
  Clients. Where it points varies by who is logged in (dynamic).
- **Default post-login destination = the assigned Dashboard** (unless overridden by a
  Start Page - see below).
- New accounts ship with two: the **Fallback Dashboard** (everyone) and the
  **Super Admin Fallback Dashboard**. If one Dashboard suffices, just edit the Fallback.
- There is **no limit** on Dashboard count (1, 50, 100 - as needed).

### Dashboard assignment priority logic (highest → lowest)

1. **Individual assignment** - a specific person by name (the "Betty dashboard" - 
   nothing else matters, this always wins)
2. **Circle / Team assignment** - medium priority. (**Teams = the Staff-side
   equivalent of Circles** - new fact, cross-link [crm-model](crm-model.md))
3. **Role assignment** - lowest priority (Client, Prospect, Teammate, etc.)
4. **Fallback Dashboard** - catches everyone with no other assignment; this is why the
   Fallback exists, so every user always lands somewhere.

Canonical example (Mike): a "Tax Prep" Circle → "Tax Prep Dashboard." Everyone in the
Circle lands there *unless* they're individually assigned elsewhere (priority 1 wins).
Role is irrelevant because Circle outranks it.

### Dashboard-swap pattern (lifecycle Dashboards)

Need Dashboard A in one stage and Dashboard B later? Create two Dashboards, assign each
to its own Circle ("Dashboard Circle A" / "Dashboard Circle B"), and move the Target
between Circles via Automation - their Dashboard changes at next login. **This is the
Circle-transition habit applied to Dashboards** - the experience reconfigures itself
when the wristband changes.

## Content Block Editor (the Workhorse)

- SuiteDash's **proprietary** editor - rows/columns layouts plus **platform-integrated
  block types**: receive Files from clients, deliver Files, chart CRM data, etc.
  Blocks are seamlessly integrated with CRM/platform data - this is *how* dynamic
  content is actually built.
- Found in all relevant parts of the platform (Dashboards, Portal Pages, Landing Pages).
- **Row/block-level visibility by Circle:** assign a Dashboard to one Circle (1,000
  viewers) and use a *second* Circle to show a specific row to only 200 of them.
  Near-infinite segmentation within a single page.
- Enables what Mike calls a **multimodal experience**: not one experience per client
  type, but an experience that also changes with *where they are in the workflow* - 
  content can change every login as they move through their journey.

## Portal Pages (the intranet)

- Pages **inside** the Portal - login required.
- **No per-user limit:** unlike Dashboards (one per user via priority logic), a Target
  can have access to 500 Portal Pages at once. No platform limit on page count.
- Equivalent to an **intranet** - a private multi-page site.
- Canonical pattern (Mike): sell a product with 10 pages of instructions/diagrams →
  create a Circle named after the product → build 10 Portal Pages → grant that Circle
  access → add buyers to the Circle → access is automatic.

## Start Page (the interstitial)

- A Portal Page designated as the **post-login destination**, overriding the default
  Dashboard landing - assigned to a specific Target or Circle.
- **The use-case word is "interstitial"** - a short-term change in login/first-
  experience behavior.
- Canonical pattern (Mike): at a workflow stage, add the Target to a Circle tied to a
  Start Page → next login they land on that page instead of the Dashboard → when the
  stage ends, an Automation removes them from the Circle → they return to the
  Dashboard. Temporary redirection, fully automation-driven.

## Landing Pages (the public face)

- **Public URL, non-logged, designed for Unknown Targets** - the target audience.
- Can host **signup forms** (entry-point connection: these are where Kickoff Form
  Variants often live publicly), **Friendly URLs** for branding, and can be interlinked
  into a **mini-website**.
- **Private blocks:** if a visitor is *already authenticated* in the browser (a Known
  Target), the page detects it and can show **private blocks/rows** the public never
  sees - further restrictable **by Circle**.
- **The teaser/conversion pattern (Mike, canonical):** publish an info page with
  sections redacted/hidden → the public sees teasers → they sign up / convert → added
  to a Circle → they revisit *the same URL* authenticated → the hidden content appears.
  **Delivery is automatic and happens thousands of times with no manual work.**

## Linking & Interlinking

- Dashboards, Portal Pages, Start Pages, Landing Pages are designed to interlink - 
  much of it **no-code** via the Content Block Editor.
- No limits on any of them. "Always use the right tool for the right job":
  Dashboard = the home base, Portal Pages = depth/intranet, Start Page = temporary
  redirects, Landing Pages = public acquisition + teasers.

## Not yet confirmed

- Whether an individually assigned Dashboard overrides a Circle-tied Start Page at login. If a design depends on this, list it as something to check in the account.
- Whether row visibility can use anything other than Circles.

## Next

- [Satellite index](index.md)
- [Circles](circles.md)
- [Custom Menus](custom-menus.md)
- [Dynamic Data](dynamic-data.md)
