# Job photo log and client update

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/job-photo-log.html)**

## The problem

Contractors, cleaners, and property managers finish work in places the customer never sees, then argue about it later from memory. The customer says the damage was already there or the corner was never cleaned, the crew says it was done right, and the business eats the callback, the refund, or the bad review because nobody can show what the job looked like when the crew left.

The photos usually exist. They are scattered across crew phones, text threads, and camera rolls, unnamed and unfindable by the time anyone needs them.

## What the build does

Three automations run in order, inside the client's own Make account.

### Intake

Each crew submission is filed under its job with a consistent name, job ID plus photo type plus date, and written to the photo log. A submission with an unknown job ID or a missing photo type is held in a Needs sorting list instead of filed wrong. The same photo submitted twice is logged once and the duplicate is noted. Nothing is ever deleted.

### Completeness check

Every job marked Work complete is checked for at least one Before and one After photo. A job missing either side is flagged to the owner the same day, while the crew may still be able to retake. Jobs with a full set are marked Ready for pack. Future jobs stay silent. A scheduled job is not an incomplete job.

### Completion pack

For Ready jobs, the client update is drafted from the log: job summary, dates, crew, and the photo record in order. The pack is never sent by the build. The owner approves, edits, and sends it, or keeps it on file for disputes. The owner also gets one summary: packs ready, jobs missing a side, submissions needing sorting, duplicates noted.

## The human check

Nothing reaches a customer automatically, because photos can show things that need context, other customers' property, or a crew member who did not agree to be in a marketing shot. Needs sorting photos are never guessed into a job. A misfiled photo is worse than an unfiled one when a dispute comes. The log tracks jobs and photo completeness, not crew location or hours. It is a record, not a surveillance tool.

## Proof it works

Built and tested on made-up data: six fictional jobs and fourteen crew submissions, with the expected result written down before the run. Intake filed 11 submissions under consistent names, held 2 in Needs sorting (an unknown job ID and a missing photo type, neither guessed into a job), and noted 1 duplicate without filing it twice. The completeness check marked the full-set job Ready for pack, flagged one job missing its Before photos and one missing its After photos the same day, and left in-progress and scheduled jobs silent. The pack step drafted one client update, held for owner approval, and sent the owner one summary: 1 ready, 2 missing a side, 2 needing sorting, 1 duplicate noted. Nothing was sent to a customer. Re-running everything filed nothing twice and sent no second summary.

## Honest limits

- This is simple automation, and it is presented that way. The value is the same-day missing-photo flag and a held client update drafted from the log, not photo magic.
- The build cannot make crews take photos. It makes missing photos visible the same day instead of at dispute time, which is when the habit actually changes.
- Photo type and job ID come from the crew's submission. A mislabeled photo files neatly in the wrong place, and the completeness check will trust the label. Spot checks by the owner remain part of the deal.
- The build checks presence, type, date, and duplicates. It cannot judge whether a photo proves the work was done well.
- Storage grows. A busy crew generates real volume, and the client's Drive plan has to hold it.

In this portfolio version, sheet tabs stand in for the real systems, with placeholder photo records instead of real photos. A client version connects the intake the crew will actually use, a form with photo upload, a shared Drive folder, or a designated email address, and stores photos in the client's Drive, one folder per job.

## Who it fits

Contractors, cleaning companies, property managers, landscapers, and movers whose work happens on someone else's property, where the owner fields the dispute calls and currently asks the crew to scroll their phones.

## Status

Built and tested end to end on made-up data, December 2026. Demo form live. Work scenarios off, nothing emails on a schedule.

Want a photo record that assembles itself? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
