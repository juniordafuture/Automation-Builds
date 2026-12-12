# Applicant screening and scheduling

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/applicant-screening.html)**

Demo form page is in this repo at demos/applicant-screening.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

A small business posts a job and the applications sit unread while the strongest people get hired somewhere else. The owner means to read the pile properly, so the pile waits a week. The second cost is silence. Applicants who never hear back tell people, and the next posting gets fewer and weaker applications.

This build does not hire anyone. It turns the pile into a shortlist the owner can decide on in minutes, with a reply drafted for every applicant so nobody gets silence.

## What the build does

Two automations run in order, inside the client's own Make account.

### Score and draft

Every new application is checked against the must-haves in the posting. Each must-have is recorded as met with a concrete claim, claimed with no specifics, not mentioned, or contradicted. The build writes an evidence summary, a match count, the missing information, a suggested next step, and a held draft reply.

Repeating the posting words back does not count. A must-have needs a concrete claim, such as years or an action, before it scores. Brevity is not penalized. A three-line application that states all three must-haves scores the same as a long one.

### Shortlist digest

The owner gets one digest showing every scored applicant: suggested interviews, maybes with the missing information named, suggested not-a-fits, and possible duplicates held for a check. Nobody disappears into a filter the owner never sees.

## The human check

This build has the strictest checkpoint on the shelf, on purpose.

The automation may sort, summarize evidence against the stated must-haves, and draft. It never rejects anyone, never advances anyone, and never emails an applicant. Every advance or decline decision is a human decision.

Only the stated must-haves are checked. Names, schools, employment gaps, and protected characteristics or proxies are not scored. Not mentioned means missing information, never a failure. An empty application gets a draft asking for details, not a rejection. Every reply, including the polite no, waits for owner approval, and the owner can override any suggestion.

## Proof it works

Built and tested December 11, 2026, on a test sheet with ten made-up applications for a fictional front desk coordinator role, all example.com addresses. The only emails sent went to the builder's own address.

- Nine applications scored. The clear match, the strong-but-short application, and the overqualified applicant each matched 3 of 3 and were suggested Interview, with the overqualified row flagged so the owner decides with eyes open.
- The partial match and the career changer matched 2 of 3 and were suggested Maybe, with a draft asking about the one missing item.
- Cannot work weekends was caught as a contradiction and suggested Not a fit, with the polite-no draft held, not sent, and the applicant still shown in the digest.
- The keyword stuffer matched 0 of 3. Every must-have showed as claimed with no specifics, and the draft asks for years, duties, availability, and tools.
- The empty application matched 0 of 3 and was asked for details, not rejected.
- The duplicate was flagged, shown separately in the digest, and given no second reply.
- The already-decided application was untouched. No owner decision was written by the automation on any row.
- Digest counts verified: 9 scored, 3 suggested interviews, 4 maybes, 1 suggested not-a-fit, 1 duplicate held. Quiet re-runs sent nothing after an empty-result counting defect was found and fixed.

## Honest limits

- This version uses transparent keyword rules only. No AI model was called. The rules are narrower than a person reading the application, so unusual wording can land as not mentioned. That triggers a question and a human decision, never a rejection.
- The build reads what applicants wrote. It cannot verify that claims are true.
- The shortlist is a reading order based on the listed must-haves, not a ranking of worth.
- Automated screening of people carries legal and fairness risk if it is used to reject. That is why this build never rejects, never advances, and never hides anyone. Owners should still review decisions for consistency and get qualified advice on hiring obligations.
- Resume files need a text extraction step in a client version. This version uses pasted text.
- Duplicate checking matches email address only.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real accounts connected. A client version takes applications from a form, a shared inbox label, or an applicant tracker export, and replies go out only after the owner approves each draft.

## Who it fits

Small businesses hiring without an HR department: trades, clinics, retail, restaurants, small offices, and nonprofits. It fits any role where the posting lists concrete must-haves, such as a license, years of experience, a skill, or availability.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule, and nothing emails an applicant ever without a human approving it first.

Want your applicant pile turned into a shortlist you decide on in minutes? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
