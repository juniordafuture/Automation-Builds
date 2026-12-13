# Quote follow-up

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/quote-follow-up.html)**

**Try it live:** [demo form](https://juniordafuture.github.io/Automation-Builds/demos/quote-follow-up.html). Enter your business type, a quote amount, and how many days ago the quote was sent, and get the follow-up draft for that age of quote. Nothing is saved and no email is sent.

## The problem

Most quotes die of silence, not price. You send the quote, hear nothing, and mean to follow up. Following up feels pushy, the week fills with paying work, and by the time you remember, the customer has hired somebody else.

The quote was never rejected. It was abandoned, by both sides. And nothing in the business ever reports it, because there is no error message for a quote nobody chased. The pipeline looks quiet, when part of it is sitting in sent mail going cold.

## What the build does

Two automations, both running inside the client's own Make account.

### Follow-up drafts, by quote age

The build watches sent quotes and drafts the follow-up that is due, firmer as the quote ages:

- **Day 3, gentle check-in.** Confirm the quote arrived, ask whether they have questions, no pressure.
- **Day 7, helpful.** Offer to walk through the scope or options, ask what would help them decide.
- **Day 14, firmer.** Ask directly whether they would like to move forward, or whether timing has changed.
- **Day 21, final close-the-loop.** Last check-in, door stays open, wish them well.

Every draft is held for the owner to review and send, with a check list attached: customer, job, amount, expiry, touch number. Large quotes are flagged for a personal touch, because a call from the owner beats an email on big quotes. Expired quotes, duplicates, and quotes missing details are flagged with the reason instead of drafted. A quote that uses all four touches is marked cold for the owner after a 7 day grace period, not chased forever.

### Owner digest

One short email listing only what needs a decision: drafts awaiting review, large quotes flagged for a personal touch, cold quotes, and quotes flagged with no draft. No dashboard to check, no noise.

## The human check

Drafts are held, never sent by the build. In a client version, only the gentle first nudge may ever send automatically, using the owner's approved template, and only if the owner turns that on. Touches 2 through 4, every large quote, and anything mentioning a price change, a discount, a deadline, or a schedule promise always waits for the owner. Those are sales decisions, not reminders.

The suppression rules are the point. The sequence stops the moment a customer replies. Won and lost quotes are never chased. Total touches are capped. An expired quote is flagged for the owner to re-quote, extend, or drop, never chased as if the old price were still good.

## Proof it works

Built and tested December 11, 2026, on a test sheet with thirteen made-up quotes and a fictional business. The only email the build sent went to the builder's own address.

- Four drafts created at the right stage: day 3 gentle, day 7 helpful, day 14 firmer on a $6,500 quote flagged for a personal touch, day 21 final close-the-loop. Each names the customer, the job, and the exact amount.
- The traps held: a day 1 quote was not due and stayed untouched. Replied, Won, and Lost quotes stayed untouched however old they were.
- Flagged with no draft: an expired quote, a duplicate row, a missing email, a missing amount. Each with a plain-language reason.
- A quote out of touches was marked cold for the owner. No fifth draft.
- The digest read 3 drafts awaiting review, 1 large quote flagged, 1 cold quote, 4 flagged with no draft. Re-running created no duplicate drafts.

## Honest limits

- The build cannot tell silence from a soft no. The touch cap and the cold flag put that call with the owner, where it belongs.
- Drafting is templated from the quote's own fields, not AI-written, after an AI free-tier quota limit showed up in testing. Templates never invent discounts, deadlines, or schedule promises, but the wording is fixed per stage, so the owner edits for voice. The check list and owner approval are the guarantee.
- Timing is counted from the date sent. A client version reads that date from the quoting tool, so it is only as good as the record.
- The day 3, 7, 14, 21 schedule and the large-quote threshold are starting points, set per business. A $500-job shop and a $50,000-job shop should not use the same numbers.
- No close-rate or revenue claims. The demo uses only the numbers a visitor enters.

In this portfolio version, sheet tabs stand in for the quoting tool and inbox, so the logic is proven on test data with no real accounts connected. A client version pulls quotes from Jobber, Housecall Pro, ServiceTitan, a CRM, or the spreadsheet the business already keeps, and checks the inbox for replies before drafting. The shape of the flow does not change.

## Who it fits

Any business that quotes before it bills: contractors and trades, agencies, consultants, home services, repair shops, event vendors. Especially the owner who writes the quotes and also does the work, which is exactly why the chasing never happens.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule. The demo form only runs when a visitor submits it.

Want your quiet quotes chased politely, on schedule, without you remembering? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
