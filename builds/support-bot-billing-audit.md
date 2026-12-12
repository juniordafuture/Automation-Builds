# Build 2: AI support bot billing audit

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/support-bot-billing-audit.html)**

## The problem

AI support bots bill stores for every chat they mark "solved." The store pays for each claimed solve whether or not the shopper's problem actually went away. If the same shopper returns the item or gets a refund two days later, the chat was billed as solved and nothing was fixed.

Nobody checks, because the chats live in the support tool and the returns live in the store system. So the invoice shows a cost per solved chat, and the real cost per real fix stays hidden.

The pricing that frames this build comes from a December 2026 newsletter and is unverified against the vendors: Fin $0.99, Gorgias Pro $1.26, and Zendesk $1.50 per solved chat. The newsletter's sample month had 1,000 chats marked solved with 260 of those shoppers coming back or refunding anyway, so the billed cost was $1.26 per solved chat but the real cost per real fix was $1.70. The build does not depend on those figures being right. It runs on the store's own rate and records.

## What the build does

Two automations run in order, monthly, after the bot invoice lands. Both run inside the client's own Make account.

### Flag returns

The build reads every chat the bot marked solved and checks that shopper's order events. If a return or refund landed from the day the chat was solved through the end of the audit window (2 days in the test setup), the chat is flagged for human review, with the reason and the matched event written into the row.

A refund on a different order from the same shopper still flags, and the reason says so, because the bot claimed it solved the shopper's problem, not just one order. Day 2 counts. Day 3 does not. A return dated before the chat was solved does not count.

### Close and report

Every unflagged chat closes as passed. Then the owner gets one report: chats billed as solved, flagged for review, passed, total billed at the configured rate, billed cost per solved chat, provisional real fixes, and provisional real cost per real fix. The last number is the one the invoice hides.

## The human check

Flagged rows are held, never acted on. The build sends nothing to any customer, disputes nothing with the vendor, and changes nothing outside the sheet. A person reads each flagged row, decides whether the return or refund was the problem the chat claimed to solve, and records the decision in the review column.

The report calls its real cost provisional for exactly this reason: flagged chats are not counted as real fixes until a human clears them. Routine passes close on their own. Exceptions wait for a person.

## Proof it works

Built and tested December 11, 2026, on a test sheet with fifteen made-up solved chats and twenty-five order events, all example.com addresses. The only email the build sent went to the builder's own address.

- Exactly the four chats that should flag did: a return on day 2, a refund on day 1 with no return, a refund the same day on a different order (flagged with the reason naming the different order), and a return the same day as the solve.
- The traps held: a return on day 3, a return dated before the solve, a refund five days later, a new purchase with no return or refund, and a chat with no orders at all stayed unflagged, then closed as passed.
- The report: 15 chats billed as solved, 4 flagged, 11 passed. At the 1.26 test rate, total billed $18.90, billed cost $1.26 per solved chat, provisional real cost $1.72 per real fix.
- Re-runs are safe. Running either part again changes nothing and sends no duplicate flags.

## Honest limits

- The vendor prices and sample month are newsletter figures, unverified. A real report uses the store's contract rate only.
- A flag does not prove the bot failed. The return may be unrelated. That is why flagged rows wait for a human and the real cost stays provisional until review.
- Matching is by shopper email. A shopper who chats under one email and buys under another passes by default, so the audit understates the problem rather than overstating it.
- The 2 day window is a starting point. A store with slower returns can set 7 or 14 days.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real accounts connected. A client version pulls solved chats from the support tool they already pay for (Fin, Gorgias, or Zendesk), pulls orders, returns, and refunds from Shopify matched by shopper email, and uses their contract rate. The shape of the flow does not change.

## Who it fits

Any store paying an AI support bot per solved chat and wondering what a real fix actually costs. If the bot invoice is a line item nobody has ever audited, this build is the audit.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

Want this audit running on your bot invoice? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
