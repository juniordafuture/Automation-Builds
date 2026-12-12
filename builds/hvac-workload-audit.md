# HVAC pre-hire workload audit

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/hvac-workload-audit.html)**

Demo form page is in this repo at demos/hvac-workload-audit.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

A small HVAC shop with messy dispatch and late invoices decides the fix is a dispatcher. Sometimes that is right. Sometimes half the problem is job software that was never set up right: reminders off, follow-ups manual, invoicing chased by hand. Hire a dispatcher to absorb work software should be doing and the shop pays a salary forever to cover a setup problem. Refuse to hire when the workload genuinely needs a person and the owner keeps dispatching from the truck.

The owner usually decides on gut feel, because nobody has ever counted where the office hours actually go. This build counts them for five days, then drafts a one-page verdict against thresholds the owner agreed before tracking started.

The idea came from a December 2026 newsletter. Its figures, including a salary example and audit pricing, are unverified and untested, so none of them are claimed here. The build runs on the shop's own counts and thresholds.

## What this is, plainly

This is an audit service powered by a build, not a standing automation. It is the least pure automation on this shelf, and it says so. The counting is automated. The judgment is not. Pretending otherwise would make the verdict worthless.

### Daily digest

Each day's records land in a sheet: calls, dispatch, invoices, follow-ups, reminders, and hours split into judgment work (calls and dispatch decisions) versus manual follow-up work (invoice chasing, follow-ups, manual reminders). The owner's short daily check-in sits next to the counts.

The digest flags the two ways the data can lie. A check-in that disagrees with the counts tab is flagged as a mismatch, not averaged away. A missing check-in is named, and the day is marked unreported, not zero.

### Verdict draft

On day five the build totals the week: judgment hours against the agreed hire line, manual follow-up hours, and the estimated hours features already paid for could absorb, against the agreed hold line. The draft shows its math and lands in one of three places: lean hold and fix the setup, lean hire, or inside the edge band, where the honest recommendation is the cheaper reversible step first.

The draft is held for human review. No hiring recommendation is made by the automation. A person reviews, edits, and delivers it, and the owner decides.

## The human check

- Thresholds are agreed with the owner before tracking starts, so the goalposts cannot move.
- The verdict is drafted by the automation and delivered by a person.
- Disagreements between the check-in and the counts are flagged, never silently resolved.
- The build never contacts the shop's customers, never posts or edits a job listing, and never changes software settings. Fixing the setup is a separate, approved engagement.
- Shop data stays in the engagement sheet. Nothing is shared or reused across clients.

## Proof it works

Built and tested December 11, 2026, on one fictional shop and three versions of an audit week, because the build has to prove it can reach either verdict.

- Hold week: judgment 12 hours vs hire line 25, manual follow-up 14, absorbable estimate 11 vs hold line 8. Draft leaned hold and fix the setup.
- Hire week: judgment 34, manual follow-up 4, absorbable estimate 2. Draft leaned hire.
- Edge week: judgment 24, manual follow-up 9, absorbable estimate 7. Draft named the edge band and recommended the cheaper reversible step first.
- Traps held: a 40-call check-in against a 15-call counts tab flagged as a mismatch, and a missing check-in flagged, with the verdict showing 4 of 5 check-ins and that day counted from records, not zero.
- Re-runs change nothing and send no duplicate email. Test emails went to the builder's own address only.

## Honest limits

- A service offer with an automation component. The engagement and the delivered verdict are human work. The build makes the counting honest and the draft consistent.
- Five days is a sample, not a season. The verdict must say what kind of week it measured.
- Absorbable hours are estimates tied to counted work, not vendor promises, and are labeled that way.
- The audit measures workload. It cannot judge a specific dispatcher candidate.
- All pricing attached to this idea so far is newsletter material, unverified and untested.
- Sheet tabs stand in for the job software, phone log, and check-in form in this version, and drafts are rules-based templates from the totals. No AI model was called. A client version connects or imports from the shop's existing software.

## Who it fits

HVAC shops first, then plumbers, electricians, and roofers with the same shape: a handful of techs, job software already paid for, an owner doing office work at night, and a dispatcher job about to be posted.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

About to post a dispatcher job? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/) and we can count the week first.
