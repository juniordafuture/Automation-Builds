# Intake form to records

**[Try the live demo](https://juniordafuture.github.io/Automation-Builds/demos/intake-form-records.html)**

Demo form page is in this repo at demos/intake-form-records.html. The public try-it link goes live once GitHub Pages is enabled for this repo. Nothing is saved and no email is sent by the demo.

## The problem

A new client fills out an intake form. Then a staff member retypes it into the real system: the CRM, the practice software, the case list, the spreadsheet that actually runs the office. Every field is typed a second time, by a person, between other tasks.

The hidden cost is the retyping itself, the errors it introduces, a transposed phone digit means the reminder never arrives, and the delay: the form sits in an inbox until someone has a spare ten minutes, so the new client's first experience of the business is silence. Duplicate records pile up too, because retyping rarely includes checking whether this person is already in the system.

## What the build does

Two automations run in order, inside the organization's own Make account. Nothing reaches the real record list until it has passed validation and duplicate checks. Bad data is stopped at the door, where it is cheap, instead of cleaned out of the system later, where it is not.

### Validate and stage

Each new submission is checked before any record exists: required fields present, email shaped like an email, phone digits sane, no placeholder text like "test" in the name. Each submission carries an idempotency key from the form's submission ID, so the same submission processed twice creates one staged row, never two. Clean submissions stage as Ready. Problems stage as Needs fix with the specific issue named, and a short follow-up asking for exactly the missing field is drafted and held for staff approval. The client hears from a person, quickly, instead of hearing nothing.

A submission flagged as a minor, or with a guardian named, is held for staff review before any record is created, whatever the other checks say.

### Match and promote

Each Ready row is checked against existing records by email, then phone, with emails lowercased and phones compared digits only so formatting differences do not hide a duplicate. No match: the record is created once, with only the destination fields copied. Extra detail the form collected stays in staging, visible to staff, instead of spreading into every system. A match, or a near match, same phone different email: the row is held as a possible duplicate with the existing record named beside it.

## The human check

Duplicates are a human decision, always. Two people share phone numbers, families share emails, and one person submits twice with a typo. An automatic merge can fuse two clients' histories, which in a clinic or law office is a serious error. The build does the finding and the side-by-side showing. A person chooses merge, create anyway, or discard. The build never merges, deletes, or overwrites an existing record, and it never emails a new client on its own. Follow-ups are drafts held for approval.

## Proof it works

Built and tested December 11, 2026, on a test sheet with thirteen made-up submissions against five existing records, all example.com addresses at a fictional organization. The only email the build sent went to the builder's own address.

- Exactly four records were created: a clean new client, a clean submission whose extra sensitive form notes stayed in staging and never copied over, and two different people who share a name but not an email or phone, promoted as separate records because same name alone is not a duplicate.
- The same submission sent twice was ignored by its submission ID. No second staged row, no second record.
- Three rows held as duplicates with the existing record named: an exact email match, a same-phone different-email case, and an existing client asking about a second service, held with a note that create anyway may be the right call. Nothing was merged or overwritten, and no existing record changed.
- Four rows held for fix, each naming its issue, missing phone, malformed email, placeholder name, too-short phone, each with a follow-up draft held for approval.
- A minor with a guardian named was held for staff review even though every field was clean.
- The summary agreed with the sheet: 13 submissions, 4 promoted, 3 held as duplicates, 4 held for fix, 1 minor review, 1 duplicate submission ignored. Re-running the validation step changed nothing.

## Honest limits

- Validation catches shape, not truth. A well-formed fake phone number passes. The build guarantees clean, consistent records, not honest ones.
- Duplicate matching by email and phone misses people who changed both. Some duplicates will still be created and found later by staff. The build reduces them sharply; it does not abolish them.
- In this portfolio version, sheet tabs stand in for the form tool and the record system, and staging formula columns handle the normalized email and phone lookups that Make reads before deciding. The checks are rules-based, no AI involved. A client version takes submissions from the form tool already in use, Google Forms, Typeform, Jotform, or the website form, and lands records in the real destination. Where that destination has no import path at all, the build's value drops to a clean staging sheet. That is still better than retyping, and the pitch should say exactly that.

## Who it fits

Clinics, law offices, nonprofits, coaches, agencies, any office where new people arrive through a form and land in a record system. The buyer is the office manager whose staff are the integration between two tools that should already talk.

## Status

Built and verified December 11, 2026, on test data only. Nothing emails on a schedule.

Want intake forms landing as clean records without the retyping? Connect with me on [LinkedIn](https://www.linkedin.com/in/dwaynesaxtonjr/).
