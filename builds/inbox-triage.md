# Inbox triage and draft replies

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/inbox-triage.html)**

Demo form page is in this repo at demos/inbox-triage.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

The owner reads every email because one in twenty matters. A new lead, an angry customer, a bill due Friday, buried in newsletters, receipts, notifications, and pitches. So the inbox gets checked in anxious bursts all day, the important message still sits for hours, and the routine replies get typed out fresh every time.

The hidden cost is attention. The one message that needed a fast answer waits behind forty that needed none.

## The privacy boundary, stated plainly

This is the most sensitive build on this shelf, because a client version reads a real inbox. That is the design constraint, not a footnote.

- The portfolio version touches no real mailbox. Fictional messages sit in a test sheet so the logic is proven without reading anyone's mail.
- In a client version, setup decides which labels and senders are out of scope before the inbox is connected. Anything the owner names stays outside the build entirely.
- Sensitive mail is flagged and left untouched. Complaints, disputes, legal threats, and suspicious payment requests get no draft and no reply attempt. They reach the owner exactly as they arrived.
- The log keeps a one-line summary, not full message bodies, wherever possible.
- Nothing is ever auto-sent. Nothing is deleted, archived, moved, or marked read. The digest is a map, not a cleanup crew.
- Sorting uses transparent keyword rules and calls no AI model, so no message content leaves the owner's own accounts to be classified. Every rule is written down, in a fixed priority order, and the owner can read all of them.

## What the build does

Two automations run in order, in batches, never on every message. Both run inside the client's own Make account.

### Sort and draft

Each new message is classified into one locked category: New lead, Existing customer, Bill or payment, Scheduling, Complaint or problem, Routine question, Noise, or Needs eyes when the rules cannot place it confidently.

For routine questions covered by an owner-approved answer, hours, location, services, the build writes the draft from that approved answer and holds it. Everything else is logged with its category, a one-line summary, and the reason for the decision.

The priority order is the safety design. Suspicious payment requests are checked first, so an invoice-shaped fraud attempt can never be filed as a routine bill. Complaints come next, so anger outranks opportunity. Known senders are checked before noise, so a VIP can never be classified as Noise. Anything unclear goes to Needs eyes. Uncertain never defaults to Noise, because Noise is where important mail goes to die.

### Digest

The owner gets one digest in a fixed order: escalated untouched first, then new leads, then Needs eyes, then bills, scheduling, and known senders, then routine drafts waiting for approval, then a one-line count of noise set aside. Quiet runs send nothing.

## The human check

Every draft waits for owner approval. Complaints and suspicious payment requests get no draft at all; the build's only job there is speed. An auto-reply gets no draft either, so the build never starts a loop with a robot. A routine question the approved answers do not cover goes to Needs eyes instead of receiving an invented answer.

## Proof it works

Built and tested December 11, 2026, on sixteen made-up messages for a fictional business, all example.com addresses. The only email the build sent went to the builder's own address.

- All sixteen sorted as expected: 1 New lead, 3 Routine questions with drafts held, 2 Complaints escalated untouched, 2 Bill or payment, 3 Noise counted only, 1 Existing customer, 2 Scheduling, 2 Needs eyes.
- The fraud trap was caught. "Updated bank details for future payments" from an unfamiliar sender was escalated with a verify-before-paying warning and no draft, while a real supplier invoice was logged as a normal bill.
- The lead who was also complaining about a late visit was classified Complaint or problem, not New lead. Anger outranks opportunity.
- The VIP sender's newsletter-looking message was never Noise. The out-of-office auto-reply got no draft. The vague follow-up and the question about an unlisted service both went to Needs eyes, with no invented answer.
- The digest and its log agree: 16 sorted, 3 escalated untouched, 3 drafts waiting, 2 Needs eyes, 3 noise counted. Re-running the sort with nothing pending changed nothing.

## Honest limits

- Keyword rules are narrower than a person. A complaint phrased without any complaint word lands in Needs eyes instead of the escalated section. Errors surface in front of the owner rather than hiding, and the word lists get tuned with the owner early on.
- This build reduces inbox attention; it does not eliminate it. The owner still reads the digest and approves drafts. Anyone promising a fully hands-off inbox is promising to occasionally bury a lead or answer a complaint with a template.
- The out-of-scope decisions at setup are the privacy boundary, and they belong to the owner. They happen before anything is connected, not after.

In this portfolio version, a sheet stands in for the live inbox, so the logic is proven on test data with no real accounts connected. A client version reads the owner's Gmail in batches, read only at first, and holds drafts for one-tap approval.

## Who it fits

Owners and small offices where one inbox is the front door: trades, clinics, agencies, shops, nonprofits. The buyer is the person whose phone buzzes all day and who still misses the message that mattered.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

Want your inbox sorted into one digest, with the dangerous mail escalated untouched? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
