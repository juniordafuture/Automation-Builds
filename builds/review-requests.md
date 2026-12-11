# Review Requests With Unhappy Alert

<!-- DEMO LINK PLACEHOLDER: link the live demo form here once demos/review-requests.html is published. -->

## The problem

Happy customers forget to leave reviews. They meant to, the job went fine, and then life happened. Unhappy customers do not forget. They write the review the same evening, in detail.

So the public rating of a good business drifts below the service it actually delivers, and the owner finds out about problems from a one-star review instead of from the customer. Future customers choose a competitor based on a rating that understates the work, and fixable problems never reach the owner in time to fix.

## What the build does

Two automations run in order, daily, inside the client's own Make account.

### Ask

The build reads completed jobs past a short delay the owner sets, so the ask never lands while the crew is still in the driveway, and drafts a short private feedback ask for each one: how did we do, one to five, and anything we should know. Opted-out customers are never asked. Sensitive or disputed jobs are held for the owner to decide by hand. Duplicate job rows get one ask total, and stale jobs are flagged instead of asked cold a month later. One ask per job, one gentle reminder maximum, then silence.

### Route responses

Every response, whatever the score, gets the same two things: a thank-you, and the public review link. Low scores additionally alert the owner immediately with the customer's exact words, so a person can call and make it right the same day. A response with words but no score alerts the owner too, and no score is invented for it. High scores are logged for the monthly summary.

## The human check

Every customer gets the same path to the public review. That is the design, not a detail. Selectively steering happy customers to Google while diverting unhappy ones is review gating, and Google's review policies prohibit it. A build that risks your review profile to inflate it is a liability dressed as a feature.

So the private ask goes to everyone, the review link goes to everyone, and your advantage is speed: you learn about the bad experience the same day, from the customer, with a chance to fix it before it hardens into a public story. The build never replies to an unhappy customer on its own, never offers a refund or discount, never offers anything in exchange for a review, and never asks anyone to change or remove one. It asks, routes, and alerts. The words on the review page belong to customers.

## Proof it works

Built and tested December 11, 2026, on a test sheet with twelve made-up completed jobs and four responses, all example.com addresses, a fictional business, and a fictional review link. The only email the build sent went to the builder's own address.

- Exactly one ask drafted, for the job completed two days earlier. The job completed today was not asked, because the delay is the trap.
- Opted-out, sensitive, duplicate, and stale rows were each suppressed with the reason written in. The already-asked job got its one reminder. The already-reminded job got silence.
- All four responses received the thank-you with the public review link, including the score of 1. The low score added the owner alert and changed nothing about the link.
- The score of 5 and the score of 3 did not alert. The response with words and no score alerted the owner with the exact words.
- The summary math verified by hand: 12 jobs, 7 asks drafted or sent, 4 responses, average score 3, 1 low score, 2 owner alerts.
- Re-runs are safe. No duplicate drafts, no second reminder, no second alert.

## Honest limits

- This build will not, and must not, filter who can review. If you want gating, this is the wrong build, on purpose. The honest pitch is faster recovery and consistent asks to happy customers who would otherwise forget.
- Response rates on any ask are modest. The build makes asking consistent and immediate. It cannot make customers care, and the monthly summary says so plainly.
- A same-day call fixes many bad experiences, not all. Some one-star reviews will still land, and they should, when the work earned them.
- In this portfolio version, sheet tabs stand in for the job system and everything is drafted and held. A client version connects to Jobber, Housecall Pro, your booking tool, or a sheet your office already updates, and gives every respondent your real Google review link.

## Who it fits

Local service businesses whose next customer reads reviews before calling: trades, clinics, salons, repair shops, cleaners. Especially the owner who does good work and has a thinner, grumpier review profile than the work deserves.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

Want to hear about problems from customers instead of from reviews? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
