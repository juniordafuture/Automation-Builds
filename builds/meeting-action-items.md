# Meeting notes to action items

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/meeting-action-items.html)**

Demo form page is in this repo at demos/meeting-action-items.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

Decisions get made in meetings and then evaporate. Someone said they would send the proposal, check the numbers, call the vendor. Two weeks later the same item is on the agenda again, because nobody wrote it down where it would be seen.

Plenty of tools take meeting notes, and this build does not pretend otherwise. Note-taking is not the problem. The problem is the follow-through: the repeated meeting, the work waiting on a step nobody owns, and the quiet loss of trust when commitments made out loud turn out to mean nothing. This build is the chase, not another notebook.

## What the build does

Two automations run inside the client's own Make account.

### Extract and hold

Meeting notes arrive as structured lines, one item per line: a decision, an action with an owner and due date (or an explicit unassigned and none), or an open question. Each item lands in the tracker as Unconfirmed, with the exact source line attached, so anyone can check it against the words that were actually written.

An action with no owner named is flagged, never guessed into a name. An action with no date is flagged, never invented into a deadline. An owner who is not on the team list is flagged for a spelling check. Discussion lines without a tag are ignored, and an exact duplicate line extracts once.

### Confirm and digest

A named human confirms items. Only confirmed items are tracked. The weekly digest lists what is overdue first, what is due in the next seven days, what was completed, and any unconfirmed items past expiry, listed once as needing a decision and then dropped. Decisions are listed with their meeting dates, so a newer decision that contradicts an older one is visible. The build reports the contradiction. People resolve it.

## The human check

Nothing becomes a tracked commitment until a named human confirms it, and the build never chases anyone about an unconfirmed item or marks anything complete. Owners mark their own items done. A system that invents assignments destroys trust within one meeting. The confirmation step is what makes the digest worth reading.

## Proof it works

Built and tested December 11, 2026, on a test sheet with three fictional meetings and seeded tracker items. The only email the build sent went to the builder's own address.

- A clean meeting extracted exactly five items, owners and dates exact, and an untagged discussion line was ignored.
- A messy meeting extracted exactly six unique items: the unassigned and undated item flagged twice with nothing invented, the hypothetical filed as a question, work already done filed as a decision, a duplicated line extracted once, an off-list owner flagged, a dateless action flagged instead of given a deadline.
- Re-running extraction changed nothing.
- The digest counted exactly one overdue, one due this week, one completed, and one unconfirmed past expiry, which was listed once and then dropped with the reason in its row. Both contradicting decisions were on record with their dates.

## Honest limits

- Extraction in this version is rules-based from structured note lines. No AI call is made, so free-form transcripts are not parsed and nothing is inferred. That is also the safeguard: an owner or date that was not written down cannot be invented. A client version can add AI extraction from transcripts, and the confirmation step stays either way.
- A reworded duplicate is caught at confirmation. Only an exact duplicate line dedupes automatically.
- It cannot fix a meeting where nobody commits to anything. It will faithfully extract open questions, but the fix there is facilitation, not automation.
- Teams with a disciplined task system already may not need this. The value is for teams whose commitments live in the air between meetings.

In this portfolio version, sheet tabs stand in for the real systems and the digest goes to the builder only. A client version pulls notes from the meeting tool the team already uses, sends the digest to the team before the next meeting, and can push confirmed items into their task tool. The shape of the flow does not change.

## Who it fits

Small teams, nonprofits, agencies, and boards that meet weekly and leave with more intentions than records. The buyer is the person who runs the meeting and is tired of being the only memory the team has.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

Want the follow-through running on your meetings? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
