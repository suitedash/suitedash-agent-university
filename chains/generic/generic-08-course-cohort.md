# Generic chain 08: Course Cohort

- Purpose: A worked example of a business that delivers structured learning to groups, from enrollment through completion, a certificate, and the next offer.
- Last updated: Sunday, December 27, 2026 (Eastern)

This is an example. The owner's specific needs win. Keep, shorten, reorder, or drop any step to match how the business actually works.

## When this chain fits

A signature course, certification program, or bootcamp delivered to learners who move through together. Learners enroll, receive the LMS Product and a cohort experience, get encouragement as they progress, earn a certificate, and are offered the next step.

## Example setup

1. **Entry.** A Checkout Form, with Item Purchased starting the chain. Other doors: an LMS Landing Page checkout, for known or unknown visitors, or staff applying an enrollment Auto-Template for phone signups, free seats, or company seats. All lead to the same enrollment.
2. **Enrollment.** Grant the LMS Product, which makes the "Learn" menu appear. Add the learner to a cohort Circle, such as "Cohort Spring 2027", which carries the cohort Dashboard, Portal Pages, menu items, and Shared Folders. Optionally use an orientation Circle tied to a Start Page. Remove the orientation Circle when orientation ends. Send the portal invitation if the learner is new, and a welcome email, and optionally a pre-course Checklist.
3. **Progress.** On Module Completed, send encouragement and say what comes next. Use Lesson Completed sparingly, for a known drop-off point. For learners who go quiet, a Trigger Logic condition can check a last-activity date Custom Field plus 14 days and email the learner and the instructor.
4. **Course completed.** Generate a certificate with the Document Generator, send congratulations, and alert the instructor.
5. **Next step.** Offer buttons such as "Enroll in the advanced course" or "Book a strategy call", each running its own Auto-Template. The advanced course grants the next LMS Product. A higher-priced next step can start the Dynamic Proposal Generator.
6. **Product completed.** Remove the cohort Circle, add "Alumni", send a feedback Form by Form Cannon, and remove any course reminder Schedules.

## Rules this example respects

- Learners must be Prospects or Clients before cohort Circles, portal access, or Schedules apply.
- Certificates are Documents, made with the Document Generator.
- If the course includes done-for-you work, the learner must be a Client before a Project is created.

## Setup notes

- Set LMS triggers on the LMS structure so they cover every learner.
- Decide whether each wave gets its own cohort Circle or all learners share one.
- The "Learn" menu follows LMS Product assignment and is not controlled by Circle menu rules.
- An individual Dashboard assignment overrides the cohort Dashboard.

## Next

- [Chain index](../index.md)
- [Custom Menus](../../satellites/custom-menus.md)
- [Niche chain 14, Education / School](../niche/niche-14-education-school.md)
