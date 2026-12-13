# Grant deadline and report tracker

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/grant-deadlines.html)**

**Try it live:** [demo form](https://juniordafuture.github.io/Automation-Builds/demos/grant-deadlines.html). Enter a funder name, a deadline, and an amount range, and get back the warning schedule, the go or no-go decision date, and a sample requirements checklist with internal due dates counted back. Nothing is saved and no email is sent.

## The problem

A small nonprofit runs on grants, and grant deadlines are unforgiving. Miss one by a day and the money is gone for a year. The hidden cost is the grant the organization qualified for and never applied to because nobody saw the deadline in time, and the grant applied to in a panic with weak numbers and missing attachments.

Deadlines live in funder portals, old emails, and the memory of whoever wrote the last application. When that person leaves, the calendar leaves with them.

## What the build does

Three automations read one register of every grant opportunity, deadline, and requirement.

### Checklist

When a grant is marked Pursuing, the build generates a requirements checklist from a standard template: narrative, budget, financials, board list, letters of support, attachments check. Each item gets an internal due date counted back from the deadline, so overdue pieces surface weeks early instead of deadline week.

### Warnings

Staged warnings fire at 60, 30, 14, and 7 days before the deadline, each stage once. At 60 days the warning asks the go or no-go question directly, while there is still time to do the application properly or walk away on purpose. Report deadlines on awarded grants ride the same register, because winning creates the next set of dates people miss. A deadline that passes with the status still open escalates to the owner.

### Digest

The owner gets one digest: warnings issued, decisions awaiting go or no-go, overdue checklist items, opportunities with no owner, and rolling deadlines listed apart, never warned on a fake date.

## The human check

The go or no-go decision is a human decision, always. The build asks early and records the answer. It never submits anything to a funder, never creates a portal account, and never emails a funder. Passing on a grant is recorded as a decision, not a failure, and stops warnings. Application content is human work. The build tracks pieces and dates.

## Proof it works

Tested December 12, 2026 on a made-up register: eight opportunities with invented funders and example.com addresses, run date fixed at December 11, 2026.

- Six checklist items generated for the pursuing grant, with budget and financial statements already past their internal dates and named overdue in the digest.
- Warnings fired exactly as designed: 60 day go or no-go with the grant stamped awaiting decision, 30 day on the pursuing grant, 7 day on the ready grant, 30 day on the awarded grant report deadline.
- Passed, rolling, and submitted grants stayed silent. The unowned opportunity got no repeat warning and was named unowned in the digest. Rolling was listed apart, never warned on a fake date.
- Re-running the checklist and warnings repeated nothing. The demo was verified with a valid deadline, a past deadline, and invalid input.
- Two digest defects were found in testing and fixed: a warnings count that read half the true number, and repeat digest emails on quiet re-runs. A final quiet re-run sent nothing. Work scenarios are off, the demo form is live, and nothing emails on a schedule.

## Honest limits

- Warning text in this version is templated from the register fields, not written fresh by AI. It can only say what the register holds.
- The build tracks deadlines the organization enters. It does not find new grants.
- Eligibility judgment stays human. The build cannot tell whether a program fits a funder priorities.
- A checklist makes an application complete, not good. The build protects the calendar. The writing still has to win.
- Rolling deadlines do not fit date math. They are listed apart and still need a human glance at the digest.

In this portfolio version, sheet tabs stand in for funder portals and old email threads, with invented funders only. A client version seeds the register from the organization grant list and sends warnings from the client mailbox to grant owners. The shape of the flow does not change.

## Who it fits

Small and mid-sized nonprofits without a full-time grant writer: community programs, arts groups, shelters, youth organizations, clinics. If one person currently is the grant calendar, this build is the calendar that does not leave when they do.
