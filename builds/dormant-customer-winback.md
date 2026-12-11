# Dormant customer win-back

<!-- DEMO LINK PLACEHOLDER: replace this line with the live demo form link when the demo page is published. -->

## The problem

Past customers quietly stop coming back. The owner pays to find new customers while the list of people who already bought once, already trust the business, and already know how to pay sits untouched. Working that list by hand means noticing who went quiet, remembering what they bought, and writing a personal check-in, one customer at a time. That work never gets scheduled, so the cheapest revenue the business has stays unworked.

The risk of doing it badly is just as real. A we-miss-you blast that lands on someone who opted out, someone with an open complaint or an unpaid balance, or someone who bought last month does more damage than silence. The suppression rules are the product, not a footnote.

## What the build does

Two automations run in order, inside the client's own Make account. In this portfolio version, sheet tabs stand in for the customer system.

### Find and draft

The build reads the settings (dormancy threshold, cooldown, batch limit), then every customer row. A customer counts as dormant when the last purchase is older than the threshold and every suppression check passes:

- Opted out of marketing: never drafted, no override.
- Contacted for win-back inside the cooldown window: suppressed. One attempt per dormancy period.
- Open complaint, dispute, or unpaid balance: suppressed until it is resolved.
- No email address, or an address marked bad: suppressed.
- Last purchase inside the threshold: recently active, not dormant, suppressed.

For eligible dormant customers, up to the batch limit, the build drafts a short check-in templated from the customer's own record: their name, what they last bought, and when. Drafts are written into the row with a check-before-sending list and held for review. If more customers are dormant than the batch allows, the highest lifetime spend drafts first and the rest stay queued for the next batch, so the owner reviews a batch they can read and the business never sends a blast it cannot handle replies to. Every run writes a log row: customers checked, dormant found, drafts written, and suppressions by reason.

### Send approved

The second automation reads only rows the owner marked Approved. It rechecks the suppression flags at send time, so a customer who opted out or opened a complaint after approval is flagged for review instead of emailed. Approved drafts send, the contact date is stamped so the cooldown starts, and rows the owner marked Skip are stamped and left alone.

## The human check

Every draft waits for the owner. The owner reads the batch, edits wording, marks each row Approved or Skip, and only then does the send step run. The build never sends a check-in nobody read, never contacts an opted-out customer, and never offers a discount on its own. If the owner wants an offer, they write it into the approved wording. Replies go to the owner's inbox. The build does not answer replies.

## Proof it works

Built and tested December 11, 2026, on a test sheet with fourteen made-up customers, all example.com addresses, a fictional business, a 6 month dormancy threshold, a 6 month cooldown, and a batch limit of 5. The only emails sent went to the builder's own address through a test recipient override.

- First run: 14 customers checked, 8 dormant found, exactly 5 drafts written, for the five highest-spend eligible customers. The other three eligible customers stayed queued with a waiting-for-next-batch reason.
- Every trap held. The most dormant customer in the list had opted out and got no draft. A customer contacted two months earlier was suppressed for cooldown. Open complaint and unpaid balance rows were suppressed. A customer with no email was suppressed. A customer who bought two months ago was suppressed as recently active. Each suppression carries a plain-language reason in the row.
- The run log agreed with the sheet: opted out 1, cooldown 1, open issue 2, no email 1, recently active 1.
- Two drafts were marked Approved and one Skip. Only the two approved drafts sent, both to the builder's test address, with the customer rows stamped Contacted. The skipped row was stamped and not emailed.
- A second find run drafted the three queued customers and nobody else. Contacted, skipped, and suppressed rows were untouched.
- Re-running either automation with nothing left to process succeeds and changes nothing. No duplicate drafts, no duplicate emails.

## Honest limits

- Drafts are templated from the customer record, not written fresh by AI. The original design used an AI drafting step, but the free-tier AI quota was exhausted during the December 11, 2026 production wave, so the build ships with a transparent template built from the row's own fields: name, last item or service, and last purchase date. The template cannot invent facts, and the owner edits every draft before approving. An AI drafting step can be swapped in later without changing the suppression logic, but that path is not verified in this version.
- Dormant does not mean unhappy or reachable. Some customers moved, changed providers, or simply do not need the service anymore. One polite check-in is the design. A multi-email campaign belongs in a marketing platform.
- The last purchase date is only as good as the records. Cash sales or a purchase under a spouse's name can make an active customer look dormant. The owner's review of each draft is the catch for those rows.
- The batch cap drafts highest lifetime spend first because the customer list is kept sorted by total spent, highest first. The client template keeps that sort, or the export that feeds the build does.
- Month thresholds are converted to days (months times 365 divided by 12) for the date checks, so a 6 month threshold is 183 days. That is close enough for dormancy and cooldown decisions, and the settings stay in plain months for the owner.
- In this portfolio version, sheet tabs stand in for the real systems and approved drafts send only to a test recipient override. A client version connects customer history from Square, Shopify, a booking system, or an exported list, reads opt-outs from the email tool, clears the override, and sends from the owner's Gmail or email platform after approval, in batches sized to the replies the business can handle. The shape of the flow does not change.

## Who it fits

Shops, clinics, salons, repair and service businesses, any business with repeat customers and purchase history, even in a spreadsheet. If the customer list has a last purchase date column nobody looks at, this build works it, politely, with the owner approving every word.

## Status

Built and verified December 11, 2026, on test data only. The work automations stay off and nothing emails on a schedule. The demo form runs only when a visitor submits it, saves nothing, and sends no email.

Want your quiet customers checked in on, with you approving every draft? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
