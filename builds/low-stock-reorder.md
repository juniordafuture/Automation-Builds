# Low-stock reorder alerts

<!-- DEMO LINK PLACEHOLDER: link demos/low-stock-reorder.html here once published and the demo scenario is live -->

## The problem

A small shop discovers it is out of a bestseller when a customer asks for it. The hidden cost is not the one lost sale. It is the pattern: stockouts on the items that actually move, cash tied up in slow items nobody reorders on purpose, and rush orders at bad prices because the reorder happened in a panic instead of on a schedule.

Inventory lives in the owner's head or in a spreadsheet updated when someone remembers, so the business learns its stock levels from disappointed customers.

Honest note first: some point-of-sale and e-commerce platforms already do low-stock alerts natively. If yours does this well, turn that on instead. This build earns its place where stock lives in a sheet or across systems, with supplier-ready draft orders held for approval and duplicate-alert suppression, which is where bare native alerts usually stop.

## What the build does

Two automations run in order, daily in a client version, inside the client's own Make account.

### Check and alert

The build compares quantity on hand against a reorder point set per item, because a fast seller with a two-week supplier lead time and a slow seller from a local supplier are different problems. Crossing the point alerts once, with days of stock left named. At the point counts. One above the point stays silent.

An item already in Alert does not alert again every day. It escalates once if it drops to zero, re-alerts after a snooze period if still unaddressed, and returns to OK when restocked above the point, which resets the cycle. Snoozed items with a delivery coming and discontinued items stay silent. A negative quantity flags as a data problem, not a reorder emergency. An item with no supplier recorded alerts by name and stays out of the drafts until fixed.

### Draft and digest

Alert items group into one reorder draft per supplier: item, quantity on hand, reorder point, par level, suggested order quantity from the par level, and last cost. Drafts wait for the owner to approve, adjust, or ignore. The owner gets one digest naming every alert line with the numbers it used, so bad counts are visible. A quiet re-run creates no duplicate drafts and sends no second digest.

## The human check

The owner approves every reorder before it goes to a supplier. The build never places an order, never pays a supplier, and never changes prices or listings. Reorder points and par levels are owner judgment; the build does the watching and the drafting. One alert at the crossing, one escalation at zero, then silence, so the digest stays worth reading.

## Proof it works

Built and tested December 12, 2026 on a twelve-item test sheet across two invented suppliers: a bestseller at about two days of stock, an at-point item, a close-but-above item that stayed silent, a zero escalation, an already-alerted item that did not alert twice, a restock reset, a discontinued item, a snoozed item, three alert items grouping into one supplier draft, a missing-supplier item, a slow seller, and a negative-quantity data error.

Result, read back from the sheet: exactly six alert lines, the restocked item reset to OK, five items silent, and two reorder drafts held for approval, NorthPeak grouping three items and Harbor carrying the out-of-stock item, with the missing-supplier item named in the digest and excluded from drafts. A second check run the same day sent nothing new. A quiet re-run created no duplicate drafts and sent no second digest. A follow-up phase proved the re-alert after the snooze period and the alert on snooze expiry. The try-it demo was verified live with valid and invalid input. Work scenarios are off outside manual test runs; the demo responds only to form submissions and emails nobody.

## Honest limits

- The build is only as accurate as the counts. Shrinkage, miscounts, and unrecorded sales make alerts wrong in both directions, and the alert shows its numbers so bad data is visible.
- Reorder points and par levels are business judgment. The helper formula, daily sales rate times lead time plus a buffer, gives a starting point. The first month of alerts is partly calibration.
- Seasonal spikes break steady sales rates. An item that sells ten times faster in December needs its point raised before December, and the build will not know unless the owner tells it.
- This overlaps native platform features for some businesses. Check your current system first. If it already alerts and drafts, turn that on instead of buying a duplicate.
- Templated logic throughout. No AI model is called, and no statistics are claimed. Days of stock left is arithmetic on your own sales rate.

In this portfolio version, sheet tabs stand in for the stockroom shelf and the point-of-sale report. A client version pulls stock from wherever the client already counts, Shopify, a point-of-sale export, or the sheet itself, and turns approved drafts into supplier emails or purchase orders from the owner's account.

## Who it fits

Retail shops, e-commerce stores with physical stock, clinics and salons consuming supplies, cafes, any business where running out stops revenue and stock lives in a sheet or across systems. The buyer is the owner who currently is the inventory system.

## Status

Built and verified December 12, 2026 on made-up data. Demo live on its webhook; demo page publishing is batched with the shelf.

Want low-stock alerts with supplier-ready drafts held for your approval? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
