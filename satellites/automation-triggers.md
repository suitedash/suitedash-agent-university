# Automation Triggers: the Automation Opportunities

- Purpose: Lists the events in SuiteDash that can start automations, grouped by area, with the patterns that help an agent choose the right one.
- Last updated: Monday, December 28, 2026 (Eastern)

TL;DR: An Automation Opportunity is an event the platform can detect, such as a payment, a signature, a booking, or a form submission. Prefer triggers set on a Generator or Template, so one setup covers every record it creates. Use only triggers on this list.

## Patterns that matter more than any single trigger

1. **Where a trigger is set decides its reach.**
   - **On one record**, such as a single Invoice or Project. Use for one-off handling.
   - **On a Generator**, so it runs for every record the Generator creates.
   - **On a Template**, such as Phase and Task automations inside a Project Template, or a Contract Template.
   - **In settings**, such as company Onboarding Automations.
   In a workflow, prefer Generator and Template level. That is build once, run for everyone.
2. **Staff versions exist.** LMS, Forms, FLOWs, Checklists, Schedules, and Document signing have matching staff triggers, so staff journeys can be automated too.
3. **Form Submitted can branch by answer.** Different answers can run different automations. This is separate from Form Conditional Logic, which only shows or hides fields, and from Trigger Logic, which runs on daily sweeps. See [The Automation Model](automation-model.md).
4. **Purchase triggers follow payment.** Item, Add-on, Package, and Price Bump purchase triggers fire when the invoice containing them is paid, with variants on estimate approval and proposal signing. They can be set inside the line-item dialogs.
5. **Auto-Templates are trigger surfaces too.** Grids, bulk actions, imports, clicks, and daily sweeps can all run a saved package.

## Billing and payments

| Trigger | Fires when |
|---|---|
| Invoice Paid | An invoice is paid in full |
| Invoice Generator Paid | An invoice made by an Invoice Generator is paid |
| Estimate Converted | An Estimate is approved and converted to an invoice |
| Recurring Invoice Generated | A Recurring Profile creates a new invoice |
| Recurring Invoice Paid | A Recurring Profile's invoice is paid |
| Invoice Past Due | An invoice is past its due date and still not fully paid. Runs once per invoice. Set on an Invoice, an Invoice Generator, or a Recurring Invoice Generator |
| Accumulating Invoice Generated | An Accumulating Profile creates its invoice |
| Accumulating Invoice Paid | An Accumulating Profile's invoice is paid |
| Subscription Paid | A subscription is created or paid, including each successful renewal except the last one on a plan with a fixed number of cycles |
| Subscription Expired | A subscription reaches its end, when the last charge of a fixed number of cycles goes through |
| Subscription Canceled | A subscription is canceled |
| Subscription Unpaid | A subscription payment fails |
| Item Purchased | An invoice containing the Saved Item is paid. Also on estimate approval or proposal signing |
| Add-on Purchased | Same pattern for Saved Add-ons |
| Package Purchased | Same pattern for Saved Packages |
| Price Bump Purchased | Same pattern for Saved Price Bumps |
| Inline line-item purchases | The same purchase triggers, set inside the line-item dialogs |
| Inline Subscription Plan events | The four subscription events, set when a plan is created from a billing line item |
| Card on File Added | A customer adds a card on file |
| Bank Account Added | A customer adds a bank account |
| Bank Account Validated | A bank account passes validation |
| Card Vaulted | A card is added to the PCI Vault |
| Card Removed from Vault | A card is removed from the PCI Vault |
| Reseller Pro Package, Price Bump, or Add-on Purchased | A resold package, price bump, or add-on is purchased |

## Projects

| Trigger | Fires when |
|---|---|
| Project Completed | A Project is marked complete |
| Phase Completed | A Phase is marked complete |
| Task Completed | A Task is marked complete |
| Work Request Item Converted | A Work Request item is converted |
| Project Generated | A Project Generator creates a Project |
| Generated Project Completed | Any Project from that Generator completes |
| Project Template Phase automations | A Phase inside a Project Template, copied into every generated Phase |
| Project Template Task automations | A Task inside a Project Template, copied into every generated Task |

## LMS

| Trigger | Fires when |
|---|---|
| Product Completed | Every Course in an LMS Product is complete |
| Course Completed | A Course is complete |
| Module Completed | A Module is complete |
| Lesson Completed | A Lesson is complete |
| LMS Landing Page, known visitor completes checkout | A recognized Contact or Staff Member completes checkout |
| LMS Landing Page, unknown visitor | Onboarding automations for a new visitor |

## CRM and marketing

| Trigger | Fires when |
|---|---|
| Deal Moved Between Stages | A Deal moves Stage. Each Stage has separate move-in and move-out triggers |
| Follow-up Marked Complete | A CRM Follow-up is marked complete |
| Proposal Approved | A Proposal is approved or signed |
| Proposal Rejected | A Proposal is rejected |
| Document Fully Signed (Contact) | A Document has all required signatures from a CRM Target |
| Document Fully Signed (Staff) | A Document is fully signed by a Staff Target |
| Autoresponder Drip Fires | At each autoresponder interval |
| Drip Sequence Step Fires | At each Drip Sequence step |
| Appointment Booked | An appointment is booked through an Appointment Generator |
| Appointment Rescheduled | An appointment is rescheduled |
| Appointment Canceled | An appointment is canceled |
| Appointment Completed | An appointment is marked completed |
| Schedule Action Fires | A Schedule step reaches its time |

## Forms, FLOWs, and Checklists

| Trigger | Fires when |
|---|---|
| Form Submitted | A form is completed. Can be set per answer choice |
| Form Action Chain | A "Trigger Automations" step in a form's action chain runs |
| FLOW Step Completed | One FLOW Step is completed. Automations on the final step do not run. Put completion automations on FLOW Completed. |
| FLOW Completed | A whole FLOW is completed |
| Checklist Completed | A Checklist is fully completed |
| Checklist Item Status Changed | A Checklist Item starts, completes, or is marked stuck |

## Onboarding

| Trigger | Fires when |
|---|---|
| Prospect Confirms Account and Logs In | A Prospect confirms the account and first logs in to the portal |
| Client Confirms Account and Logs In | A Client confirms the account and logs in to the portal |

## The Auto-Template layer

| Surface | How |
|---|---|
| Staff Members | Row or bulk action on the Staff grid |
| CRM Contacts | Contacts grid, apply panel, or Contact sidebar |
| CRM Companies | Bulk apply to members of selected Companies |
| Circles and Marketing lists | Every member, from the grid or Circle header |
| Staff Teams | Every member |
| CRM Import | Applied inside the import wizard to newly imported Contacts |
| Inside any automations setup | A saved template is pulled into the trigger being configured |
| Nested in another automation | A Trigger Auto-Template action runs a whole template |
| Custom Menu items | Runs on whoever clicks. New menu items need Thrive or Pinnacle. |
| Buttons, images, and icons | Runs on the person who clicks. In emails, each recipient's link runs it on them |
| Checklist Item links | Runs on the assignee when clicked |
| Trigger Logic | Daily sweeps check IF and EVERY conditions and run the template on matches |

## Triggers not to assume

- Do not rely on "Contact Created", "Role Changed", "Circle added or removed", or "Tag added or removed" as triggers. They are not on the confirmed list.
- There is no confirmed support ticket status trigger. When a ticket is resolved, the documented handoff is a staff member applying an Auto-Template. See [generic chain 05, Support to Success](../chains/generic/generic-05-support-to-success.md).
- Convert to Client is an action, not a trigger.

## Next

- [Satellite index](index.md)
- [The Automation Model](automation-model.md)
- [Automation Actions](automation-actions.md)
