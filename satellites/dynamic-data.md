# Dynamic Data: placeholders that fill in each person's own data

- Purpose: Explains SuiteDash Dynamic Data Placeholders, their categories, where they work, and the related Placeholder Links and Dynamic Image Placeholders.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: Dynamic Data Placeholders fill in the right content for whoever is viewing, so one email, page, or document works for everyone. Every Custom Field becomes a placeholder automatically. Placeholders are written in double curly brackets, such as {{FirstName}}.

## What a placeholder is

A Dynamic Data Placeholder (DDP) fills in the matching content depending on who is viewing it. Placeholders can also insert dates, such as today's date or a Document's creation date. Creating a Custom Field automatically creates its placeholder.

## How placeholders are inserted

In a text editor, the **{x}** icon opens a list of the placeholder categories valid in that part of the platform. Pick a category, then a placeholder, using search if there are many Custom Fields. Most of the time nobody types a placeholder.

Where there is no editor, such as On-Demand Invoice Generators, the available placeholders are shown below the field to copy. In Email Templates, they are listed at the top and can be clicked to copy.

## Format

Write placeholders in double curly brackets: `{{FirstName}}`, `{{CompanyName}}`. Do not use square brackets.

A Custom Field's placeholder comes from its name: keep the letters and digits, capitalize the first letter of each word, join with no spaces, and wrap in double curly brackets. "Number of dependents" becomes `{{NumberOfDependents}}`. Organization fields start with myOrganization, and Staff, Salesperson, and Coordinator fields start with Staff_, Salesperson_, and Coordinator_. State the exact placeholder for a Custom Field your design creates. Never guess one for a field the owner already has unless you know its exact name.

## Custom Fields default to Target scope

When a design needs a Custom Field, propose a Target Custom Field unless the data truly belongs only to a Contact or only to a Company. A Target Custom Field works whether the Target is a Company or a Contact, and appears on both Dashboards.

## Categories

| Category | Fills in | Notes |
|---|---|---|
| Targets | Data on the CRM Target, Company or Contact | Works on both Company and Contact Dashboards |
| Contacts | The Contact | Contact Custom Fields |
| Company | The Contact's Company | Public or Private Company Custom Fields |
| Organization | The business's own account, such as its logo and name | |
| Staff | Staff Members | |
| Coordinator | The Target's Coordinator | |
| Salesperson | The Target's Salesperson | |
| Invoices | An Invoice for the Client | A specific Invoice. Falls back to Estimate data when only an Estimate exists |
| Projects | A Project for the Client | A specific Project |
| Documents | A Document | Includes a signature box and a page break |
| Proposals | A Proposal | Includes a page break |
| Subscribers (Marketing) | Subscriber data | Email Marketing only. Campaigns and drips can set a fallback value, used when the placeholder is empty, such as a missing name |
| File Transfer | File Transfer data | File Transfer only |
| Date / Time | Relative dates and times | Only in FLOW content steps |

## Where placeholders work

Any text editor, including Portal Pages, Documents, and FLOW help messages, plus Generator titles, Email Templates, marketing campaigns and drips, File Transfer, and FLOW content. Each area offers only the categories that make sense there. Do not use a category outside its area.

A blank value prints nothing, so write sentences that still read well when a value is missing.

## Placeholder Links

Placeholder Links are shortcut links for Portal Pages, announcements, Project updates, and notices. They know which Contact is logged in and send each person to the right place.

For each Client, the links can be set from the Contact's options. A static link always goes to the same place. A dynamic Placeholder Link chooses where this Client lands. Example: `/your-project` can show the most recent Project, the Projects list, or one specific Project.

## Dynamic Image Placeholders

Images uploaded for a Contact or Company can be shown to that person when logged in, such as their own logo or header.

- Upload them while editing an existing Contact or Company, not when creating it.
- Show them with a Single Image Block in the Content Block Editor, with Image Type set to CRM Contact Custom Image or CRM Company Custom Image.
- Choices: Logo Landscape, Logo Square, Header Image, or Avatar.

## Not yet confirmed

- Whether placeholders fill in inside emails sent by automations. Email Templates support them.
- Whether there is a placeholder for a Based-On Date.

## Next

- [Satellite index](index.md)
- [The architect mindset](architect-mindset.md), section 17
- [Portal Content](portal-content.md)
- [The CRM model](crm-model.md)
