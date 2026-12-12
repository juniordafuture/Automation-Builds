# New lead follow-up

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/new-lead-follow-up.html)**

**Try it live:** [demo form](../demos/new-lead-follow-up.html). Enter your business type and what a lead asked for, and get the instant reply draft plus the follow-up sequence back. Nothing is saved and no email is sent.

## The problem

A new lead is warmest in the first minutes after they ask. If the first answer comes tomorrow, they have usually already called somebody else.

Most small teams do not lose leads because their price or work is wrong. They lose them in the gap between "somebody asked" and "somebody answered," and then again in the quiet days after the first reply when nobody follows up. Silence reads as an answer.

## What the build does

Two automations run in order. Both run inside the client's own Make account.

### Instant reply draft

The moment a lead arrives, the build drafts a personal reply repeating what they asked for in their own words, and holds it for approval. Duplicates are marked and never chased. Leads with missing contact info are flagged for a human instead of guessed at.

### Follow-up sequence and hot lead digest

If the lead goes quiet, the build drafts a check-in on day 1, a helpful nudge on day 3, and a polite close-out on day 6. Four touches total, then the lead is left alone. The owner gets one digest listing only the hot leads that need a human, including high urgency leads who already replied.

## The human check

Nothing with a price, a timeline, or a promise goes out without the owner approving it. In a client version, only a plain acknowledgment may send automatically: thanks, what they asked for, a person will follow up, what time works.

Suppression is absolute. The sequence stops the moment a lead replies, opts out, or is marked won or lost. Duplicates are never chased, and total touches are capped.

## Proof it works

Built and tested December 11, 2026, on a test sheet with thirteen made-up leads, all example.com addresses. The only email the build sent went to the builder's own address.

- Exactly four drafts were created: two instant replies, one follow-up, and one close-out that finished a sequence at four touches.
- Every trap held. The duplicate, the lead with no email, the lead with no recorded ask, the replied lead, the opted-out lead, the won lead, the lost lead, and the finished lead all received no draft.
- The owner digest listed exactly the three hot leads that need a human. A won lead marked hot on purpose was correctly excluded.
- Re-running created no duplicate drafts.

## Honest limits

- The build drafts and organizes. It does not close. A fast acknowledgment buys the owner time, and the owner still has to sell.
- Draft wording is templated from the lead's own ask. It reads personal, but drafts should still be read before approval.
- The hot flag is only as good as the urgency field on the intake form.
- No conversion statistics are claimed. The demo shows the reply and the sequence, not a promised result.

In this portfolio version, sheet tabs stand in for the lead inbox or CRM, so the logic is proven on test data with no real accounts connected. A client version takes leads from the form, inbox, or CRM the business already uses and reads replies back so suppression is automatic. The shape of the flow does not change.

## Who it fits

Realtors, agencies, home services, clinics, and any small team whose leads arrive by form or email and wait for a person to notice. If good leads are cooling off in an inbox nobody watches all day, this build is the watcher.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule. The demo form runs only when a visitor submits it.

Want leads answered in minutes instead of tomorrow? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
