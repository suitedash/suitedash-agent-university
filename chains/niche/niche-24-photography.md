# Niche chain 24: Photography

- Purpose: A worked example of how to set up SuiteDash for a photography, video, or studio production business.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the studio actually works.

> **Based on:** [date-anchored-event](../generic/generic-06-date-anchored-event.md) + [appointment-led](../generic/generic-02-appointment-led.md)

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A studio's
stated process always wins; shorten, reorder, or amputate steps to match it. Fits
photographers and videographers whose entire production timeline hangs off ONE known
future date - the shoot - with a consult-call sales motion upstream and gallery/file
delivery downstream. The shape: the appointment-led skeleton for the consultation,
the date-anchored skeleton for everything around the shoot date, and Circle-gated
Shared Folders for delivery.

## The niche delta

- **Entry point choice:** the **Booking Form** (Kickoff Form Variant - event type,
  date, location, package interest + the consultation booking in one submission). Two
  anchors therefore exist side by side, and this chain's teaching point is keeping
  them straight: the **consultation** rides a **Dynamic Schedule** (the platform
  passes the booking's own date/time per Target - BoD + Time Zone dynamically applied,
  not editable); the **shoot date** rides a **Custom Field (date type)** → **Direct
  Schedule** + Task Template Relative Dates (collected date, pre-date negative offsets).
- **Niche assets:** the "Shoot Date" Custom Field (the load-bearing field); the
  production **Project Generator** + paired **Task Template** (Pre-Production → Shoot
  Day → Editing & Post-Production → Client Review → Final Delivery, all Relative
  Dates); the 30% booking-deposit **On-Demand Invoice Generator**; shot-list and
  event-timeline **Update Forms** fired by **Fire Form Cannon(s)**; the **Folder
  Generator** (client file tree incl. the gallery folder); **Shared Folders** gated
  by Circle for gallery delivery.
- **TYPE Circles (what kind of client):** "Photography", "Videography", "Full
  Coverage" - set from the package-interest answer at booking; they gate package-tier
  Portal content (e.g., the print/album ordering page shows only to the right
  coverage Circle).
- **STEP Circles (where they sit):** the shared ladder reused - "Call Scheduled" (the
  appointment-led vocabulary, kept from its validated skeleton) → "Proposal Sent" →
  "In Delivery" → "Alumni" - plus one stated deviation:
  **"Gallery Review"**, held while the client review/revision round is open (the
  niche's approval surface, made visible on a staff CRM Filter Block board).
- **Based-On Date anchors:** "Appointment Reminders" = booking-passed (Dynamic);
  every shoot-relative Task and the client-facing "Shoot Countdown" Direct Schedule =
  the "Shoot Date" Custom Field value; "Proposal Follow-Up" = date added.
- **Industry-specific triggers/actions:** **Appointment Booked / Rescheduled /
  Canceled / Completed** govern the consult; **Set Custom Field Value** stamps and
  re-stamps the shoot date (reschedules); Form Submitted **per answer choice** runs
  the gallery-review decision (Approved / Revisions Requested).

## The daisy chain (niche-adapted)

0. **[Intake decision]** Unknown-Target face of the Booking Form brings new Targets in
   at the **Prospect Role** (intake-Role mechanism unpinned - see configuration
   notes) and stamps **"Shoot Date"** (Custom Field, date type) from the event-date
   answer **[Based-On Date anchor #1 - set once here, referenced everywhere below]**.
   Known-Target face: a returning client booking a new shoot hangs a new appointment
   and re-stamps the date - no re-onboarding.
1. **TRIGGER: Appointment Booked** (on the consult Appointment Generator) → Send
   Email to Target (booking confirmation) · Email Internal(s) · **Add to Circle(s):
   "Call Scheduled"** · **Add to Schedule: "Appointment Reminders" (Dynamic
   Schedule)** **[Based-On Date anchor #2: booking-passed]** → the prospective
   client is confirmed, circled, and pinned to a countdown (-7d prep, -1d reminder)
   running on the skeleton's rails.
2. **[Canceled / Rescheduled - both halves]** **Appointment Canceled** → Remove from
   Schedule: "Appointment Reminders" · Add to Schedule: "Rebooking Nurture" ·
   rebooking email. **Appointment Rescheduled** → Remove/Add pair on "Appointment
   Reminders" (reschedule BoD re-capture not yet confirmed - the pair is the documented-
   certain path, [appointment-led](../generic/generic-02-appointment-led.md) link 3).
3. **TRIGGER: Appointment Completed** (the consult happened) → Create Note (call
   summary) · **Remove from Circle(s): "Call Scheduled"**. **[Decision point - 
   qualified?]** the 3-click Auto-Template set: "Qualified - Send Proposal" → Set
   Salesperson · **Dynamic Proposal Generator** (the four packages, Circle-tiered) ·
   **Add to Circle(s): "Proposal Sent"** · Add to Schedule: "Proposal Follow-Up"
   **[Based-On Date anchor: date added]** - self-managing per the skeleton; "Not a
   Fit" → Add to Marketing Audience · Email Internal(s).
4. **TRIGGER: Proposal Approved** → **Convert to Client** **[Role transition - 
   REQUIRED before any Project exists]** · **Remove from Circle(s): "Proposal Sent"
   + Add to Circle(s): "In Delivery"** · Send Portal Access Invitation Email · Set
   Coordinator (sales → production handoff) · **Generate Document** (booking contract
 - Document Generator, never the proposal machinery) · Add to Schedule: "Contract
   Reminder". **TRIGGER: Document Fully Signed (Contact)** → Remove from Schedule ·
   **On-Demand Invoice Generator** fires (the 30% booking deposit).
5. **TRIGGER: Invoice Generator Paid** (deposit confirmed) → **Apply Project
   Generator** - the production Project materializes with every Task a Relative Date
   swiveling off the "Shoot Date" Custom Field: **-14d** shot-list check, **-2d**
   final-prep Tasks, **0** Shoot Day, **+7d** editing milestones, **+21d** delivery
   **[Based-On Date anchor #1 in action - the date-anchored skeleton verbatim]** ·
   **Apply Folder Generator** (client file tree incl. gallery folder) · (already
   wearing "In Delivery" since link 4) · Fire Form Cannon(s) (shot-list + event-timeline
   Update Forms) · **Add to Schedule: "Shoot Countdown" (Direct Schedule - Custom
   Field date → Direct Schedule)**: -14d "what to expect / shot-list due", -2d final
   confirmations, +1d thank-you. **GATE: link 4's conversion makes this Project
   legal.**
6. **[Delivery + the review round]** Post-production completes → staff delivers the
   gallery: files land in the client's **Shared Folder** (Circle-gated - the
   wristband grants it, removal vanishes it) · Send Email to Target (gallery ready) ·
   **Add to Circle(s): "Gallery Review"** · Add to Schedule: "Review Reminder" (+3d/
   +7d). **TRIGGER: Form Submitted (per answer choice)** on the review Form:
   *Approved* → Remove from Schedule · **Remove from Circle(s): "Gallery Review"** ·
   final-delivery email; *Revisions Requested* → Remove from Schedule · Email
   Internal(s) · Create Note (revision list) · Apply Follow-Up Generator(s).
7. **TRIGGER: Generated Project Completed** (on the Generator - every child covered)
   → **Remove from Circle(s): "In Delivery" + Add to Circle(s): "Alumni"** · Send
   Email to Target (review ask) · Apply Follow-Up Generator(s) (+30/+60/+90 - the
   print/album upsell touches, with Click-to-Trigger order buttons riding the
   package TYPE Circles' Portal Pages) · Add to Marketing Audience (seasonal
   rebooking Drip - next year's shoot re-enters at link 0's Known-Target face).
   **[Reschedule / repeat-shoot rule]** new date = **Set Custom Field Value**
   (re-stamp "Shoot Date") → **Remove from Schedule → Add to Schedule** ("Shoot
   Countdown") → **Apply Project Generator** - packaged as the "Re-Enroll"
   Auto-Template; the Task structure re-anchors on the new field value but the
   Schedule does NOT self-heal without the pair (documented caveat).

## Gates & constraints checklist

- **No Projects before the Client Role** - Convert to Client (link 4) strictly
  precedes Apply Project Generator (link 5). The consult itself creates nothing
  project-shaped.
- **No Circles for Leads / no Portal for Leads** - intake at Prospect (link 0);
  Portal invitation rides link 4.
- **Schedules are Prospect/Client-only - the binding gate** - the "Shoot
  Countdown" Direct Schedule fires after conversion; never move link 5 ahead of
  link 4.
- **Contracts via Document Generator** - the booking contract is a Document.
- **Anchor-type discipline** - booking-passed date → Dynamic Schedule (consult);
  Custom Field date → Direct Schedule (shoot). Never fake one with the other.
- **No invented triggers** - Appointment ×4, Form Submitted per-answer, Proposal
  Approved, Document Fully Signed (Contact), Invoice Generator Paid, Generated
  Project Completed - all documented.

## Configuration notes

- **Intake-Role mechanism caveat:** as in the skeletons - no ladder rung is mandatory
  (documented), but the exact form-intake Role setting isn't pinned down; confirm
  before building link 0 verbatim.
- **Double-booking hygiene is Calendar-native:** bookings stay linked to their
  Appointment Generator (availability/settings propagate) - the niche's "track
  booking dates to avoid double-booking" is configuration, not automation.
- **Negative Relative Dates are the whole point:** -14d/-2d prep exists only because
  the Based-On Date is a future Custom Field value; date-of-generation anchoring
  can't produce them.
- **Open/close pairs:** every Add to Schedule ("Appointment Reminders", "Shoot
  Countdown", "Review Reminder") names its Remove on every exit branch - a delivered
  gallery never triggers another reminder.
- **The remove/re-add re-enrollment rule is this chain's classic failure mode** - 
  a rescheduled wedding silently re-using flagged Schedule steps is the support
  ticket nobody wants. The "Re-Enroll" Auto-Template must be built, not described.

## Template Library shortcuts

- **The production Project Generator + Task Template travel together** - the
  -14/-2/0/+7/+21 Relative-Date skeleton installs instead of rebuilding.
- Booking Form design; shot-list, event-timeline, and review Update Form designs.
- Reminder email copy (-14/-2/+1 set) and gallery-delivery page layouts from the
  Library.

## Author hints (for cross-account sharing)

- **Custom Field REQUIRED:** "Shoot Date" - Contact Public Custom Field, **date
  type**. Recipients re-point (a) the Booking Form's date question, (b) the Project
  Generator's Based-On Date, (c) the Direct Schedule's Based-On Date at it. The
  load-bearing hint.
- **Circles expected:** "Call Scheduled", "Proposal Sent",
  "In Delivery", "Alumni" + "Gallery Review" (STEP) + "Photography" / "Videography" /
  "Full Coverage" (TYPE).
- **Generators expected:** Appointment Generator (consult), Dynamic Proposal
  Generator (4 packages), Document Generator + Contract Template, On-Demand Invoice
  Generator (deposit), Project Generator + Task Template, Folder Generator,
  Follow-Up Generator(s).
- **Schedules expected:** "Appointment Reminders" (Dynamic), "Shoot Countdown"
  (Direct, -14/-2/+1), "Proposal Follow-Up", "Contract Reminder", "Review Reminder",
  "Rebooking Nurture".
- **Auto-Templates expected:** "Qualified - Send Proposal", "Not a Fit", "Re-Enroll"
  (Set Custom Field Value → Remove/Add to Schedule → Apply Project Generator).
- **Assets expected:** the gallery Shared Folder(s) with their Circle grants.


## What stays with a person

- Consultations and quoting.
- The shoot and editing.
- Handling revision requests.

## Next

- [Niche chain index](index.md)
- Related: [niche chain 17, Influencer / Content Creator](niche-17-influencer-content-creator.md)
