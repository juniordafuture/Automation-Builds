# Appointment reminders and no-show recovery

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/appointment-reminders.html)**

## The problem

A no-show burns a paid hour twice. The slot sits empty, and the person who would have taken it was never asked, because working the waitlist by hand takes longer than the window to fill the slot.

Reminding is inconsistent too. Some clients get a reminder, some get two, some get none, and nobody has a clean list of who is still unconfirmed for tomorrow.

## What the build does

Two automations run in order each morning, inside the client's own Make account.

### Reminders, drafted on a fixed schedule

Every booked appointment is checked against the same rules. Two days out, a 48-hour reminder is drafted. The day before, a 24-hour reminder is drafted for anyone still unconfirmed, never more than the cap you set. A client who books late gets the 24-hour reminder only, never a catch-up double send.

Confirmed, cancelled, and rescheduled appointments are left alone. A client who opted out is suppressed and logged. A client with no contact details on file is flagged for a call instead of reminded. Every action writes a log row, so there is an audit trail of what was drafted, suppressed, or flagged.

### Waitlist offers and the morning digest

When a slot opens, an offer is drafted to the next person on the waitlist, in order. Both rows are marked the moment the offer is drafted, so a slot is never offered twice and the same person is never offered two slots in one run. An already-filled slot is never re-offered.

Then the owner gets one digest: tomorrow's unconfirmed appointments that need a call, plus anyone flagged for missing contact details. No dashboard to check, no noise.

## The human check

Waitlist offers are held for owner approval before anything is sent, because a wrong offer double-books the day. Reschedules are recorded and drafted, and a person confirms the new time. Anything with a price, a fee, a policy exception, or an apology in it waits for a human.

The only words that may send automatically in a client version are the templated reminders, word for word as the owner approved them in advance, plus a templated confirmation receipt. Routine, pre-approved words can flow. Decisions wait for a person.

## Proof it works

Built and tested December 11, 2026, on a test sheet with twelve made-up appointments and four waitlist rows, all example.com addresses. The only emails the build sent went to the builder's own address.

- Reminder timing was exact: the appointment two days out got its 48-hour draft, both unconfirmed appointments tomorrow got 24-hour drafts, and the late booking got no catch-up double send.
- The traps held: confirmed, rescheduled, too-early, and at-cap appointments were untouched; the opted-out client was suppressed with no draft; the client with no email was flagged for a call.
- Waitlist order held: two open slots produced offers to the first two people waiting, in order. The filled slot produced no offer, and the person who had passed was skipped.
- The digest listed exactly the two unconfirmed appointments for tomorrow, with the missing-contact client listed separately.
- Re-runs are safe. Running both parts again drafted nothing new and offered nothing twice.

## Honest limits

- This build cannot make a client show up. It removes forgetfulness and the unworked waitlist from the problem and gives the owner a clean call list. The rest is human.
- Waitlist order is the order on the list. It can be sorted by preference or wait time, but someone still approves each offer.
- Quiet hours and the reminder cap are settings you control. Texting clients also means following texting consent rules for your area; the opt-out suppression here is the starting point, not legal advice.
- The demo estimate uses only your numbers plus one labeled assumption, half of empty slots refilled. It is not a promise and not an industry statistic.

In this portfolio version, sheet tabs stand in for the booking system, so the logic is proven on test data with no real accounts connected. A client version connects to the booking tool you already use and sends through your email or texting tool, with wording you approved. The shape of the flow does not change.

## Who it fits

Any appointment-based small team losing hours to empty slots: salons, repair and service shops, consultants, tutors, clinics, and trades that book visits. If your waitlist lives in someone's memory, this build works it in time.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule. The demo form runs only when a visitor submits it.

Want your waitlist worked before the slot goes cold? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
