# Automation Builds

I build Make.com automations for small teams. Each build takes a job a team does by hand every week, does the legwork automatically, and keeps a person in charge of anything that goes out the door.

Every build here follows the same rules:

- Tested on made-up data first, before it ever touches a real account.
- Nothing sends, charges, or deletes without a human approving.
- Anything unusual gets held for a person to look at, instead of guessed at.
- You can try the builds live before we ever talk about setup.

## Try one live

Build 1 has a working demo. Type in an invoice and get the draft reminder back in under a second. Nothing is emailed and nothing is saved. Demo pages for the newer builds are in this repo under demos/. Public try-it links go live once GitHub Pages is enabled for this repo.

**[Try the live demo](https://juniordafuture.github.io/cybersecurity-portfolio/automation/)**

## The builds

### Build 1: Invoice payment reminders

Late invoices are money sitting still. Chasing them by hand eats hours, and the awkward follow-up email is the one nobody wants to write.

This build watches a sheet of open invoices and drafts polite payment reminders on a schedule. If a client replies that they already paid, the reminders for that invoice stop on their own. Every morning the owner gets one short digest listing only the rows that need a human look. Large amounts and anything that looks off are held for approval instead of emailed.

Status: built and tested end to end on made-up data. Demo live.

[Read the build page](builds/invoice-reminders.md) · [Try the live demo](https://juniordafuture.github.io/cybersecurity-portfolio/automation/)

### Build 2: AI support bot billing audit

AI support bots charge stores for every chat they mark "solved." Some of those shoppers come back or refund anyway, which means the store paid for a solve that did not solve anything.

This build audits the solved chats against the store's orders. If the same shopper returns or refunds within two days, the chat gets flagged and held for a human to review. A monthly report shows the billed cost per solved chat next to the real cost per real fix, so the owner can see what they are actually paying for.

Status: built and tested on made-up data. In the test run, 4 of 15 solved chats flagged, and the real cost per real fix came out $1.72 against $1.26 billed.

[Read the build page](builds/support-bot-billing-audit.md)

### Build 3: Donor thank-you drafts

Thank-you letters are the first thing that slips when a small nonprofit gets busy, and a late thank-you costs the next gift.

This build drafts a personal thank-you for every gift and holds each draft for review with a check-before-sending list. Large gifts get flagged for a handwritten note or a call. Bad rows, like a missing amount or a duplicate, get flagged with a plain reason and no draft. There is no send button anywhere. A person approves and sends.

Status: built and tested on made-up data. Four drafts held for review, four bad rows flagged, nothing sent.

[Read the build page](builds/donor-thank-you-drafts.md)

### Build 4: Missed-call text-back

A missed call during a job is usually a customer who calls the next business on the list.

This build texts the caller back within a minute with an approved message, and stays quiet when it should: answered calls, spam, quiet hours, do-not-contact numbers, and same-day repeats all get suppressed with the reason written in. The owner gets one alert listing who was texted and who was held.

Status: built and tested on made-up data. Five text-backs sent in the test, all seven suppression traps held.

[Read the build page](builds/missed-call-text-back.md)

### Build 5: New lead follow-up

Most leads go cold because the first reply takes hours and the follow-ups never happen.

This build drafts an instant acknowledgment that repeats the lead's own ask, then a short follow-up sequence that stops the moment the lead replies, opts out, or closes. Hot leads land in one owner digest instead of an inbox pile.

Status: built and tested on made-up data. Duplicates and missing-information leads flagged, sequence capped, digest exact.

[Read the build page](builds/new-lead-follow-up.md)

### Build 6: Quote follow-up

Most quotes die of silence, not price. Nobody chases because chasing feels pushy.

This build drafts polite follow-ups that get firmer as the quote ages, stops on reply, won, or lost, and holds large quotes for a personal touch. Expired quotes get flagged instead of chased. The owner digest shows what is awaiting review, what went cold, and what needs a decision.

Status: built and tested on made-up data. Drafts at day 3, 7, and 21, four-touch cap, no send step in this version.

[Read the build page](builds/quote-follow-up.md)

### Build 7: Appointment reminders and no-show recovery

A no-show burns a paid hour, and the empty slot rarely gets refilled because nobody works the waitlist in time.

This build drafts reminders before the appointment, suppresses confirmed, cancelled, and opted-out clients, and offers opened slots to the waitlist in order without double-offering. The owner gets one digest of unconfirmed appointments that need a call.

Status: built and tested on made-up data. Reminder timing, waitlist order, and re-run safety all verified.

[Read the build page](builds/appointment-reminders.md)

### Build 8: Dormant customer win-back

Past customers who drifted away are the cheapest revenue a business has, and nobody works the list.

This build finds customers past the dormancy line, drafts a win-back note for the highest-value ones first, and suppresses anyone who opted out, has an open complaint or unpaid balance, was contacted recently, or is still active. Only approved drafts send.

Status: built and tested on made-up data. Five drafts for the top eligible customers, every suppression held.

[Read the build page](builds/dormant-customer-winback.md)

### Build 9: Renewal and contract expiry reminders

Renewals get missed because the date that matters is not the end date. It is the last day to act before the notice window closes.

This build warns the owner in stages keyed to that last day to act, drafts the renewal note only after the owner approves the terms, and says plainly when doing nothing means the contract auto-renews. Lapsed and do-not-renew agreements get flagged, not chased.

Status: built and tested on made-up data. Fourteen agreements, every warning stage and trap verified.

[Read the build page](builds/renewal-expiry-reminders.md)

### Build 10: Maintenance-due reminders

Service customers forget, and the business loses the repeat job it already earned.

This build works out who is due from the last service date, drafts reminders most-overdue first up to a weekly batch cap, and suppresses anyone already booked, opted out, serviced elsewhere, or marked no longer applies. Replies come back as one booking digest. Nothing auto-books.

Status: built and tested on made-up data. Eight due customers queued, batch cap and permanent suppression verified.

[Read the build page](builds/maintenance-due-reminders.md)

### Build 11: Refund and return reason logger

Stores collect return reasons and never learn from them, because the reasons sit in a pile nobody reads.

This build logs every return into a locked category list, keeps the customer's exact words, and keeps the verified cause in a separate column only a human fills. Blank or unclear reasons go to a review list instead of being guessed. The monthly report flags category spikes, like damaged items jumping from 20 to 40 percent of returns.

Status: built and tested on made-up data. Spike detection, duplicate protection, and review list verified.

[Read the build page](builds/return-reason-logger.md)

### Build 12: Review requests with unhappy alert

Happy customers forget to leave reviews. Unhappy ones do not forget, and the owner hears about it last.

This build asks every customer the same way and sends every response the same thank-you with the same public review link. A low score adds one thing only: an immediate private alert to the owner with the customer's exact words, so the problem gets fixed fast. Nobody is steered away from the public link.

Status: built and tested on made-up data, including proof that a score-of-1 customer still receives the public review link.

[Read the build page](builds/review-requests.md)

### Build 13: Receipt capture and expense log

Receipts live in truck consoles, coat pockets, and photo rolls, then become bookkeeper cleanup fees at month end.

This build turns each receipt into a draft row with a suggested category, holds rows that fail arithmetic, duplicate, or confidence checks, and totals only owner-approved rows in the monthly summary. A blurry total stays blank instead of guessed. This version parses labeled receipt text with rules and does not claim photo or OCR extraction.

Status: built and tested on made-up data. Fifteen receipts, tip mismatch held, duplicate flagged, approved monthly total matched the hand sum.

[Read the build page](builds/receipt-capture.md)

### Build 14: Meeting notes to action items

Decisions get made in meetings and evaporate. Nobody owns the follow-up, so the same item returns next week.

This build extracts structured decision, action, and question lines with the exact source line attached, flags missing owners and dates instead of inventing them, and digests reminders until items are confirmed done. Free-form transcript parsing is not claimed in this version.

Status: built and tested on made-up data. Exact owners and dates kept, unassigned items flagged, contradicting decisions both retained.

[Read the build page](builds/meeting-action-items.md)

### Build 15: Inbox triage and draft replies

The owner reads every email because one in twenty matters, so the one that matters waits behind the noise.

This build sorts lead, customer, bill, and noise with transparent keyword rules, drafts routine replies from owner-approved answers, and escalates complaints and sensitive mail untouched. Nothing auto-sends, and nothing is deleted, archived, or marked read.

Status: built and tested on made-up data. Sixteen messages sorted, a suspicious bank-details change escalated with a verify-before-paying warning and no draft.

[Read the build page](builds/inbox-triage.md)

### Build 16: Intake form to records

Clients fill out forms, staff retype them into the real system, and errors and duplicates creep in.

This build validates each submission before any record exists, holds possible duplicates with the existing record named, and promotes clean submissions once. Sensitive notes stay in staging instead of spreading into destination records.

Status: built and tested on made-up data. Four clean submissions promoted, duplicates held without merging, a repeated submission ignored.

[Read the build page](builds/intake-form-records.md)

### Build 17: Timesheet chase

Payroll waits on missing timesheets every cycle, and somebody spends the day before payday sending reminders.

This build reads status fresh each run, nudges missing and incomplete sheets on a capped rhythm, suppresses approved leave and other exemptions with reasons, and escalates to the manager. No hours values are modified.

Status: built and tested on made-up data. Twelve employees, three-nudge cap held, the manager chased like everyone else with no exemption.

[Read the build page](builds/timesheet-chase.md)

### Build 18: Applicant screening and scheduling

Good applicants get hired elsewhere while resumes sit unread, and silence costs the next posting too.

This build scores applications against the posting must-haves with evidence, drafts a reply for every applicant, and digests a shortlist. A human decides. It never emails an applicant, sets a decision, or rejects anyone on its own.

Status: built and tested on made-up data. Ten applications, keyword stuffing without specifics matched 0 of 3, human gate proven.

[Read the build page](builds/applicant-screening.md)

### Build 19: New hire onboarding runner

Day one arrives and accounts, paperwork, and equipment are not ready, because the checklist lived in the owner's head.

This build generates checklists from start dates, chases each step with held owner reminders, marks overdue steps Blocked, and digests blockers before day one. Nothing is sent to the new hire automatically, and nothing is provisioned by the build.

Status: built and tested on made-up data. Five hires, withdrawn hire suppressed, re-runs duplicated nothing.

[Read the build page](builds/onboarding-runner.md)

### Build 20: Volunteer shift filling

Shifts go unfilled because scheduling lives in texts and memory, and the reliable volunteer burns out.

This build proposes a roster from availability, rested volunteers first, marks gaps early, and holds every assignment as Proposed until a human confirms. Nobody is contacted by the automation.

Status: built and tested on made-up data. Fourteen volunteers, four shifts fully proposed, two gaps named, fairness and overlap rules held.

[Read the build page](builds/volunteer-shift-filling.md)

### Build 21: HVAC pre-hire workload audit

Owners hire a dispatcher when the real problem may be dispatch software that was never set up right.

This is an audit service powered by a build, presented plainly as the weakest shelf fit. It counts calls, dispatch, and invoicing for five days, then drafts a hold-or-hire lean against thresholds agreed before tracking started. The judgment stays human.

Status: built and tested on made-up data. Opposite test weeks produced opposite leans, the edge week refused a confident call.

[Read the build page](builds/hvac-workload-audit.md)

### Build 22: Certification and license expiry tracker

Expired certifications get discovered during an audit or after an incident, when the scramble costs the most.

This build tracks every credential and warns at 90, 30, and 7 days, each stage once, with expired and unowned credentials escalated. It is the renewal expiry engine pointed at staff credentials, one engine charged once, not a separate invention.

Status: built and tested on made-up data. Twelve credentials, staged warnings fired once without repeats, unowned credential named.

[Read the build page](builds/certification-expiry.md)

### Build 23: Document expiry tracker

Leases, insurance policies, and permits expire quietly, and the auto-renew trap is the date nobody watches: the last day to cancel.

This build tracks every document, warns in stages keyed to the last day to act instead of the expiry date, drafts renewal requests for the owner to approve, and names unowned documents instead of dropping them. It is the same expiry engine as Builds 9 and 22, pointed at company documents.

Status: built and tested on made-up data. Eight warnings on the first pass, the auto-renew lease warned on its cancel date, renewed and closed documents silent.

[Read the build page](builds/document-expiry.md)

### Build 24: Grant deadline and report tracker

Nonprofits lose grants they already won by missing a report deadline nobody owned.

This build generates the checklist for each grant, warns in stages before application and report deadlines, names overdue checklist items and unowned grants in one digest, and keeps passed, rolling, and submitted grants quiet.

Status: built and tested on made-up data. Checklist generated with overdue items named, warnings fired at the right stages, re-runs duplicated nothing.

[Read the build page](builds/grant-deadlines.md)

### Build 25: Job photo log and client update

Before and after photos prove the work, until they sit unsorted in a camera roll and the dispute arrives.

This build files job photos under consistent names, holds anything it cannot sort instead of guessing, flags jobs missing Before or After photos the same day, and drafts the client update for the owner to approve. Nothing sends to the client automatically.

Status: built and tested on made-up data. Eleven photos filed, two held for sorting, one duplicate caught, missing-photo jobs flagged.

[Read the build page](builds/job-photo-log.md)

### Build 26: Chargeback evidence pack

A chargeback gives the store days to prove the sale was real, and the proof is scattered across systems.

This build gathers the order, delivery, and customer communication evidence into one pack, names exactly what is missing without claiming it exists, surfaces refunds issued before the dispute, and counts down the deadline. Every pack waits for a human to review and submit.

Status: built and tested on made-up data. Ready packs assembled, missing delivery proof named, past-deadline case marked lost by default, nothing submitted.

[Read the build page](builds/chargeback-evidence.md)

### Build 27: Low-stock reorder alerts

Stockouts get discovered at the shelf, and the reorder happens in a panic at whatever price.

This build watches stock against reorder points, escalates zero stock, names items with no supplier instead of drafting around them, and holds grouped draft orders per supplier for the owner to approve. Nothing is ordered automatically.

Status: built and tested on made-up data. Six alert lines exact, two grouped draft orders held, snooze and re-run rules verified.

[Read the build page](builds/low-stock-reorder.md)

## How working with me looks

1. **Demo first.** You try the build live, on made-up data, before anything is set up.
2. **Setup inside your accounts.** I build it in your Make account, connected to your tools, so you own the whole thing.
3. **You stay in charge.** Anything that goes to a customer waits for your approval. Exceptions come to you, not around you.
4. **Care after launch.** I check the runs, fix what breaks, and adjust the rules as your team learns what it needs.

Good fits: small businesses, nonprofits, clinics, shops, and service teams with a weekly manual job that follows the same steps every time. Invoice chasing, donor thank-yous, lead follow-up, appointment reminders, review requests, daily digests.

## About

I am Dwayne Saxton. Background in client support, IT support, and cybersecurity training, now building automations with Make.com and AI tools. My training labs and security work live in my [cybersecurity portfolio](https://github.com/juniordafuture/cybersecurity-portfolio).

Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
