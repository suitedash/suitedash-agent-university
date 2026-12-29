# The Template Library: ready-made starting points

- Purpose: Explains the SuiteDash Template Library, how templates differ from Generators, and how to use the Library to shorten a setup.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: The Template Library holds ready-made designs and starting points from SuiteDash and from customers. Suggest it whenever a step means building something visual or structural, so the owner does not start from zero. Templates are portable packages. Generators are live blueprints inside an account.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

> **Source:** Mike's explanation, dumped 2026-08-13. The Template Library is a powerful
> toolkit in its own right - and the Workflow Designer should actively reference it in
> setup guidance as a shortcut to nice designs, layouts, and starting points.
>
> **Status:** Core captured. Enrichment phase can add the full template-type list
> from help docs.

## What the Template Library IS (Mike)

- A library with **many, many template types** - templates for a lot of things across
  the platform.
- **Two sources of templates:**
  1. **System Templates** - pushed by SuiteDash into the library
  2. **Customer-contributed templates** - customers contribute their OWN templates
- **Private sharing architecture:** customers can **privately share their templates**
  with colleagues, friends, other businesses - a controlled, private sharing mechanism
  (not public-only).

## Generators CAN move through the Library (the crossover)

- **Not all Generators** can move through the Template Library - but **a fair number
  can**.
- Confirmed movable: **Project Generators** - and **Task Templates move WITH the
  Project Generators they're assigned to**. (Forms also travel - Mike: "form is a type
  of generator" in this portability sense.)
- **The cross-account limitation (critical):** when a Generator moves from one
  account to another, it **cannot logically carry its assignments or Automation
  connections** - the downstream elements (Circles, Custom Fields, other Generators,
  Schedules…) likely **don't exist in the recipient account**.
- **The mitigation: informational hints.** The contributing company/author can attach
  **guidance notes** explaining what connections are intended at each point - so the
  recipient knows what to wire up (e.g., "this Automation expects a Circle called
  'New Clients' - create it and reconnect here").

## Templates vs. Generators - keep the concepts separate (Mike's warning)

- **Generators** = live blueprints INSIDE an account that get *triggered* to spawn
  standalone entities ([generators](generators.md) - the factory model).
- **Templates** = portable starting-point packages that move BETWEEN accounts via the
  Library (copied/installed, not triggered).
- **They sometimes cross over** (a Generator can be packaged as a template and shared)
 - but the concepts are different: one is a runtime factory, the other is a
  portability/distribution mechanism. *"Just don't get confused between templates and
  generators."*
- (This also completes the Proposal Templates resolution: a Proposal Template is a
  static starting point that can also travel through the Library - the Proposal
  GENERATOR is the automation-path factory. Different things, similar names.)

## Workflow Designer relevance (Mike, explicit)

The Designer SHOULD reference the Template Library in setup guidance: at each step,
the user can **shortcut themselves** with a nice design, layout, or starting point from
the Library - rather than building everything from zero. Canonical framing: "Don't
build this from scratch unless you want to - check the Template Library first."

## The big picture (CONFIRMED by Mike, 2026-08-13 - "Now you're seeing the big picture")

The hint convention + generator portability + the Workflow Designer converge on a
strategic direction: **whole designed workflows become shareable templates.** The
Workflow Designer designs the workflow → it gets packaged like a template → the
author's informational hints annotate every external connection (Circles, Custom
Fields, Schedules, downstream Generators) → recipients install it and wire the hints
to their own account. The rules for annotation are in this file.
When a design is exported as a shareable template, this satellite is the
starting specification.

## Not yet confirmed

- The full list of asset types that have templates.
- How private sharing is delivered.
- Whether System Templates are available on every plan.

## Next

- [Satellite index](index.md)
- [Generators](generators.md)
- [Portal Content](portal-content.md)
- [The bridge](../bridge.md)
