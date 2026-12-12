# Certification and license expiry tracker

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/certification-expiry.html)**

**Try it live:** demo form page at demos/certification-expiry.html in this repo, public try-it link pending GitHub Pages. Enter a credential name and an expiry date, and get back the warning schedule it would follow, the dates each warning would fire, and the digest line the owner would see. Nothing is saved and no email is sent.

## The problem

Clinics, trades, childcare centers, and security firms run on credentials: licenses, CPR cards, safety training, background checks. Each one has an expiry date, and those dates live in a drawer, a spreadsheet nobody opens, or the memory of whoever was hired last.

The hidden cost shows up all at once. An expired credential gets discovered during an audit, an insurance review, or after an incident, and suddenly a staff member cannot legally work a shift, a contract is at risk, or the business is explaining itself to a regulator. The scramble to renew in a panic costs more than the renewal ever would have, and some renewals cannot be rushed at any price.

## What the build does

Two automations run in order inside the client's own Make account, reading one credential register.

### Warnings

Each run checks every active credential and fires staged warnings at 90, 30, and 7 days before expiry. Each stage fires once, so re-runs never duplicate a warning, and a credential already warned at 90 days gets only the 30 day warning when it crosses that line. Warning text is drafted and held in the register for review, addressed to the staff member with their manager named.

A credential that passes its expiry date, or expires today, with no renewal recorded moves to Expired and escalates to the owner the same day. A credential with no manager assigned is named as unowned instead of failing quietly. Renewed and retired credentials stay silent, and the old expiry date stays in the row for the audit trail.

### Digest

The owner or compliance lead gets one digest per run: warnings issued, expired or due today, unowned items, and one line per credential. One staff member holding three credentials inside 30 days reads as one grouped block, not three scattered lines.

## The human check

The build warns and tracks. It never books a course, pays a fee, or submits anything to a licensing body. It never tells a staff member they are pulled from work. That conversation belongs to the manager. Renewing is a human act, and marking a credential renewed is a human entry. If a credential is no longer required, the owner marks it retired and warnings stop, with the row kept for the audit trail.

## Proof it works

Built and tested December 11, 2026, on a test register of twelve made-up credentials across fictional staff with example.com addresses, run date fixed at December 11, 2026. The only email the build sent went to the builder's own address. Warning text was held in the register. Nothing was emailed to staff.

- A CPR card expiring in 88 days, never warned, got the 90 day warning drafted and the row stamped.
- A license expiring in 29 days with the 90 day warning already sent got the 30 day warning only. No repeat of the 90.
- A certification expiring in 6 days got the 7 day warning.
- A credential that expired the day before moved to Expired and escalated. A credential expiring that same day was treated as due now and escalated with the expired group, not quietly passed.
- A credential expiring in 200 days stayed silent. A renewed credential with a new expiry two years out stayed silent with the old date preserved. A retired credential expiring the next week stayed silent.
- One staff member holding three credentials inside 30 days produced three warnings grouped together in the digest.
- A credential with no manager assigned was warned and named unowned in the digest.
- The digest counted 9 warnings issued, 2 expired or due today, and 1 unowned, matching the warning log exactly.
- Re-running the warnings step the same day changed nothing. No repeat warnings.

## Honest limits

- Warning text in this version is templated from the register fields, not written fresh by AI. It can only say what the register holds, so it cannot invent a renewal requirement. An AI polish step can be added later without changing the human check.
- The register is only as complete as the day it was seeded. A credential nobody entered will expire unwarned, so setup includes a deliberate sweep of personnel files.
- Warning stages are 90, 30, and 7 days in the test setup. A credential that takes six months to renew needs earlier warnings, which is a config change.
- The build cannot judge whether a credential is legally required. It tracks what the owner tells it to track.
- Credential records are personnel data. In a client version the register stays inside the business with access limited.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real accounts connected. A client version keeps the same register shape, sends warnings from the client's own mailbox to staff and managers, and can link renewal proof from the client's Drive so an auditor sees the register and the evidence together. The shape of the flow does not change.

## One engine, pointed at credentials

This build is the renewal reminders expiry-register engine pointed at staff credentials: a date, staged warnings, escalation when the date passes, and a human who owns each renewal. It is a clone with different columns and wording, not a separate invention. A client who needs contract renewals, staff credentials, and document expiry should be charged for one engine set up once, not three times.

## Who it fits

Any employer whose staff must hold current credentials to work: clinics and home care, childcare, trades with licensed techs, security, food service, transportation. If an expired card can pull someone off a shift or put a contract at risk, this is the build that finds out 90 days early instead of during an audit.
