# Deal stages and matching Circles

- Purpose: Explains the calibration rule that Deal stages are matched by Circles of the same name, and why moving Deals by hand is fragile.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: When you build a prospect or onboarding pipeline, create Circles with the exact same names as the Deal stages. The Deal tracks the sales funnel, and the matching Circle controls what the person sees and can do. Moving Deals by hand while enter and leave automations keep Circles in sync is fragile.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

When you build a prospect or onboarding pipeline, create Deal stages and also create Circles with the exact same names as those stages. A typical pipeline has about five stages, so you also create five Circles, one per stage, using those same names.

The Deal pipeline tracks where the opportunity is in the sales funnel. The matching Circle controls what that person can see and do in the portal: their dashboard, their menu, and the folders they can access. Change their Circle as their workflow changes.

You can move someone with automations, or by dragging the Deal from one stage column to the next as part of how you work.

One automation can move the Deal to the next stage. A second automation can move them from one Circle to the next.

If you prefer to drag Deals by hand, use the stage-enter and stage-leave automations to keep Circles in sync. When a Deal leaves a stage, remove that stage's Circle. When a Deal enters a stage, add that stage's Circle.

Manual drag plus those enter and leave automations is fragile. A Deal dragged to the wrong column still fires every automation on the leave and the enter. The platform cannot tell a bad drag from an intended move.

## Next

- [Satellite index](index.md)
- [Circles](circles.md)
- [The architect mindset](architect-mindset.md)
