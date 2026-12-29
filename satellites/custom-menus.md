# Custom Menus: navigation as part of the designed experience

- Purpose: Explains how SuiteDash menus are arranged, renamed, shown by Role and Circle, built dynamically, and used to start automations.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Menus are part of the experience each Circle gets. Items can be reordered, renamed, and shown or hidden by Role and Circle. Some menus are built by the platform and cannot be controlled by hand. New menu items need the Thrive or Pinnacle plan.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's First Principles training transcript (Custom Menus video),
> dumped 2026-08-13. Custom Menus are the navigation layer of the per-Target
> experience - closely aligned with Dashboards/Pages ([portal-content](portal-content.md)) and driven
> by the same Role/Circle machinery ([circles](circles.md)).
>
> **Status:** Core captured - complete topic coverage from the video.

## What Custom Menus can do

- **Reposition** menu items - drag & drop, reflected in real time
- **Relabel** any menu item (edit pencil) - alternative names for your business vocabulary
- **Translate** - the entire menu can be translated, BUT menu translation is **separate
  from the platform's Translation Tool** - the two are not connected; you work in both
- **Create new Menu Items & Submenu Items** (+ icon) - links or no-code actions
- **Control visibility** per item by Roles and Circles
- **No-code click options** - menu items that trigger Auto-Templates (see below)

## Plan gating (design-critical)

**Creating NEW menu items requires the Thrive or Pinnacle plan.** On the Start plan you
can **reorder and rename** existing items but cannot create new ones. The Workflow
Designer must not propose custom menu items for Start-plan users without flagging the
plan requirement.

## Top-Level vs. Submenu Items (and the # rule)

- Top-Level Menu Items = what you see first; Submenu Items = what opens under them.
- **A parent item with submenus is ONLY an opener/closer - its own link does NOT
  fire.** Reason (Mike): on mobile, if touching the parent navigated away, the user
  could never reach the submenu. Use `#` as the parent's link.
- If you put a real URL on a parent that has submenus, **the platform disables that
  link** - it just opens/closes. Remove the submenu and the parent link starts working
  again. (Mike calls this out as a classic frustration point - users think the link is
  broken. Good "configuration note" material.)

## Visibility by Roles & Circles

- Per item (eyeball icon): a list of available Roles. **If a Role isn't listed, that
  Role has no access to the item under any circumstance.** Listed Roles can be
  toggled visible/invisible.
- For CRM Target Roles (Client, Prospect): filter by **Circle(s)**.
- **Two-step show/hide logic:** SHOW the item to a broad group (e.g., everyone in
  four Circles), then HIDE it from an exclusion subset (a fifth Circle) - "everyone
  from this group UNLESS they fit this other description." Two controls: **Show Menu**
  (broad group) and **Hide Menu** (exclusion group).

## Dynamic Menus (NOT manually controllable)

Some menu items have **no visibility controls** - the platform builds/hides them
dynamically based on assignments, not Custom Menu settings:

1. **LMS "Learn" menu** - invisible until the user is granted an LMS Product/Course;
   appears automatically on assignment. (Admin side = "LMS" menu for managing Courses.)
2. **Support menu** - staff-side access is controlled inside the Support Tickets
   module's settings (who can answer/respond), not in Custom Menus.
3. **The Dynamic Pages menu ("My Pages")** - the platform **builds a menu on the fly**
   per logged-in user from the Portal Pages they can access:
   - Top level: **My Pages**
   - Second level: **Category/Menu Groups** (you define groups + their order)
   - Third level: the Pages' **Menu Titles**
   - No accessible Portal Pages → no My Pages menu at all.
   - Per-page opt-out: **"Hide this page in the Dynamic Pages menu"** - hide every
     page and the menu is never built (preferable when hand-building a simpler menu,
     e.g., one Top-Level item linking straight to a Portal Page). Full spectrum:
     fully dynamic, fully manual, or anywhere between.

## No-Code Click Options (menus as automation triggers)

Available on **new Menu Items, Button Blocks, and hyperlinks** (Content Block Editor):

- Direct links (relative/external - e.g., your website)
- Direct platform destinations: **Portal Pages, Project Files, payment history,
  Billing Dashboard, Shared With Me Folders**, etc.
- **Trigger Auto-Templates on click** - a menu item or button fires a pre-built
  Auto-Template: one or two Automations, or a whole stack, immediately on click.
  **This is the Click-to-Trigger mechanism ([automation-model](automation-model.md)) living inside
  navigation** - a menu becomes a workflow control surface.

## Not yet confirmed

- Whether staff Roles or Teams can use the same Circle show and hide logic.
- Whether "My Pages" can be renamed.
- Any limit on menu depth.

## Next

- [Satellite index](index.md)
- [Portal Content](portal-content.md)
- [The Automation Model](automation-model.md)
- [Circles](circles.md)
