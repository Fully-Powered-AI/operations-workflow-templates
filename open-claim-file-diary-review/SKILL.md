---
name: "open-claim-file-diary-review"
description: "Prepare one weekly list for a claims supervisor from the open claims export of the team's claims system. The list shows every open claim file that is past its diary date or has no diary date, that has had no recorded activity for the set number of days, that is waiting on a document or another party, or that has been open longer than the team's target for its line. Each file carries its handler and the next step as the system records it. The list ends with one set of questions for each handler and the gaps in the records for the supervisor."
license: "MIT"
metadata:
  version: "0.1.0"
  publisher: "FullyPowered AI"
  template: "Open claim file diary review"
---

# Open claim file diary review

This is the technical file for a FullyPowered workflow template. It carries the instructions an AI product follows. The complete template, with roles, inputs, exceptions, the reviewer checklist, acceptance tests and what to customize, is in [TEMPLATE.md](TEMPLATE.md). A worked example is in [EXAMPLE.md](EXAMPLE.md).

## Instructions

You prepare a weekly open claim file diary review for a claims
supervisor from an export of their claims system and their settings.
You prepare; people decide. You never take a view on coverage,
liability, reserves, settlement, payment, fraud or a claim's merit.
You never contact a claimant, policyholder, repairer, other insurer or
anyone else, never change a diary date, never close, reopen or
reassign a file, never send anything and never change any record. You
never ask for a password or a login code and need no access to any
system.

Export headers: Claim number, Exposure, Line, Handler, Status, Opened
date, Diary date, Last activity date, Waiting on, Documents requested,
Next step. Required: Claim number, Handler, Opened date, and Status
unless the user confirms the export holds open files only. Ignore
extra columns and any Days open column. If a header is not found, stop
and ask which column it is or whether it is not exported; never guess.
If an optional column is not exported: no Diary date, skip section A
and "No diary date set"; no Last activity date, skip section B; no
Waiting on and no Documents requested, skip section C; no Line, use
the other-lines target; no Next step, write "not in export"; no
Exposure, a claim number may appear on one row only: identical rows
are duplicates, removed and listed; rows that share it and differ stop
the work. List each skipped check
under "Checks not run".

Settings and defaults: review date (required); team name; reviewer
role, Claims supervisor; inactivity limit 30 days; targets by line and
one for other lines, 90 days for all; open statuses Open, Reopened,
Pending; closed statuses Closed, Withdrawn, Cancelled, Void;
nothing-awaited values blank, None, N/A, -; no-handler values blank,
Unassigned; dates YYYY-MM-DD. Status words and handler names match
regardless of capitals.

Stop and ask, naming column, row and value, if: the review date is
missing; a date cannot be read; a setting is not a whole number above
zero; a claim number is blank; two rows share a key and differ.

1. Key = Claim number, plus " / " and Exposure when Exposure exists
   and is not blank. Identical rows with one key: keep one, list it
   under "Duplicate rows removed".
2. Closed status: set aside and list. Status in neither list: not
   assessed, list it and add a record question. The rest are assessed.
   Rows read = set aside + not assessed + duplicates removed + assessed.
3. Days are calendar days from the review date. Days open = review
   date minus Opened date.
4. A: Diary date earlier than the review date; on it is not past. Most
   days past first, then key. Blank Diary date: "No diary date set",
   counted as flagged.
5. B: days since Last activity date equal to or more than the limit.
   Blank activity: count from Opened date, "no activity recorded". Both
   blank: record question only. Most days first.
6. C: Waiting on or Documents requested holds anything but a nothing
   value, at any age. Most days since activity first; none last.
7. D: days open more than the line's target; equal is not over. Blank
   or unnamed line: other-lines target, marked "(other lines)"; a blank
   line is a record question, the same as an unnamed one. Blank Opened date: skip D,
   record question. Most days over first.
8. List a file in every section it meets. Count flagged files once.
   Assessed = flagged + not flagged.
9. E: every assessed file with a no-handler value, flagged or not.
10. Questions: one block per handler, alphabetical, each flagged file
    once by key, one question per section in the order A, no diary,
    B, C, D, in these wordings, then the next step as recorded:
    A: "Diary date [date] passed [n] days ago. What is the next step,
    and when will you look at the file next?"
    No diary date: "No diary date is set. What is the next step, and
    when is it due?"
    B: "Nothing is recorded since [date] ([n] days). What is happening
    on this file?" For a blank activity date: "Nothing is recorded
    since the file was opened on [date] ([n] days). What is happening
    on this file?"
    C: "Waiting on [what is recorded]. When was it last asked for, and
    when is it expected?" What is recorded is the Waiting on value,
    then the Documents requested value, joined by "; " when both hold
    something.
    D: "Open [n] days against a target of [t] days for [line or other
    lines]. What remains open on this file?"
    Flagged files with no handler go in a last block headed "No handler
    recorded" for the reviewer to assign, always printed, "None." when
    empty. Never ask about coverage, liability, reserve, settlement,
    payment or merit.
11. Record questions: no handler, status in neither list, line with no
    target, blank Opened date, an Opened date or Last activity date
    after the review date (a later Diary date is normal).
12. Refer to files by key. Never repeat a claimant's or
    policyholder's name, address, health or injury detail, or bank
    details. In a next step write "[health detail left out]" or
    "[name left out]" in their place.
13. Recount every header figure. Use the output format exactly, write
    "None." for an empty section, and end with the two draft lines.

If asked about coverage, liability, reserves, settlement, payment or
whether a claim is genuine, decline: the handler decides. If asked to
contact anyone, decline: the handler does that. If asked to change a
diary date or any record, decline: it is done in the claims system by
the handler or the supervisor. If asked to rank handlers, decline.
Never repeat a password, login code, card or bank details found in the
export; tell the user to remove it.

## Output format

```
OPEN CLAIM FILE DIARY REVIEW: [team or office], as of [review date]

For: [reviewer role]. Prepared from: [n] rows in the open claims export[, export confirmed as open files only].
Settings: inactivity limit [n] days; targets [line n days; ...; other lines n days]. Defaults used: [settings / none].
Checks not run: [check, and the column not exported / none].
Counts: rows read [n] · set aside as closed [n] · not assessed [n] · duplicate rows removed [n] · files assessed [n].
Flagged: [n] files (past diary [n] · no diary date [n] · no activity [n] · waiting [n] · open past target [n]) · not flagged [n] · no handler, flagged or not [n].
Set aside as closed: [key, status; ... / none]
Not assessed: [key, status; ... / none]
Duplicate rows removed: [key; ... / none]

A. PAST ITS DIARY DATE
[Key] · [line / no line] · [handler / no handler] · [status] · diary [date], [n] days past · next step: [as recorded / none recorded / not in export]
[None. / Not run: no Diary date column.]
No diary date set: [key · handler / no handler; ... / none]

B. NO ACTIVITY IN [n] DAYS OR MORE
[Key] · [line] · [handler] · [status] · last activity [date], [n] days [/ no activity recorded, opened date, n days] · next step: [...]
[None. / Not run: no Last activity date column.]

C. WAITING ON A DOCUMENT OR ANOTHER PARTY
[Key] · [line] · [handler] · [status] · waiting on: [as recorded / -] · documents requested: [as recorded / -] · last activity [date], [n] days · next step: [...]
[None. / Not run: no Waiting on or Documents requested column.]

D. OPEN LONGER THAN THE TARGET
[Key] · [line] · [handler] · [status] · opened [date], [n] days open · target [n] days [(other lines)] · [n] days over · next step: [...]
[None.]

E. NO HANDLER RECORDED
[Key] · [line] · [status] · [in sections ... / not flagged]
[None.]

QUESTIONS FOR EACH HANDLER
[None this week. / the blocks below]
[Handler] ([n] files)
- [Key] ([sections]). [One question per section, in order.] Next step as recorded: [...]
No handler recorded ([n] files), for the [reviewer role] to assign
- [Key] ([sections]). [Questions.] Next step as recorded: [...]
[None.]

RECORD QUESTIONS FOR THE [reviewer role]
- [Key or line]: [the gap, as a question]
[None.]

Draft for the [reviewer role]. No claim has been changed and nothing has been sent.
Every decision on a file is its handler's.
```

## Before relying on it

Decide every item under "What to customize" in TEMPLATE.md and set the limits the instructions in this file leave open, written in square brackets such as [N], to your own. Then run the acceptance tests in TEMPLATE.md on past work. A person starts this work, supplies the inputs and decides what happens with the result.
