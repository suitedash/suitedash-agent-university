# Custom Menus: navigation as part of the designed experience

- Purpose: Explains how SuiteDash menus are arranged, renamed, shown by Role and Circle, built dynamically, and used to start automations.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: Menus are part of the experience each Circle gets. Items can be reordered, renamed, and shown or hidden by Role and Circle. Some menus are built by the platform and cannot be controlled by hand. New menu items need the Thrive or Pinnacle plan.

## What Custom Menus can do

- Reorder items by drag and drop.
- Rename any item to match the business's own words.
- Translate the menu. Menu translation is separate from the platform's Translation Tool, so both are set up.
- Create new menu items and submenu items, as links or as no-code actions.
- Control who sees each item by Role and Circle.
- Make an item start an Auto-Template when clicked.

## Plan requirement

Creating new menu items needs the Thrive or Pinnacle plan. On the Start plan, existing items can be reordered and renamed, but not added. If the owner's plan is unknown, say that new menu items need Thrive or Pinnacle, or use Button Blocks on a page instead.

## Parent items with submenus

A parent item that has submenus only opens and closes them. Its own link does not fire. This is so that on a phone, tapping the parent can reveal the submenu. If a real address is put on such a parent, the platform turns that link off. Removing the submenu makes the parent link work again. Mention this so nobody thinks the link is broken. Use `#` as the link for a parent with submenus.

## Visibility by Role and Circle

Each item has a list of Roles. A Role that is not on the list cannot see the item. Listed Roles can be set visible or hidden.

For Clients and Prospects, visibility can also be filtered by Circle, with two controls:

- **Show Menu** to a broad group, for example everyone in four Circles.
- **Hide Menu** from an exclusion group, for example a fifth Circle.

Together they mean "everyone in this group, unless they are also in that one".

## Menus the platform builds itself

Some menus have no visibility controls because the platform builds or hides them from assignments:

1. **The LMS "Learn" menu** appears once the person is given an LMS Product or Course.
2. **The Support menu** for staff is controlled in the Support Tickets module settings.
3. **The "My Pages" menu** is built for each logged-in person from the Portal Pages they can access. It has three levels: My Pages, the groups you define, and each page's menu title. With no accessible pages, it does not appear. A page can be hidden from it with "Hide this page in the Dynamic Pages menu". Hiding every page removes the menu, which suits a hand-built simpler menu. The menu can be fully dynamic, fully manual, or in between.

## Clicks that start automations

New menu items, Button Blocks, and links can point to:

- A direct address, relative or external.
- A platform destination, such as a Portal Page, Project Files, payment history, the Billing Dashboard, or Shared With Me Folders.
- An Auto-Template, which runs one automation or a whole set as soon as it is clicked.

This is Click-to-Trigger inside navigation. A menu or a set of buttons becomes a way for the client to choose a path. See [The Automation Model](automation-model.md).

## Not yet confirmed

- Whether staff Roles or Teams can use the same Circle show and hide logic.
- Whether "My Pages" can be renamed.
- Any limit on menu depth.

## Next

- [Satellite index](index.md)
- [Portal Content](portal-content.md)
- [The Automation Model](automation-model.md)
- [Circles](circles.md)
