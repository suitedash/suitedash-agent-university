# Entry Points: every way a Target enters the CRM

- Purpose: Lists every door into the SuiteDash CRM, which forms are not doors, and the rule that the workflow after the door is designed once.
- Last updated: Sunday, December 27, 2026 (Eastern)

TL;DR: An Entry Point is any way a CRM Target, a Company or an individual, enters the CRM. Six Kickoff Form Variants, Staff Submit, manual creation, Import, the API, and Zapier are all Entry Points. Design the workflow after the door once, so it runs the same whichever door was used.

## What an Entry Point is

An Entry Point is a way into the CRM. A Target enters the CRM as a CRM Target through an Entry Point. The Target can be a Company or an individual person. Every workflow starts with a CRM Target arriving through one of these doors. Forms are the most common doors, but not the only ones.

**The test:** does a CRM Target enter the CRM through it? If yes, it is an Entry Point. Collecting data from people already inside, signing someone up for marketing, and mid-workflow updates are not Entry Points.

## The nine form types

| Form type | What it does | Entry Point? |
|---|---|---|
| **Kickoff Form** | Onboarding, assignments, and automations for Known and Unknown Targets | Yes |
| **Booking Form** | Books appointments, plus Kickoff, for Known and Unknown Targets | Yes |
| **Work Request Form** | Takes work requests, plus Kickoff, for Known and Unknown Targets | Yes |
| **Checkout Form** | Offers items for purchase, plus Kickoff, for Known and Unknown Targets | Yes |
| **Support Form** | Opens a support ticket, plus Kickoff, for Known and Unknown Targets | Yes |
| **Quiz Form** | Qualifies with a quiz, plus Kickoff, for Known and Unknown Targets | Yes |
| **Update Form** | Adds or updates data and continues automations for Known Targets | No. A mid-workflow form |
| **General Form** | Simple data collection from Known and Unknown Targets | No. Data collection only |
| **Subscriber Form** | Adds people to Marketing Audiences | No. A Pre-Entry Point |

## Family A: the six Kickoff Form Variants

Each of the six is a **Kickoff Form Variant**. They share one foundation. Each is adjusted at the front to fit its use: booking, purchase, ticket, quiz, or work request. The way Unknown and Known Targets enter is nearly the same across all six.

Every Variant can bring in people who are **Unknown**, never seen before, and can be configured separately for a **Known** Target who is already in the system. So each Variant has two faces: the unknown-Target experience and the known-Target experience. Use that. A returning client booking a new call should not be onboarded again.

The "+ Kickoff" in each description means the specialized action happens and the shared Kickoff machinery (onboarding, assignments, and automations) fires with it. That is why all six share the same automation behavior.

| Variant | Adds | Business meaning |
|---|---|---|
| **Kickoff Form** | Onboarding, assignments, automations | The most flexible door. Works on a website, in an email, or inside the Portal |
| **Booking Form** | Appointment booking | People schedule themselves, and the Calendar handles the rest |
| **Work Request Form** | A structured work request | New or existing Targets submit requests for work |
| **Checkout Form** | Payment | Payment comes first, and everything else follows |
| **Support Form** | A new support ticket | Structured help requests, usually from people already in the system |
| **Quiz Form** | A qualification quiz | Sorts prospective clients at the door |

## Family B: Staff Submit

**Staff Submit** ("Added by a Team Member") lets a logged-in Staff Member submit a Kickoff Form on the Target's behalf. It is built-in machinery, not a separate form type, and it fires exactly the same automations and workflow as if the customer had submitted the form.

Typical use: a receptionist or phone worker asks the form's questions during the call, submits, and the Target goes through the same funnel. See [generic chain 09, Staff-Mediated Intake](../chains/generic/generic-09-staff-mediated-intake.md).

## Family C: manual and machine entry

| Entry Point | How | Notes |
|---|---|---|
| **Manual Target Creation** | A Contact created by hand | Full control. Good for high-value or complex cases |
| **Import** | CSV Contact import | Many Targets at once. An Auto-Template can be applied inside the import wizard so automations fire on the new Contacts |
| **API** | A Contact created through the SuiteDash API | Entry from another system |
| **Zapier** | A Contact created through Zapier | No-code entry from many outside apps |

These create the CRM Target without a form, but they are still Entry Points, because the Target enters the CRM through them. They do not carry the built-in Kickoff machinery. To give them the same intake, apply an intake Auto-Template: for Import, inside the wizard; for manual entry, from the Contact's Dashboard in a few clicks or in bulk from the Contacts grid. For API and Zapier entry, the usual approach is the same staff-applied Auto-Template or a conditional sweep that catches new Contacts. Confirm with the owner how those records will be picked up.

## Forms that are not doors

1. **General Form.** Simple data collection. Never propose it as a way into a workflow.
2. **Subscriber Form.** A Pre-Entry Point. It puts someone into marketing, not the CRM, so it is never an entry point, never a step, and never part of the workflow. One exception: if the design calls for a standalone Marketing Audience, a list of Subscribers that is not synced from a Circle, name a Subscriber Form in the list of things to build, placed at the outer edge of the marketing, such as a site footer or landing page. Otherwise the Audience has no way to be joined. If the Audience is synced from a Circle, there is nothing extra to build and the Subscriber Form is not mentioned.
3. **Update Form.** For Known Targets already in the system. Use it mid-workflow to collect more data, not as a door.

## The synonymy principle

The workflow should not care which door the Target used. Design what happens after the door once. Each Entry Point is a different way into the same funnel. Form doors bring the Kickoff machinery with them. Manual and machine doors reach the same funnel through an intake Auto-Template.

Entry is not only for new leads. Kickoff Form Variants also serve existing Contacts, for re-onboarding, new purchases, or support. Call the first part of a design "Entry" or "Intake" rather than assuming it is lead capture.

## Not yet confirmed

- Whether Import is its own Entry Point or grouped with manual creation. Treat it as its own door in proposals; nothing downstream depends on the grouping.
- The exact form setting that chooses the Role a new Target enters at. Say which Role the design needs, and list confirming that setting as something to check in the account.
- Whether any Entry Point behaves differently for a Company Target than for an individual.

## Next

- [Satellite index](index.md)
- [The architect mindset](architect-mindset.md)
- [The CRM model](crm-model.md)
- [Generic chain 09, Staff-Mediated Intake](../chains/generic/generic-09-staff-mediated-intake.md)
