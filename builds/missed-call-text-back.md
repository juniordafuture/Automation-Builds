# Missed-call text-back

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/missed-call-text-back.html)**

**Try it live:** [demo form](../demos/missed-call-text-back.html). Enter your missed calls per week and average job value, get the estimate and the exact text your caller would receive. Nothing is saved and no text is sent.

## The problem

A missed call during a job is usually a lost job. The phone rings while the crew is on a roof, under a sink, or with a patient. The caller does not leave a voicemail. They dial the next business on the list, and whoever answers first gets the work.

The owner never sees the loss. There is no invoice for the job that went to a competitor and no line item for the calls that rang out. The cost is invisible, which is why nobody fixes it.

## What the build does

The moment a call ends unanswered, the build checks its rules, then texts the caller back within a minute with a message the owner approved in advance: "Hi, this is {business}. Sorry we missed your call. What can we help with? Reply here and we will get right back to you."

Three parts, all running inside the client's own Make account.

### Suppress

Every call gets one outcome, checked in priority order. Answered calls are skipped. Spam-flagged numbers are suppressed, because texting them back confirms a live line. Calls during quiet hours are held for a morning follow-up instead of getting a 2 AM text. Do-not-contact numbers are suppressed with no exceptions. Anyone already texted that day is suppressed, so three rings earn one text, not three. Every decision is written down with its reason.

### Send

Calls that pass the rules get the approved template text, logged with the time and message. The caller gets an answer while they are still deciding who to hire.

### Owner alert

The owner gets one summary: who called, when, who was texted, and who is waiting on a morning follow-up. Replies are the owner's to answer, with the caller's number and what they asked for in front of them.

## The human check

The first message is a fixed template the owner approved. Quotes, prices, and booking promises stay with the owner. The automation opens the conversation and captures what the caller needs. A person closes the job.

Held and suppressed calls stay visible with the reason written in, so the owner can see exactly what the automation decided and override it. Anyone who texts STOP goes on the do-not-contact list permanently, and the check runs before every send.

## Proof it works

Built and tested December 11, 2026, on a test sheet with twelve made-up calls for one fictional plumbing company, all 555 numbers. The only emails the build sent went to the builder's own address.

- Exactly the five calls that should text did, including a caller last texted three days earlier, a caller with no name on file, and a call at 8:59 PM, one minute before quiet hours.
- The traps held: an answered call skipped, a spam number suppressed, calls at 10:40 PM, 7:15 AM, and exactly 9:00 PM held for quiet hours, a do-not-contact number suppressed, and a caller already texted that day suppressed as a repeat.
- The owner alert listed the 5 texted and 3 held calls in one email.
- Re-runs are safe. Running it again sends no duplicate texts and no second alert.

## Honest limits

- The demo estimate assumes every missed call was a job worth your average value. That is an upper bound, labeled as such, and it uses only your numbers. No industry statistics anywhere.
- Caller name depends on what the phone system provides. Unknown callers still get the text.
- A robocall the provider did not flag as spam may get one polite text. The owner sees it in the log.
- In this portfolio version, sheet tabs stand in for the phone system. A client version triggers from the phone system the business already uses, such as OpenPhone, RingCentral, Dialpad, or Twilio, and sends from the business number so replies land where the owner already works.

## Who it fits

Any phone-first business that misses calls during jobs: plumbing, HVAC, electrical, roofing, dental and medical offices, salons, auto shops, law offices, home services. If callers who cannot reach you just dial the next business, this build answers first.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule. The demo form is live.

Want missed calls texted back for your business? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
