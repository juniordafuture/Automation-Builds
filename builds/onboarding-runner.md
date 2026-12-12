# New hire onboarding runner

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/onboarding-runner.html)**

Demo form page is in this repo at demos/onboarding-runner.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

A small team hires someone, everyone is pleased, and then day one arrives with no laptop ready, no accounts created, no paperwork sent, and nobody sure who was supposed to do what.

The hidden cost is not the scramble itself. It is the first impression. A new hire who spends week one waiting on logins and chasing forms quietly decides this place is disorganized, and the business pays for that in early turnover and a slow ramp. The second hidden cost is owner time: onboarding steps live in the owner's head, so every hire triggers the same round of remembering, texting, and apologizing.

## What the build does

Three automations turn onboarding into a checklist that runs itself. All three run inside the client's own Make account.

### Generate the checklist

When a hire is confirmed, the build pulls the step template for their role type and writes one task per step, each with a named owner and a due date counted from the start date. Ordering equipment lands five days before day one. The first week check-in lands five days after. The welcome message is drafted from owner-approved wording and held for the owner to personalize and send.

### Chase the steps

Every day, open tasks due today or overdue get a reminder draft addressed to the staff owner, stamped so the same reminder never repeats the same day. Tasks overdue by more than two days are marked Blocked. A task with no owner email is flagged unassigned instead of failing quietly. Reminders go to staff only, never to the new hire.

### One owner digest

The owner gets one short list: hires starting in the next seven days, blocked tasks, unassigned tasks, tasks due today, and checklists that are fully complete. Blockers surface before day one instead of during it.

## The human check

The owner approves the step template and the welcome wording once. Nothing is ever sent to the new hire automatically. The build never creates accounts, orders equipment, or touches payroll. It tracks that a person did those things, and marking a task Done is a human act. A blocked task escalates to the owner, not around them. If a hire falls through, marking them Withdrawn stops the chaser and the digest for their tasks.

## Proof it works

Built and tested December 11, 2026, on a test sheet with five made-up hires, two templates, and eleven seeded tasks, all example.com addresses. The only email the build sent went to the builder's own address.

- The office hire starting in seven days got exactly 8 tasks with due dates spread from five days before to five days after the start date, plus a held welcome draft. The hire starting in thirty days got tasks generated and zero reminders, because nothing was due yet.
- The two tasks overdue by three and four days went Blocked with held reminder drafts. The task with a missing owner email flagged unassigned with no reminder drafted. The done task, the already-reminded task, and the withdrawn hire's tasks were all left alone.
- The owner digest listed both hires starting within seven days, the three blocked tasks, the unassigned task, the task due today, and the fully complete checklist. The withdrawn hire was correctly absent.
- Running all three parts again generated no duplicate tasks, drafted no new reminders, and sent no second digest.

## Honest limits

- The build tracks steps; it cannot do them. If nobody orders the laptop, the digest will say so clearly, but the laptop still is not ordered.
- Task owners have to mark tasks Done. A team that will not update a sheet gets reminders about work already finished, which trains people to ignore the digest.
- The template is only as complete as the owner makes it. The build cannot know about a step nobody wrote down.
- Drafts are templated from approved wording, not AI-written. Onboarding messages should say the same approved thing every time.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real accounts connected. A client version feeds new hires from their hiring form or applicant tracker, reminds staff by Gmail or Slack, and uses the client's real steps in their own words.

## Who it fits

Growing small teams that hire a few people a year and have no HR staff: trades, clinics, agencies, retail, nonprofits. If the owner is currently the onboarding process, this build is the checklist that replaces their memory.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

Want day one ready before it arrives? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
