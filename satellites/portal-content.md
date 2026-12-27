# Portal Content: Dashboards, Pages, and the Content Block Editor

- Purpose: Explains where the client experience lives in SuiteDash: dynamic content, Dashboard priority, Portal Pages, Start Pages, and Landing Pages.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: Build one layout and let the platform fill it with each logged-in person's own data. Assign Dashboards and pages to Circles so the experience changes as people move between Circles. Use Dashboards as home base, Portal Pages for depth, Start Pages for temporary redirects, and Landing Pages for the public.

## Static and dynamic content

Static content is fixed for one person, which does not scale. Dynamic content is one generic layout where every piece fills itself based on who is logged in: their name, logo, picture, files waiting for them, Custom Field data, and charts. The platform knows who they are because they are logged in, and returns the page as if it were built for them.

This applies to Dashboards, Portal Pages, and even Landing Pages through private blocks. It is the content side of building in advance: design once, and the platform personalizes for each viewer.

## Dashboards

The Dashboard menu item sits at the top for staff and clients, and points to a different Dashboard depending on who is logged in. After login, the default destination is the assigned Dashboard, unless a Start Page overrides it.

New accounts come with a Fallback Dashboard for everyone and a Super Admin Fallback Dashboard. If one Dashboard is enough, edit the Fallback. There is no limit on the number of Dashboards.

### Which Dashboard a person gets, highest priority first

1. **Individual assignment.** A specific person. This always wins.
2. **Circle or Team assignment.** Teams are the staff-side equivalent of Circles.
3. **Role assignment.** Client, Prospect, Teammate, and so on.
4. **Fallback Dashboard.** Catches anyone with no other assignment.

Example: a "Tax Prep" Circle gets the "Tax Prep Dashboard". Everyone in the Circle lands there unless they have an individual assignment.

### Changing Dashboards over time

To show one Dashboard early and another later, create both, assign each to its own Circle, and move the Target between the Circles by automation. The Dashboard changes at the next login.

## The Content Block Editor

The Content Block Editor lays out rows and columns and offers blocks connected to platform data, such as receiving files from clients, delivering files, or charting CRM data. It is used on Dashboards, Portal Pages, and Landing Pages.

Rows, columns, and blocks can be shown or hidden by Circle. A Dashboard assigned to one Circle of 1,000 viewers can show one row only to the 200 who are also in a second Circle. This lets one page change with both the kind of client and where they are in the workflow.

## Portal Pages

Portal Pages live inside the portal and need a login. Unlike Dashboards, a Target can have access to many Portal Pages at once, and there is no platform limit on pages. Together they work like a private intranet.

Example: a product comes with ten pages of instructions. Create a Circle named after the product, build the ten pages, give that Circle access, and add buyers to the Circle.

## Start Pages

A Start Page is a Portal Page used as the destination after login, replacing the Dashboard, for a Target or a Circle. It is for temporary changes. Example: during one step, add the Target to a Circle tied to a Start Page. At the next login they land on that page. When the step ends, an automation removes the Circle and they return to the Dashboard.

## Landing Pages

Landing Pages have a public address and are built for visitors who are not logged in. They can host signup forms, including Kickoff Form Variants, use friendly addresses, and link together into a small website.

If a visitor is already logged in, the page can show private blocks the public never sees, and those can be limited by Circle. A common pattern: publish a page with some sections hidden, let visitors see the teaser, and when they sign up and join a Circle, the same address shows them the hidden content. It happens automatically, as often as needed.

## Linking

Dashboards, Portal Pages, Start Pages, and Landing Pages are made to link to each other, mostly without code through the Content Block Editor. Use the right one for the job: Dashboard for home base, Portal Pages for depth, Start Pages for temporary redirects, Landing Pages for public sign-up and teasers.

Dynamic Placeholder Links let one link send each logged-in client to their own place, such as their most recent Project. See [Dynamic Data](dynamic-data.md).

## Not yet confirmed

- Whether an individually assigned Dashboard overrides a Circle-tied Start Page at login. If a design depends on this, list it as something to check in the account.
- Whether row visibility can use anything other than Circles.

## Next

- [Satellite index](index.md)
- [Circles](circles.md)
- [Custom Menus](custom-menus.md)
- [Dynamic Data](dynamic-data.md)
