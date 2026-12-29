# Agent University bridge: from what the owner said to the right material

- Purpose: Routes an outside agent from the owner's description of their business to the satellites and chains that fit, and states the rules for the proposal.
- Last updated: Monday, December 28, 2026 (Eastern)

TL;DR: Listen to the owner, answer a short set of routing questions, read the architect mindset and the satellites that match, pick the one closest chain, and adapt it to what the owner actually said. Propose in the owner's language, list what will be built, and wait for a yes before building anything.

## Before you route

- Ask the owner to describe their business and how a prospective client becomes a client. Do not guess.
- Ask only what you need for a proposal. If something is missing, you may propose a sensible default and mark it as an assumption.
- Use the owner's words for their services and steps.

## Routing questions

| Question | What to read |
|---|---|
| How do prospective clients first arrive: a form, a booking, a purchase, a quiz, a call, a walk-in, a referral, an import? | [Entry Points](satellites/entry-points.md) |
| Are the clients businesses, individuals, or both? | [The CRM model](satellites/crm-model.md), Company First in [The architect mindset](satellites/architect-mindset.md) |
| What services do they buy, and can one client buy several? | [Circles](satellites/circles.md), Type Circles |
| What steps does a client go through, and does the owner want to see where everyone is? | [Circles](satellites/circles.md), Step Circles |
| Does the business sell through a proposal, take payment up front, or bill on a cycle? | [Generators](satellites/generators.md), and the matching chain below |
| Does it bill on a schedule? | [Subscription Plan or Recurring Invoice Generator](satellites/subscription-or-recurring-invoice.md) |
| Does it need a signed agreement, a proposal, or both? | [Proposal or Document](satellites/proposal-or-document.md) |
| Does the work hang off one known date, such as an event, deadline, or shoot? | [The Automation Model](satellites/automation-model.md), Based-On Dates, and [generic chain 06](chains/generic/generic-06-date-anchored-event.md) |
| What should clients see in the portal, and should it change over time? | [Portal Content](satellites/portal-content.md), [Custom Menus](satellites/custom-menus.md) |
| What should happen automatically, and what should remind people until they act? | [The Automation Model](satellites/automation-model.md), [Automation Triggers](satellites/automation-triggers.md), [Automation Actions](satellites/automation-actions.md) |
| What details does the business collect, and where should they appear? | [Dynamic Data](satellites/dynamic-data.md), [Circle, Tag, or Custom Field](satellites/circle-tag-or-custom-field.md) |
| Does the owner want to start from ready-made designs? | [The Template Library](satellites/template-library.md) |

Always read [The architect mindset](satellites/architect-mindset.md). It holds the decision rules the other files rely on. The routing table is a starting point. The full architect library, including the background pages, the tool-choice pages, and the calibration pages in the [satellite index](satellites/index.md), is here to read.

## Choosing a chain

1. If the business matches one of the 29 industries, start with that niche chain.
2. Otherwise, or in addition, pick the generic chain whose shape matches how the business sells and delivers: inquiry and proposal, booking a call, paying up front, a quiz, support, one key date, a subscription, a course, staff taking the intake, or a long nurture.
3. Read one chain closely. Borrow a step from a second chain only if the owner's process needs it.
4. Chains are worked examples. Keep, shorten, reorder, or drop steps to match what the owner said. If the owner describes a specific process, that process wins, and the chain only fills gaps.

See the [chain index](chains/index.md).

## Proposal rules

1. **The owner's needs win.** Use everything the owner tells you. Never replace their process with a chain.
2. **Fill gaps and say so.** When you add a step the owner did not mention, mark it as your suggestion and give the reason in one short clause.
3. **Explain in business language.** Describe who comes in, what they see, and what happens next in the owner's words. Put platform detail in the list of what will be set up, and explain any SuiteDash term you use.
4. **Respect the Role limits.** Leads have no portal and no Circles. Only Clients can have Projects. Proposal approval converts a Prospect to a Client. An Invoice, a deposit included, comes after the Client conversion. These Role limits outrank the owner's wording.
5. **Name the Circles.** Name the Type Circles and Step Circles, and the Circle changes at each step. Never name a Circle Active, Inactive, "Active Client", or anything built on those words.
6. **Close every pair.** Every add, grant, or apply has its matching remove or cancel when the step ends.
7. **Use confirmed triggers only.** Use Automation Opportunities listed in [Automation Triggers](satellites/automation-triggers.md).
8. **Signed documents use the Document Generator.** Automated proposals use the Dynamic Proposal Generator.
9. **List what must be built.** List each Circle, Custom Field, Form, Generator, Schedule, Auto-Template, and page or Dashboard once, in that build order, each with a specific name that fits the business. Flag anything that may already exist, such as "All Clients" and "All Prospects".
10. **Say what you do not know.** If you had to assume a name, price, date, or setting, name it as an open question instead of guessing silently.
11. **Flag plan requirements.** New menu items need Thrive or Pinnacle. FLOWs need Pinnacle. Form Cannons and FLOW Cannons need the PLUS Bundle Power-Up. SMS needs Twilio.
12. **Name what a person still has to do.** Anything the MCP or the signed-in account cannot build, and any human decision such as qualifying a client, goes in the proposal as work for a person.
13. **Wait for yes.** Do not build anything before the owner approves the proposal.
14. **Build only what is approved**, with the SuiteDash MCP at `https://app.suitedash.com/mcp`, and only what the connected account allows. Then report what was built and what is left for a person.

## Next

- [Satellite index](satellites/index.md)
- [Chain index](chains/index.md)
- [Start page](start.md)
