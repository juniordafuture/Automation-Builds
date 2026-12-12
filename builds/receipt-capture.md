# Receipt capture and expense log

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/receipt-capture.html)**

Demo form page is in this repo at demos/receipt-capture.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

Receipts live in truck consoles, email inboxes, coat pockets, and photo rolls. At tax time or month end, somebody hands a bookkeeper a shoebox and pays cleanup rates for data entry that should have taken seconds at the moment of purchase. Some receipts never surface at all, and every missing one is a deduction the business paid for and then donated back.

## What the build does

Two automations run inside the client's own Make account.

**Read and draft row.** Each receipt becomes a draft row: date, vendor, subtotal, discount, tax, total, currency, payment method, and a suggested category from the owner's locked category list. Three checks decide whether a row is routine or held. Confidence flags blurry, cut-off, or handwritten reads, and an unreadable total stays blank instead of guessed. The arithmetic check holds rows where subtotal minus discount plus tax does not equal the total, with tip, discount, or partial payment named as likely causes, while a missing tax line is labeled Not checked, not treated as an error. The duplicate check holds a receipt with the same vendor, date, and total as an existing row, while the same amount on a different day drafts normally.

**Monthly summary.** Totals count only rows the owner marked Approved, grouped by category and by the receipt's real month. A November receipt submitted in December lands in November. Draft, rejected, personal, duplicate-held, and foreign-currency rows stay out of the totals.

## The human check

Every row is a draft until the owner approves it. The build never posts to accounting software, never files anything, and never decides deductibility. A grocery receipt is flagged looks personal with the category undecided, because personal versus business is the owner's call. A refund keeps its negative total. A foreign currency receipt is recorded as printed, with no conversion invented. A photo that is not a receipt, like a business card, is rejected with the reason recorded.

## Proof it works

Built and tested December 11, 2026, on a test sheet with fifteen made-up receipts, fictional vendors and amounts. The only email the build sent went to the builder's own address.

- Clean receipts drafted with the right category, High confidence, and arithmetic OK, including a discount receipt, because the check understands discounts. The fuel receipt with no tax line drafted with tax blank and no false mismatch.
- The handwritten-tip restaurant receipt was held as a mismatch with the tip named. The same receipt submitted twice was flagged as a possible duplicate and held. The same fuel amount on a different day was not flagged.
- The blurry receipt stayed Low confidence with the total blank, not guessed. The refund kept its negative total. The euro receipt stayed in EUR. The handwritten subcontractor invoice drafted as Labor, held for review. The business card was rejected.
- After eight rows were approved, the duplicate rejected, and the grocery row marked Personal, the summary matched a hand sum exactly: November Materials $54.00, December Materials $63.00 with the refund netted in, Fuel $120.00, Software $49.00, Equipment $194.40, Office $43.20. Eight approved rows, $523.60, nothing else counted.
- Re-runs are safe. Running the read step again changed nothing.

## Honest limits

- In this portfolio version, labeled sample receipt text stands in for photos and rules parse it. No AI extraction is claimed. A client version reads the photo or forwarded email first, then the same checks run. Bad photos will sometimes read wrong, which is why uncertain rows are held and every row needs approval.
- This build organizes expenses. It does not do taxes, judge deductibility, or replace a bookkeeper.
- Card feeds already capture amount, date, and vendor. The value here is the category, the tax split, cash purchases, and the paper trail. A business fully on card feeds may need less of it.
- Duplicate matching is exact on vendor, date, and total. A receipt read two ways can slip past, and two identical same-day purchases will flag for a human to clear.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real accounts connected. A client version takes receipts from forwarded email, a shared drive folder, or an upload form, keeps the original image linked from each row, and exports approved rows in the bookkeeper's format after approval.

## Who it fits

Small businesses, trades, freelancers, and landlords whose expenses arrive as paper and email, and bookkeepers who want clients to stop sending shoeboxes.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

Want month end without the shoebox? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
