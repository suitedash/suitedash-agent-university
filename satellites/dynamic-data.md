# Dynamic Data: placeholders that fill in each person's own data

- Purpose: Explains SuiteDash Dynamic Data Placeholders, their categories, where they work, and the related Placeholder Links and Dynamic Image Placeholders.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: Dynamic Data Placeholders fill in the right content for whoever is viewing, so one email, page, or document works for everyone. Every Custom Field becomes a placeholder automatically. Placeholders are written in double curly brackets, such as {{FirstName}}.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Sources:** help article **294** Dynamic Data Placeholders (last updated 2025-08-07),
> **364** PORTAL: Placeholder Links (last updated 2022-09-01), **459** Dynamic Image
> Placeholders (last updated 2024-10-23); supplementary: **361** On-Demand Invoice
> Generators (last updated 2025-12-18), **601** On-Demand Estimate Generators.
> Enriched 2026-08-30.
>
> **Status:** Core captured at category level. The per-category *token lists* in 294
> are published only as screenshots - literal syntax per category is unverified text-side
> (see the syntax flag below). Deepen when tokens are confirmed.

## What a DDP is (294)

**Dynamic Data Placeholders (DDP)** are "tags" that automatically generate the correct
corresponding content depending on **whom is viewing it** (official phrasing). They also
pull relative information such as specific dates (today's date, Document creation date,
etc.). **A DDP is automatically created any time you create a Custom Field** - every
Custom Field is instantly a merge token.

DDPs are categorized by type and **color-coded** for easy identification.

## Syntax - how DDPs are inserted (294) + literal-token flag

- **Primary path: the {x} icon.** In any text editor where DDPs are valid you click the
  **{x}** icon → a modal lists the valid **DDP Categories** for that area of the platform
  → click a category → pick the token (Search Field provided for accounts with many
  Custom Fields). **The user normally never types a token.**
- **No-editor surfaces:** where there is no text editor (e.g., **On-Demand Invoice
  Generators**), the available DDPs are shown **below the field** and must be copied or
  typed manually.
- **Email Templates:** available DDPs per field type are shown **at the top of the
  screen**; click a DDP to copy it to the clipboard.
- **Literal syntax flag (never-invent rule):** the official articles print *some*
  literal tokens and they are **single-bracket kebab-case**: Generator Titles accept
  `[client-first-name] [client-last-name] [current-year] [current-month] [current-day]`
  (361) plus `[company-name] [organization-name]` (601). A synthesized reference (not an official article) writes
  double-bracket examples (`[[first-name]]`, `[[company-name]]`, `[[cf-custom-field]]`,
  `[[coordinator-name]]`). **The `[[DoubleBracket]]` form is NOT confirmed by any
  official article's text** - treat single-bracket as the confirmed form for Generator
  naming, and consider the general editor-inserted form unresolved until verified in the
  UI. (An earlier assumption of `[[FirstName]]` was flagged, not adopted.)

## Custom Fields default to TARGET scope (Mike, 2026-09-10)

**When a workflow design calls for a Custom Field, propose a TARGET Custom Field unless the data
genuinely belongs to a Contact or a Company alone.**

Mike's reasoning: Target Custom Fields are *"much more generically usable"*. The scope table below
is why - a Target resolves to the CRM Target whether that is a Company or a Contact, so a Target
Custom Field appears on **both** the Company and the Contact CRM Dashboard and can be read from
anywhere in the workflow. Contact-scoped and Company-scoped fields are narrower by construction,
and a field scoped too tightly has to be rebuilt the first time the workflow needs it from the
other side.

So the default is Target, and the narrower scopes are a deliberate choice made against a reason,
not a coin toss.

**In the Workflow Designer** this surfaces as `kind: "Target Custom Field"` on the needs entry,
with the FIELD TYPE (Single Select, Date, Text…) carried in `params.field_type` rather than in the
badge - the badge is capped at four words and the type is machine-readable data, not a label.

## The 13 DDP Categories (294)

| Category | Resolves to | Scope notes |
|---|---|---|
| **Targets** | Data on the CRM Target (Company or Contact) | Appear in both Company and Contact CRM Dashboards; Target Custom Fields optionally included in Profile |
| **Contacts** | The Contact | Contact Custom Fields |
| **Company** | The Contact's associated Company | Public or Private Company Custom Fields |
| **Organization** | **Your** business - the white-labeled account (your company logo, name) | |
| **Staff** | Staff Members | |
| **Coordinator** | The Target's **Coordinator** | Confirms Coordinator as a first-class mergeable assignment ([crm-model](crm-model.md)) |
| **Salesperson** | The Target's **Salesperson** | Confirms Salesperson as a first-class mergeable assignment alongside Coordinator |
| **Invoices** | The Invoice associated with the Client | One particular Invoice must be specified; **falls back to Estimate data** when only an Estimate exists |
| **Projects** | The Project associated with the Client | One particular Project must be specified |
| **Documents** | A Document | Includes special Placeholders that **generate a signature box** and a **page break** (multi-page Documents without filling a page) |
| **Proposals** | A Proposal | Includes a **page break** option (multi-page Proposals) |
| **Subscribers (Marketing)** | Subscriber data | **Email Marketing only.** Marketing Campaigns and Drip sequences add **Fallback values**: insert a fallback word inside the placeholder; used when the DDP has no value (canonical case: 'email only' Subscriber with unknown name) |
| **File Transfer** | File Transfer data | **File Transfer only** |
| **Date / Time** | Relative dates/times | **Only usable in the FLOW Edit Content step** |

## Where DDPs can be used (294)

Any text Editor - explicitly named: **Portal Pages, Documents, Help Messages in FLOWs**,
"etc." (watch for the {x} icon). Plus: Generator Titles (361/601), Email Templates,
Email Marketing Campaigns + Drip sequences (with Fallbacks), File Transfer, FLOW
content steps. Category validity is **scoped per area** - the {x} modal shows only the
categories valid where you are.

## Dynamic Placeholder Links (364)

**Placeholder Links** are 'shortcut' links usable in **Portal Pages, Announcements,
Project Updates, Notices, etc.** They automatically know **which Contact is logged in**
and route that Contact to the correct place - a per-viewer URL.

- **Set per Client:** CRM > Contacts > Options > **Set Placeholder Links** → pop-up of
  the links available for that particular Client.
- **Static vs. dynamic:** static links always go to the same place; **dynamic**
  Placeholder Links let you choose where *this* Client lands when they click the
  generic link.
- **Canonical example - `/your-project`:** default **"Show the most recent Project"**
  (latest creation date among assigned Projects); or **"Show Projects Page"** (the
  general list); or a **specific Project** from the list.

## Dynamic Image Placeholders (459)

Per-Contact / per-Company **uploaded images** displayed uniquely to that Contact (or the
Company's representative) when logged in - unique logo or header per viewer.

- **Upload location:** only while **editing an EXISTING Contact or Company** (CRM >
  Contacts/Companies > Options > Edit) - **NOT available at creation time.** Select
  File button or drag-and-drop.
- **Display path:** Content Block Editor > **Single Image Block** > Block Options >
  **Image Type** = **CRM Contact Custom Image** or **CRM Company Custom Image**.
- **Image choices:** **Logo Landscape**, **Logo Square**, **Header Image**, or **Avatar**
  (the Contact's/Company's uploaded Avatar).

## Not yet confirmed

- Whether placeholders fill in inside emails sent by automations. Email Templates support them.
- Whether there is a placeholder for a Based-On Date.

## Next

- [Satellite index](index.md)
- [The architect mindset](architect-mindset.md), section 17
- [Portal Content](portal-content.md)
- [The CRM model](crm-model.md)
