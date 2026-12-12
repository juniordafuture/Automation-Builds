# Chargeback evidence pack

<!-- DEMO LINK PLACEHOLDER: demo scenario created and verified December 12, 2026. Add the live demo link here once the demo page is published. -->

## The problem

A chargeback notice lands, the money is pulled back, and the store has a fixed window to respond with evidence or lose by default. The proof usually exists. It is just scattered across the store system, the carrier site, and the support inbox, and nobody can assemble it fast enough while running the store. So winnable disputes get lost to silence.

## What the build does

Intake matches each dispute notice to its order and opens a case with the evidence checklist for that reason. Product not received needs delivery proof. Not as described needs the listing, photos, and communications. Fraud claims need payment and address verification. A notice that matches no order is flagged to the owner the same day.

Gather checks the records and checks off what exists, with references. What is missing is listed by name with where it should come from. A refund issued before the dispute gets surfaced in the pack, because it changes the response. The pack outline is drafted and held for human review.

Countdown emails the owner every open case with days remaining and missing evidence. Cases inside three days of deadline escalate to the top. A case that passes its deadline unsubmitted is marked Lost by default and reported once, plainly. Submitted cases stay silent.

## The human check

The build never submits a dispute response. Submission is a human act in the processor portal, after the owner reads the pack. It never contacts the customer, never offers a refund, and never invents missing evidence. If delivery proof does not exist, the pack says so, and the owner decides whether to fight or accept the loss.

## Proof it works

Built and tested on made-up data December 12, 2026. Six cases went in. The complete case came out Pack ready with nothing missing. The shipped-but-not-delivered case stayed Open with delivery proof named missing, no delivery claimed, and the full refund issued before the dispute surfaced in the pack. The two-day deadline case came out Pack ready with the customer approval email on file. The unmatched order was flagged at intake, not filed silently. The past-deadline case was marked Lost by default with its missing evidence named. The already-submitted case was left untouched. Re-runs created no duplicate evidence rows and sent no second digest. One digest email went to the owner, and every pack stayed held for human review.

## Honest limits

- A complete pack improves the odds. It does not guarantee a win, and no win rate is claimed.
- Evidence quality depends on store records. No tracking means no delivery proof, and the pack says so.
- Reason categories differ by processor and change over time. Templates need review when guidance changes.
- Fraud disputes involving stolen cards are often unwinnable. The fight-or-accept call is the owner decision.
- Drafting is templated from record fields, with no AI model, so summaries cannot invent facts.

In this portfolio version, sheet tabs stand in for the processor portal, store system, carrier, and support inbox. A client version connects those systems directly. The shape of the flow does not change.

## Who it fits

E-commerce stores selling physical goods, where delivery proof exists and disputes are a regular cost of doing business. If dispute notices currently drop everything in the shop, this build opens the case file the same day and counts down to the deadline.

## Status

Built and tested on made-up data December 12, 2026. Demo form live on its webhook. Nothing emails on a schedule.

Want this running on your dispute notices? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
