# Renewal and contract expiry reminders

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/renewal-expiry-reminders.html)**

**Try it live:** [demo form](https://juniordafuture.github.io/Automation-Builds/demos/renewal-expiry-reminders.html). Enter an agreement end date, its notice period, and whether it auto-renews, and get back the last day to act, the owner warning dates, and the exact digest line. Nothing is saved and no email is sent.

## The problem

Contracts, memberships, maintenance agreements, and subscriptions end on a date buried in a PDF, an email thread, or somebody's memory. The customer lapses because nobody reached out in time. Or the agreement auto-renews on terms nobody reviewed, because the notice window closed quietly weeks before the end date.

The date on the contract is not the real deadline. The real deadline is the last day to act: the end date minus the notice period. A contract ending in 90 days with a 30 day notice period needs a decision in 60 days, and a reminder keyed to the end date arrives a month too late.

## What the build does

Three automations run in order inside the client's own Make account, reading one agreement register.

### Warn and draft

Each run checks every active agreement and works out its last day to act. Owner warnings fire in stages, 60, 30, and 7 days before that day, plus a day-of stage once it passes. Each stage fires once, so re-runs never duplicate a warning.

A customer renewal draft is written only where the owner has already approved the renewal terms, and the draft is held for review. Where terms are not approved, the owner warning says a terms decision is needed and no draft exists. Agreements marked do not renew get owner wind-down warnings only. Missing end dates and missing customer emails are flagged to the owner by name instead of failing quietly. An agreement that ended while still marked active is flagged lapsed for an owner decision.

### Digest

The owner gets one digest per run: agreements warned, auto-renew warnings, drafts written and held, and one line per agreement. Auto-renew lines say it plainly: the agreement auto-renews on a named date unless notice is given by a named date, and doing nothing renews it.

### Send approved

Only drafts the owner marked approved are sent. Each sent row is stamped with the sent date and its status moves to Renewal sent. Nothing else in the build can email a customer.

## The human check

The owner is warned before any customer is contacted. Terms are approved by the owner before a draft exists. Every draft waits for approval before sending. The build never renews, cancels, or signs anything. It makes sure the decision happens on purpose, before the default decides instead.

## Proof it works

Built and tested December 11, 2026, on a test register of fourteen made-up agreements with example.com addresses, run date fixed at December 11, 2026. Every email the build sent went to the builder's own address.

- An agreement ending in 65 days with no notice period stayed silent. One ending in exactly 60 days with approved terms got the 60 day owner warning and a held customer draft.
- The trap case passed: an agreement ending in 90 days with a 30 day notice period and auto-renew was warned now, because its last day to act is 60 days out. The digest line named both dates and said doing nothing renews it.
- An agreement ending in 30 days with terms not approved got an owner warning only, naming the terms decision needed. No draft was written.
- An auto-renew agreement ending in 7 days with the notice window already closed got the urgent day-of stage wording. A second agreement whose notice period was longer than the time left was flagged immediately for the same reason.
- An agreement that ended the day before, still marked active, was flagged lapsed. A renewed agreement stayed silent. A do-not-renew agreement got a wind-down owner warning and no customer draft.
- An agreement with no customer email was warned to the owner with the missing email named, and no draft. An agreement with no end date was flagged as missing details.
- An agreement already warned at the 60 and 30 day stages got no duplicate. Re-running the warning step changed nothing.
- An approved draft was sent by the send step to the builder's own address under a test override, and the row was stamped Renewal sent with the sent date.
- The digest counted 11 agreements warned, 3 auto-renew warnings, and 2 drafts written and held, matching the warning log exactly.
- Renewal resets: an agreement marked renewed with a new end date two years out and its warning stage cleared stayed silent on the next run.

## Honest limits

- Drafts in this version are templated from the owner-approved terms summary in the register, not written fresh by AI. The draft can only say what the owner already approved, so it cannot invent terms. An AI polish step can be added later without changing the approval gates.
- The register is only as good as its dates. If an end date or notice period is entered wrong, the warnings follow the wrong date. The missing-details flag catches blanks, not typos.
- The build warns and drafts. It does not track whether the customer replied, and it does not renew, cancel, or sign. Those stay human decisions.
- Warning stages are 60, 30, and 7 days before the last day to act in the test setup. A client with longer notice periods can set wider stages.

In this portfolio version, sheet tabs stand in for the real systems, so the logic is proven on test data with no real accounts connected. A client version keeps the same register shape, sends from the client's own mailbox, and drops the test override so approved drafts go to the customer address in the register. The shape of the flow does not change.

## One engine, three registers

This build is the expiry-register engine for the shelf. The training and certification expiry tracker and the document expiry tracker are the same engine pointed at different registers: a date, a lead time, staged warnings to the owner, and a held draft where action is needed. They are clones of this build with different columns and wording, not three separate inventions, and a client who needs more than one register should be charged for one engine set up once, not three times.

## Who it fits

Any small team that sells or buys on agreements with end dates: agencies on retainers, gyms and studios on memberships, maintenance and service contract shops, subscription businesses, and nonprofits tracking grant or vendor agreements. If a missed date means lost revenue or a renewal nobody chose, this is the build that puts the decision back in front of a person in time.
