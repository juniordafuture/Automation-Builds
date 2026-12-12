# Timesheet chase

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/timesheet-chase.html)**

Demo form page is in this repo at demos/timesheet-chase.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

Payroll has a hard deadline and a soft input. Most timesheets are in, a few are missing, one is half filled, and somebody spends the day before payroll sending "just checking in" messages. Payday slips, or people get paid on estimates that have to be corrected later.

The hidden cost is the manager's day, every cycle, forever, plus the corrections. And the employees who submitted on time wait on the ones who did not, which teaches everyone the deadline is decorative.

## What the build does

Two automations run inside the client's own Make account, reading status from the timekeeping tool already in use.

### Check and nudge

Status is read fresh on every run, never assumed from yesterday. Missing and incomplete sheets get a polite nudge from wording the owner approved once, on a set rhythm: two days before the deadline, deadline day, and the morning after. Incomplete sheets get a shorter nudge naming the blank days, because the fix is different and the employee deserves credit for the part they did. Three nudges maximum, then a human takes over. A fourth automated nudge does not produce a timesheet, it produces resentment.

Employees on approved leave, terminated, or not scheduled this period are suppressed before any nudge is drafted. Chasing someone on bereavement leave is the kind of error that defines how staff feel about the business.

### Escalate and summarize

After the final nudge, still-missing sheets escalate to the manager in one digest: who is missing, who is incomplete and what is blank, who has no contact details, who is on leave and correctly silent, who is waiting on manager approval, and whose hours need a look. Submitted hours are listed ready for the human who runs payroll, including anyone late but in.

## The human check

The build never edits, approves, or submits hours. It chases the sheet; the employee owns the numbers, the manager approves them, payroll pays them. Those lines do not move. Nudges are private, always, never copied to the team and never mentioning discipline. Escalation reaches the manager as information, not a verdict, because leave and illness look identical to forgetfulness in a spreadsheet.

## Proof it works

Built and tested December 11, 2026, on twelve made-up employees across one simulated payroll cycle.

- The missing employee and the manager both got Nudge 1, 2, and 3 drafts in order, then escalation. The system does not exempt the boss.
- The incomplete sheet got wording naming Thursday blank at every stage, never the missing-sheet wording.
- Approved leave, terminated, and not scheduled were suppressed at every stage and listed correctly in the digest.
- The employee who submitted after Nudge 1 got no Nudge 2. The fresh status check is the trap this build had to pass, and it did.
- The late submission stopped the chase and showed in the digest as late but in. The 26-hour day was flagged for a look, hours unchanged.
- Re-runs duplicated nothing, the digest sent once, and no hours value was modified by any run.

## Honest limits

- If the timekeeping data is wrong, the chase is wrong with confidence. Setup includes one cycle of watching the build against reality before trusting it.
- Some employees will always need a human conversation, not a third nudge. The build makes sure that conversation happens early and informed.
- Nudge wording is templated from text the owner approves once, not AI-written fresh. A chase message should sound the same and stay polite every cycle.
- Pay timing rules vary by place. The build chases paper to a deadline the owner sets; it does not advise on payroll law.

In this portfolio version, sheet tabs stand in for the timekeeping system. A client version connects to Deputy, Homebase, QuickBooks Time, or the spreadsheet the team already fills in, and sends approved nudges from the manager's own email.

## Who it fits

Any hourly team: trades, clinics, retail, hospitality, nonprofits with part-time staff. The buyer is whoever runs payroll and currently runs the chase by hand.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule. The demo form is live and only runs when a visitor submits it.

Want this running for your team? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
