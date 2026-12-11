# Build 3: Donor thank-you drafts

<!-- DEMO LINK PLACEHOLDER: replace this line with the live demo form link when the demo page is published. -->

## The problem

Donor thank-you letters that arrive late or read generic quietly shrink next year's giving. The work is heavy too: a development manager writing about 120 thank-you letters a month by hand, at roughly 12 minutes each, is spending about 24 hours a month on them and can still end up weeks behind. Those figures come from interviews during training coursework and are reported, not independently measured.

Every letter needs the right name, the right amount, and the right fund, so it cannot simply be blasted out by a template with no check.

## What the build does

New gifts land in a sheet with status New. The build reads only those rows and sorts each one into one of three paths. Both parts run inside the organization's own Make account.

### Draft and hold

A valid gift gets a personal draft written from the row: the donor's first name, the exact gift amount, the gift date, and the designation the gift supports. A first recorded gift gets a welcome as a new supporter. A repeat donor gets a short acknowledgment of their continued support. The draft lands in a review queue with status Draft - review and a CHECK BEFORE SENDING list naming the name, amount, date, designation, and email to verify.

A large gift, at or over a threshold the organization sets, still gets a draft, but it is flagged for a personal touch. The check list tells the reviewer to add a handwritten note or a call before sending.

### Flag, do not guess

A gift with a missing fact gets no draft at all. Missing amount, missing first name, or missing designation flags the row with the reason written in plain language, so a person can fix the data instead of guessing. An anonymous gift is flagged for personal handling rather than drafted. A duplicate gift row, one whose Gift ID already has a draft, is flagged and never produces a second draft.

A second, summary step counts what is waiting: drafts awaiting review, large gifts flagged for a personal touch, and gifts flagged with no draft. It writes one report row and emails the summary to the owner.

## The human check

The build never sends a thank-you. Not when a draft is created, and not when a draft is marked Approved. Sending stays a human action, from the human's own email, after they read the draft and the check list. The status column makes the queue visible: New, Draft - review, Flagged - personal touch, Approved, Sent. A missing donor email does not block drafting, but the check list says so in plain words: do not send until an email address is added.

Routine drafting runs on its own. Exceptions wait for a human.

## Proof it works

Built and tested December 11, 2026, on a test sheet with ten made-up gift rows, all example.com addresses, a fictional organization, and a fictional signer. The only email the build sent was one summary to the builder's own address.

- Four drafts created and held for review, each with the right name, amount, and designation: a $50 first gift to the General Fund, a $250 repeat gift to the Food Pantry that acknowledged continued support, a $100 Youth Programs gift with no email on file, and a $1,000 Scholarship Fund gift.
- The missing-email draft was held with the check list flagging the missing address. The $1,000 gift, over the $500 test threshold, was flagged for a personal touch instead of sitting in the normal queue.
- Four bad rows correctly got no draft: a gift with the amount missing, an anonymous gift, a duplicate row repeating an already drafted Gift ID, and a gift with the designation missing. Each was flagged with its reason.
- Rows that were not New were left alone, including a pre-existing Approved draft. The build did not send it. There is no send step to trigger.
- The summary reported 3 drafts awaiting review, 1 flagged for a personal touch, and 4 gifts flagged with no draft, matching the sheet.
- Re-running the drafting step created no duplicate drafts and changed nothing.

Time saved is an estimate, not a measured result. If review takes about 3 minutes a letter instead of about 12 minutes writing from scratch, 120 letters a month drops from about 24 hours to about 6. That holds only if review time actually stays near 3 minutes, which a real team would need to time on its own batch.

## Honest limits

- Draft wording comes from an AI step and varies run to run. That is why every draft carries a check list and waits for a human. The build constrains the facts it may use, but the reviewer is the guarantee.
- Duplicate protection keys on Gift ID. Two rows for the same real gift under different IDs would each get a draft, and the reviewer would catch it at the check list.
- The large-gift threshold is a setting, not a judgment. Each organization sets the amount that deserves a personal touch.
- Amounts appear as entered in the sheet. A client version should format currency to the organization's style.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real donor records connected. A client version pulls new gifts from the donor platform or CRM the organization already uses, writes drafts back to a review queue, and keeps the same approval hold. The shape of the flow does not change.

## Who it fits

Any nonprofit where one person writes donor thank-yous by hand and the queue keeps growing: development staff, executive directors at small organizations, and teams where late or generic letters are a known worry.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule, and no thank-you is ever sent by the build.

Want donor thank-yous drafted and held for your review? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
