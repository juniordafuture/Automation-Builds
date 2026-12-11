# Build 1: Invoice payment reminders

**Try it live:** [demo form](https://juniordafuture.github.io/cybersecurity-portfolio/automation/). Type in an invoice, get the draft reminder back in under a second. Nothing is emailed and nothing is saved.

## The problem

Late invoices are money sitting still. Somebody on the team has to notice what is overdue, write the awkward follow-up, send it, remember who already paid, and do it again next week. It is the same steps every time, which is exactly the kind of work that should not need a person doing it by hand.

The risk of automating it badly is real too. Remind a client who already paid and you look sloppy. Email the wrong amount and you create a bigger problem than the late payment.

## What the build does

One system, three parts, all running inside the client's own Make account.

### Reply check, 8:00 AM ET

Before any reminders go out, the build checks the inbox for client replies. If a client wrote back saying they paid, that invoice is paused on the spot. No reminder ever goes to somebody who already told you they paid.

### Reminders, 9:00 AM ET

Open invoices that are due or overdue get a polite reminder drafted and sent on a set schedule, firmer as the invoice ages. Two safety holds run first:

- **Large amounts wait for a human.** Anything over the limit you set is held for approval instead of emailed.
- **Anything unusual waits too.** Missing details, odd amounts, or a brand-new client with no history get held for a look instead of guessed at.

### Morning digest, 9:30 AM ET

The owner gets one short email listing only the rows that need a human decision: what is held, what is stuck, what needs a call. Rows that need no action are not listed. No dashboard to check, no noise.

## How it protects you

- **A person approves what matters.** Large and unusual invoices never go out on their own.
- **Paid means stopped.** A client reply saying they paid pauses that invoice before the next reminder.
- **Tested before it touches real data.** The build is proven on made-up invoices first, then pointed at your sheet.
- **You own it.** It runs in your Make account, connected to your email and your sheet. If we stop working together, the build keeps running.

## Who it fits

Any small team that sends invoices and chases them by hand: service businesses, freelancers with steady clients, nonprofits billing sponsors or partners, clinics, shops that invoice on terms. If your open invoices live in a spreadsheet, or could, this build fits.

## Status

Built and tested end to end on made-up data, including the reply stop, the large-amount hold, and the morning digest. The demo form is live.

Want this running for your team? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
