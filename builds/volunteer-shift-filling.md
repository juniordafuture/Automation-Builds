# Volunteer shift filling

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/volunteer-shift-filling.html)**

Demo form page is in this repo at demos/volunteer-shift-filling.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

A nonprofit, church, or event crew runs on volunteers, and the schedule lives in one coordinator's texts and memory. Every week the same scramble: who is available, who already worked two weekends in a row, which shift still has nobody.

The hidden cost is not the coordinator's evening. It is the shift that goes unfilled, the program that runs short-staffed, and the reliable volunteer who quietly burns out because they are the only name the coordinator can think of under pressure. Volunteers who feel overused or chaotically scheduled stop showing up.

## What the build does

Three automations run in order, weekly, after availability responses come in. All three run inside the client's own Make account.

### Draft the roster

Each availability response becomes a candidate for the shifts that person picked, ordered by fewest shifts worked in the last four weeks, so rested volunteers are proposed first. Before deciding on anyone, the build re-reads the current assignments, so the counts already include every pick made earlier in the same run.

Assignments are written as Proposed, never Confirmed. Shifts it cannot fill are marked Gap with the open spots counted, early enough to do something about them.

### Fill the gaps

Volunteers who said "ask me if needed" are proposed for gap shifts in fairness order, one ask per person at a time. The ask message is drafted from the coordinator's approved wording and held in the sheet. Nobody is contacted by the automation.

### Coordinator digest

One email: shifts fully proposed, gaps with proposed fills, assignments awaiting approval, volunteers at their weekly maximum, and anyone who has not responded to the availability ask. A quiet week sends an all-clear instead of silence, so the coordinator knows the build ran.

## The human check

The coordinator approves the roster before any volunteer is told anything. Proposed is not Confirmed. Ask messages are drafts, because the ask lands better from a person the volunteer knows.

The rules are hard, not preferences:

- Nobody outside the availability they stated.
- Nobody past the weekly maximum, even if a shift stays a gap.
- Nobody in two places at once.
- Nobody in a role they do not fill.
- A paused volunteer is never proposed, even if they submitted availability.

An honest gap the coordinator can work on beats a roster that burns people out.

## Proof it works

Built and tested December 11, 2026, on a test sheet with fourteen made-up volunteers and six shifts needing two people each, all example.com addresses. The only email the build sent went to the builder's own address.

- Four shifts fully proposed, nine assignments held for coordinator approval.
- Two honest gaps. Saturday cleanup had one person available, so the gap fill proposed the rested ask-me volunteer with a draft ask held. The Sunday driver shift had available volunteers without the driver role, so it stayed a gap instead of getting a wrong-role assignment, and the one ask-me driver was proposed for it.
- The burnout trap held. Two volunteers already at the weekly maximum were skipped for the Sunday shift, with the reason written in, and rested volunteers were proposed instead.
- No double-booking. The volunteer available for two overlapping Saturday shifts was proposed for one and skipped for the other, with the overlap named.
- A paused volunteer who submitted availability was never proposed.
- Three non-responders were named in the digest for a personal check-in, never silently assumed unavailable and never proposed.
- Re-runs changed nothing. No duplicate assignments, no duplicate gap proposals, no second digest.

## Honest limits

- The build can only schedule people who respond. Thin responses mean honest gaps, and fixing response rates is a human job.
- Fairness counts are only as good as the history in the sheet. They sharpen over the first month.
- The draft is a strong starting point, not a perfect schedule. Coordinators know things the sheet does not, which is why approval is built in.
- No AI drafting. Ask wording is the coordinator-approved template with the name and shift filled in.
- Texting volunteers directly would need a paid messaging tool in most setups. The free version drafts the asks for the coordinator to send.
- The demo form is a capacity preview from your numbers, not a real roster match. It says so plainly.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real accounts connected. A client version takes availability from the form the coordinator already sends and keeps the roster in the sheet they approve.

## Who it fits

Nonprofits with recurring shifts, churches, food programs, shelters, community events, and youth leagues. If one coordinator rebuilds the schedule by hand every week and the same reliable few absorb every gap, this build drafts the fair roster and names the gaps while there is still time to fill them.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule, and no volunteer is ever contacted by the automation.

Want a roster draft waiting for your approval every week? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
