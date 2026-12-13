# Document expiry tracker

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/document-expiry.html)**

**Try it live:** [demo form](https://juniordafuture.github.io/Automation-Builds/demos/document-expiry.html). Enter a document type, an expiry date, and whether it auto-renews with a last day to cancel, and get back which date the build would watch, the warning schedule, and the digest line the owner would see. Nothing is saved and no email is sent.

## The problem

Every business runs on paper with dates on it: insurance certificates, business licenses, vendor contracts, leases, permits, client agreements that auto-renew or quietly lapse. The dates live in filing cabinets, email threads, and the memory of whoever signed.

The hidden cost arrives as a surprise with a deadline attached. A client asks for a current insurance certificate before releasing payment and the one on file expired last month. A contract auto-renews at a worse rate because the cancellation window closed unnoticed. A license lapses and work has to stop until it is reissued. None of these are expensive because renewal is hard. They are expensive because nobody saw the date coming.

## What the build does

Two automations run in order inside the client's own Make account, reading one document register.

### Warnings

Each run checks every active document and fires staged warnings at 60, 30, and 7 days before the action date, plus a custom early stage per document for long-lead items like leases. The action date is the expiry date, or for auto-renew contracts the last day to cancel or renegotiate. A contract expiring in 80 days with a cancel window closing in 20 days warns on the 20 day date, not the 80. Each stage fires once, so re-runs never duplicate a warning.

Warning text is drafted and held in the register for review. Documents renewed by asking someone else, like an insurance certificate from a broker, get a drafted renewal request held for the owner to send. A document past its action date moves to Past due and escalates to the owner the same day. A document with no owner assigned is named as unowned instead of failing quietly. Renewed and closed documents stay silent, with the old date kept in the row for the record.

### Digest

The owner gets one digest per run: past due first, then inside 30 days, then inside 60 and early warnings, grouped by counterparty so everything owed to one client or broker reads as one block, with unowned items named.

## The human check

The build watches dates and prepares paper. It never signs, cancels, renews, or files anything. Anything leaving the business is drafted, never sent: the renewal request to a broker, the updated certificate to a client, the cancellation notice on a contract all wait for the owner to read and send. A past-due document escalates to the owner, and the build does not notify the counterparty that the business is out of compliance. That message, if it is sent, belongs to the owner. Renewing, and marking a document renewed or closed, are human acts.

## Proof it works

Built and tested on made-up data: eleven documents for a fictional business, run date fixed at December 11, 2026. The first warnings pass fired exactly 8 warnings: 1 past due permit escalated, 6 inside 30 days, 1 inside 60 days, and 1 named unowned because no document owner was assigned. The auto-renew contract expiring 80 days out warned on its cancel date 20 days out, not its expiry, which is the trap this build exists for. The broker-renewed policy got a renewal request drafted and held. The lease stayed silent at 300 days out, then warned once inside its custom 180 day window with no repeats for anything else. Renewed and closed documents stayed silent. The owner digest matched the warning log exactly, with both documents owed to the same client grouped in one block. Re-running changed nothing. The demo above was verified with a plain expiry, an auto-renew contract, and invalid input.

## Honest limits

- Warning text in this version is templated from the register fields, not written fresh by AI. It can only say what the register holds, so it cannot invent a term or a date. An AI polish step can be added later without changing the human check.
- The register cannot warn about a document nobody entered. Setup includes a deliberate sweep of contracts, policies, and licenses, and that sweep is where most of the value is created.
- The build watches dates, not terms. It will warn that a contract auto-renews; it cannot tell the owner whether the rate is fair. That judgment is why the warning comes early.
- A linked file can still be the wrong file. The build checks that a link exists on renewal, not that the document inside is correct.

In this portfolio version, sheet tabs stand in for the real systems. A client version seeds the register from the client's files, links document files from the client's Drive, and sends warnings from the client's own mailbox. The shape of the flow does not change.

## One engine, pointed at documents

This build is the renewal reminders and certification expiry-register engine pointed at business documents: a register, staged warnings keyed to the date that matters, escalation when the date passes, and a human who owns each renewal. It is a clone with different columns and wording, not a separate invention. A client who needs contract renewals, staff credentials, and document expiry should be charged for one engine set up once, not three times.

## Who it fits

Contractors who must produce insurance certificates to get paid, vendors on client approved lists, nonprofits with permits and grant agreements, property managers, and any business with contracts that renew or expire. If a stale document can hold up payment or stop work, this is the build that sees the date 60 days early instead of during the panic.
