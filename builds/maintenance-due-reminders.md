# Maintenance-due reminders

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/maintenance-due-reminders.html)**

## The problem

Recurring service revenue only happens if somebody triggers it. The tune-up, the cleaning, the oil change, the filter swap: each one is due on a cycle the business already knows, and each one quietly does not happen when nobody sends the reminder. The customer is not refusing. They forgot, the same way the business forgot to ask.

The business loses the most predictable revenue it has, the kind that fills slow weeks. The customer skips maintenance and pays later in breakdowns and bigger repairs. Both sides lose to the same missing reminder.

## What the build does

Two automations run in order each week, inside the client's own Make account.

### Find who is due

Next due date is always computed from last service plus the interval for that service, never typed by hand. A customer is due when that date falls inside the lead window or has already passed. Before anyone is queued, suppression checks run: already booked, opted out, serviced elsewhere, and no longer applies. Every suppressed row carries its reason in plain language.

No-longer-applies records, equipment replaced, a pet that passed away, a vehicle sold, are suppressed permanently and flagged for the owner to archive. A reminder about a deceased pet or a scrapped car is the kind of mistake customers remember, so those records are never contacted under any batch pressure.

### Draft, send, and collect replies

Reminders are drafted for queued customers, most overdue first, capped at a weekly batch limit so the business never invites more bookings than it can serve. The rest stay queued for next week. Only drafts the owner approved are sent, with the sent date stamped. Replies land in one booking digest for the front desk. Nothing is auto-booked, and no price is ever quoted.

## The human check

Every draft waits for owner or front desk approval. The build collects interest; a person confirms the actual slot, because calendars have constraints a sheet does not know. Sensitive records are never contacted and never deleted by the build. The owner archives them.

## Proof it works

Built and tested December 11, 2026, on fourteen made-up service records with a 30-day lead window and a batch limit of 4.

- Exactly the eight due customers queued, including the filter swap due that exact day. The customer serviced six months ago on a 12-month cycle stayed silent.
- All four suppression traps held: already booked, opted out, serviced elsewhere, and the no-longer-applies record, each with the right reason written into the row.
- The customer already reminded this cycle got no second draft.
- The batch cap drafted the four most overdue first and left the rest queued. Approving two sent exactly those two. A simulated reply landed in the booking digest, and nothing was booked.
- Re-runs changed nothing.

## Honest limits

- Drafts come from wording the owner approves once, filled in with each customer's name, service, and dates. That is deliberate: reminders should sound like the business, every time.
- The build cannot know about service done elsewhere unless someone records it. The first batch doubles as a list cleanup, and the owner should expect that.
- Intervals are set by the business, not medical or mechanical advice. A technician or vet can override any record, and the override wins.

In this portfolio version, sheet tabs stand in for the service records. A client version connects to the system the business already keeps, ServiceTitan, Jobber, Housecall Pro, practice software, or the front desk spreadsheet, and sends from the business's own email after approval.

## Who it fits

HVAC, dental and vet clinics, auto shops, pest control, appliance service, any business whose work repeats on a cycle and whose schedule has gaps past customers should be filling.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule. The demo form is live and only runs when a visitor submits it.

Want this running for your team? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
