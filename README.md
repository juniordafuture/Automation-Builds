# Automation Builds

I build Make.com automations for small teams. Each build takes a job a team does by hand every week, does the legwork automatically, and keeps a person in charge of anything that goes out the door.

Every build here follows the same rules:

- Tested on made-up data first, before it ever touches a real account.
- Nothing sends, charges, or deletes without a human approving.
- Anything unusual gets held for a person to look at, instead of guessed at.
- You can try the builds live before we ever talk about setup.

## Try one live

Build 1 has a working demo. Type in an invoice and get the draft reminder back in under a second. Nothing is emailed and nothing is saved.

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

## How working with me looks

1. **Demo first.** You try the build live, on made-up data, before anything is set up.
2. **Setup inside your accounts.** I build it in your Make account, connected to your tools, so you own the whole thing.
3. **You stay in charge.** Anything that goes to a customer waits for your approval. Exceptions come to you, not around you.
4. **Care after launch.** I check the runs, fix what breaks, and adjust the rules as your team learns what it needs.

Good fits: small businesses, nonprofits, clinics, shops, and service teams with a weekly manual job that follows the same steps every time. Invoice chasing, donor thank-yous, lead follow-up, appointment reminders, review requests, daily digests.

## About

I am Dwayne Saxton. Background in client support, IT support, and cybersecurity training, now building automations with Make.com and AI tools. My training labs and security work live in my [cybersecurity portfolio](https://github.com/juniordafuture/cybersecurity-portfolio).

Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
