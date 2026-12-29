# One Proposal Generator per Circle pricing tier

- Purpose: Explains the calibration rule for showing different prices to different Circles, and when Proposal Options fit instead.
- Last updated: Tuesday, December 29, 2026 (Eastern)

TL;DR: To show different prices to different Circles, make one Proposal Generator per tier and fire the matching Generator from an automation that checks Circle membership. If the recipient should pick a package, use Proposal Options on a single Generator instead.

The text below is the full architect guidance for this topic, sanitized for public reading. Internal notes were removed; nothing else was summarized away.

A Proposal Generator is a template. Assignment happens in automation, not by putting Circles on the Generator itself.

To show different prices to different Circles, make one Proposal Generator per tier and fire the matching Generator from an automation that checks Circle membership.

If you want one Proposal that lets the recipient pick a package, use Proposal Options Block Value on a single Generator. That is client choice, not Circle-based pricing.

## Next

- [Satellite index](index.md)
- [Generators](generators.md)
- [Billing and sales tools](billing-and-sales-tools.md)
- [Proposal or Document](proposal-or-document.md)
