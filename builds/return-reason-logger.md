# Refund and return reason logger

<!-- DEMO LINK PLACEHOLDER: link the live demo page here once demos/return-reason-logger.html is published. -->

## The problem

Every return gets processed. The money goes back, the item goes back on the shelf or in the bin, and the reason the customer gave evaporates. Each return looks like one customer's bad luck. Together they are a pattern with a price tag: refunded revenue, return shipping, restocking time, and items that cannot be resold.

The size chart that misleads, the product photo that oversells, the part that arrives damaged. The store pays that bill every month without ever seeing it itemized by cause.

## What the build does

Two automations run in order, inside the client's own Make account.

### Log and categorize

Each return is logged with the customer exact words preserved and assigned exactly one category from a locked list: Wrong size or fit, Damaged or defective, Not as described, Changed mind, Arrived late, Wrong item sent, Quality not as expected, Other.

A blank or unclear reason goes to Other with low confidence and waits on the review list. It is never forced into a category to make the chart tidy. A duplicate event is flagged and never double counted. An exchange is counted separately at zero refund dollars.

### Monthly pattern report

The owner gets one report: total returns, total refunded, categories by count and dollars, products with their top stated reason, exchanges counted separately, review list count, and any category that spiked past the threshold they set, compared with the baseline month.

The taxonomy is locked on purpose. The value is comparing this month with last month, and that only works if the categories do not drift.

## The human check

Stated reason and verified cause are different columns. The build records what the customer said. Verified cause is filled in only by a human, so customer wording is never mistaken for proven cause.

The build never approves, denies, or processes a refund, and never contacts a customer. Low-confidence and Other rows wait for a human. A spike is flagged with its numbers. It does not declare a cause.

## Proof it works

Built and tested December 11, 2026, on a test sheet with twenty-two made-up return rows across two months, all example.com addresses. The only email the build sent went to the builder's own address.

- Six refund reasons on the same shoe all categorized Wrong size or fit. Damaged reasons, including one in Spanish, categorized Damaged or defective.
- "Color looks nothing like the photo" landed in Not as described, not Quality. "Fabric feels cheap and thin" landed in Quality not as expected. The distinction held.
- The blank reason became Other with low confidence on the review list. It was not guessed.
- The exchange counted separately at zero refund dollars. The duplicate was flagged and not double counted.
- November report: 10 refund returns, $578.97 refunded, 1 exchange, 1 review list row. Damaged or defective rose from 20 percent of returns to 40 percent and was the only category flagged as a spike.
- Re-running the logging step with nothing pending changed nothing.

## Honest limits

- Customers do not always state the real reason. The build reports stated reasons faithfully and keeps verified cause separate, but it cannot read minds.
- Small stores have small numbers. A count floor in config keeps five returns a month from dressing noise up as a trend.
- Wording that matches no rule goes to Other with low confidence for a human, rather than being guessed. Review list corrections are how the rules learn the store language.
- In this portfolio version, sheet tabs stand in for the store system. A client version pulls returns from Shopify or the returns tool the store already uses, with the stated reason carried through word for word.

## Who it fits

Online stores first, Shopify especially, then any retailer processing returns weekly. The buyer is the owner or ops lead who approves refunds one at a time and has never seen them grouped.

## Status

Built and verified December 11, 2026, on test data only. Demo form live on submission. Nothing emails on a schedule.

Want your return reasons read as a pattern? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
