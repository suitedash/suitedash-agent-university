# Generic chain 08: Course Cohort

- Purpose: A worked example of a business that delivers structured learning to groups, from enrollment through completion, a certificate, and the next offer.
- Last updated: Tuesday, December 29, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

**Like every chain, this is a best-practice example - gravity, not rails.** A customer's stated process always wins; amputate or reorder steps to match it.

A business sells or delivers structured learning - a signature course, a certification
program, a bootcamp - to groups of learners who move through the material together.
The prospective client buys (or is enrolled), receives the LMS Product and a cohort
experience (Dashboard, Portal Pages, community context), gets nudged along as they
complete modules, earns a certificate at completion, and is routed toward the next
course or a graduation state. The cohort is a Circle: the experience is designed once
around the wristband, and each enrollment wave just adds new members.

## The daisy chain

1. **ENTRY - Checkout Form (paid course).** The prospective client purchases through
   a Checkout Form (the payment-specialized Kickoff Form Variant - purchase + Kickoff
   machinery together). **TRIGGER: Item Purchased** (or the form's own Form Submitted
   Automations) starts the chain. *Alternative doors, all converging at link 2:*
   - **LMS Landing Page** - **TRIGGER: Landing Page - Known Visitor Completes
     Checkout** for recognized contacts; **TRIGGER: Landing Page - Unknown Visitor**
     fires the Onboarding Automations for new faces.
   - **Manual/staff enrollment** - a Team Member applies the enrollment Auto-Template
     in 3 clicks from the CRM Contact Dashboard (phone signups, comped seats,
     corporate bulk seats) - same Automations, per the synonymy principle.
2. **Enrollment Automation set** (the grant half of the pairs):
   - **Grant LMS Product** - the Target becomes Owner; the platform-built "Learn"
     menu follows the assignment automatically.
   - **Add to Circle(s)** - the cohort Circle, e.g., "Cohort - 2026 Spring." The
     cohort experience was pre-created around this Circle: cohort Dashboard
     (Circle-level Dashboard assignment outranks Role), cohort Portal Pages
     (syllabus, resources, session replays - unlimited pages), cohort Menu Items,
     Shared Folders of materials.
   - Optional **Start Page interstitial:** an "orientation" Circle tied to a Start
     Page so the first logins land on a welcome/orientation page instead of the
     Dashboard; an Automation removes that Circle when orientation ends.
   - **Send Portal Access Invitation Email** (if new) + **Send Email to Target**
     (welcome with start date, expectations, first steps).
   - Optional **Add to Checklists** - a pre-flight Checklist (profile complete, intro
     post, materials downloaded); **TRIGGER: Checklist Completed** can fire a small
     reward email.
   - Resulting assets: LMS Product ownership, cohort Circle membership, Portal
     access, orientation path.
3. **In-course momentum - module-completion encouragement.** Configure on the LMS
   structure itself (build-once for every learner):
   - **TRIGGER: Module Completed** → Send Email to Target - encouragement + what the
     next module unlocks; optionally Create Note for the instructor's visibility.
   - **TRIGGER: Lesson Completed** - use sparingly (a nudge at the notorious
     drop-off lesson, not every lesson).
   - *Stall rescue (decision point):* a Trigger Logic condition on an Auto-Template - 
     IF the learner's "last activity" Custom Field date +14 EQUALS Today (a Relative
     Date swiveling +14 off its Based-On Date), fire a re-engagement email and Email
     Internal(s) to the instructor. The daily sweep watches every learner; staff only
     hear about the ones going quiet.
4. **TRIGGER: Course Completed** → the credential:
   - **Generate Document** - the Document Generator merges the learner's name, course,
     and completion date into the certificate blueprint → a finished, personalized
     certificate Document in milliseconds. (Certificates are Documents; never the
     Proposal machinery.)
   - **Send Email to Target** - congratulations with the certificate attached/linked.
   - **Add/Remove Tags** - "Certified: <Course>" for later segmentation.
   - **Email Internal(s)** - notify the instructor/Coordinator of the completion.
5. **Upsell path (decision point - the learner self-selects).** On the cohort
   Dashboard/Portal Page, present the next step as **Click-to-Trigger Button Blocks**:
   - "Enroll in the Advanced Course" → fires an Auto-Template: Grant LMS Product
     (advanced), Add to Circle(s) (next cohort), On-Demand Invoice Generator or a
     Checkout link if payment is due.
   - "Book a strategy call" / "Apply for the mastermind" → fires a different
     Auto-Template: **Dynamic Proposal Generator** for the high-ticket next step - 
     **TRIGGER: Proposal Approved** continues into that sale's chain.
   Each button carries its own packaged Automation set; the learner picks their path
   with one click, and in emails the same buttons work as personalized links that
   fire on that recipient.
6. **TRIGGER: Product Completed** (every Course in the LMS Product done) →
   **graduation Circle transition:**
   - **Remove from Circle(s)** - "Cohort - 2026 Spring" (the close half of link 2's
     Add).
   - **Add to Circle(s)** - "Alumni." Dashboard-swap: the Alumni Dashboard, alumni
     Portal Pages, and alumni Menus replace the cohort experience at next login.
     Alumni stay reachable for future cohorts, affiliate programs, and upsells.
   - **Fire Form Cannon(s)** - course-feedback survey; **TRIGGER: Form Submitted**
     (optionally per answer choice) routes rave reviews toward a testimonial request
     and critiques toward staff follow-up.
   - **Remove from Schedule** any in-course reminder Schedules (the completion-
     cancels half of the self-managing reminder pattern).
   - Resulting assets: certificate, alumni Circle membership, feedback data,
     clean exit from all course-time sequences.

## Gates & constraints checklist

- **Projects only for the Client Role - respected.** No Project Generator appears
  in this chain. If the course includes done-for-you deliverables, convert the buyer
  to the Client Role before proposing **Apply Project Generator** - never at Prospect.
- **Circles only for Prospects/Clients - respected.** The cohort Circle, alumni
  Circle, and Start-Page Circle all require the buyer to enter at (or be converted to)
  Prospect or Client. Design the checkout so a paying learner is never sitting at Lead
  while Circle assignments fire - Leads cannot hold Circle membership, and the
  platform will not deliver the experience.
- **Portal access only for Prospects/Clients - respected.** The Portal invitation
  (link 2) carries the same Role assumption.
- **Schedules target Prospect/Client Roles only - respected.** Any in-course
  reminder Schedule is consistent with the learner's Role.
- **No Subscriber Form / General Form as entry - respected.** Entry is Checkout
  Form, LMS Landing Page checkout, or staff Auto-Template. The feedback survey is a
  mid-workflow form for a Known Target - legitimate.
- **Certificates via Document Generator - respected.** The merge-data Document
  path is the only credential mechanism used; no Proposal terminology leaks in.

## Configuration notes

- **Configure LMS triggers at the structure level.** Module Completed / Course
  Completed / Product Completed Automations set once on the LMS Product cover every
  learner in every cohort - build-once-run-many. Staff variants of the same triggers
  exist if instructors need parallel journeys.
- **The cohort Circle is the re-usable container.** Next wave = new Circle ("Cohort - 
  2026 Fall") pointed at the same Dashboard/Pages pattern, or reuse one "Active
  Learners" Circle if cohorts don't need separation. Decide before building Pages.
- **Open/close pairs:** Grant LMS Product ↔ Remove LMS Product (if access should
  expire - e.g., Trigger Logic on enrollment-date Custom Field + 365); Add to
  Circle(s) ↔ Remove from Circle(s) at graduation; Add to Schedule ↔ Remove from
  Schedule on completion.
- **Re-enrollment (a learner repeating a course) requires remove/re-add** on any
  Schedule-based sequence - scheduled items flag once sent and won't re-fire until
  reset.
- **Dashboard priority logic:** the cohort Dashboard wins via Circle assignment
  (priority 2). If an individual learner ever needs a bespoke Dashboard, individual
  assignment (priority 1) overrides the cohort - document that escape hatch for staff.
- **The "Learn" menu is platform-built** from LMS Product assignment - do not try to
  control it via Circle Menu logic; Circle Menus govern the *rest* of the navigation.

## Template Library shortcuts

- Pull a **course welcome + orientation email set** and a **module-completion
  encouragement series** as Email Templates.
- Pull a **certificate Document Template** (merge fields for name/course/date) for the
  Document Generator blueprint.
- Pull a **course-feedback survey form** to attach as the Form Cannon asset at
  graduation.
- Pull the **cohort Dashboard layout** (progress blocks, upcoming-session blocks,
  resource links) and clone per cohort Circle.

## Author hints (for cross-account sharing)

A recipient account needs annotated: the **LMS Product** structure (Courses → Modules
→ Lessons, and which triggers hang where); the **Circles** ("Cohort - <wave>",
"Alumni", optional orientation Start-Page Circle) with their Dashboard/Portal
Page/Menu assignments; the **Document Generator certificate blueprint** and its merge
fields; the **upsell Auto-Templates** behind each Click-to-Trigger button (including
any Dynamic Proposal Generator for high-ticket next steps); the **stall-rescue Trigger
Logic condition** (which Custom Field holds last-activity date, the +14 Relative Date
offset, and who the internal alert mails); the **feedback form**; and any **reminder
Schedules** with their Based-On Date choices.

## Next

- [Chain index](../index.md)
- [Custom Menus](../../satellites/custom-menus.md)
- [Niche chain 14, Education / School](../niche/niche-14-education-school.md)
