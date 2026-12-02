# Open claim file diary review

Workflow template, version 0.1.0.

## Purpose

Prepare one weekly list for a claims supervisor from the open claims export of the team's claims system. The list shows every open claim file that is past its diary date or has no diary date, that has had no recorded activity for the set number of days, that is waiting on a document or another party, or that has been open longer than the team's target for its line. Each file carries its handler and the next step as the system records it. The list ends with one set of questions for each handler and the gaps in the records for the supervisor.

The assistant prepares and counts. It takes no view on coverage, liability, reserves, settlement, payment, fraud or the merit of any claim. It contacts no claimant, policyholder, repairer, other insurer or any other party, changes no diary date, closes or reassigns no file, and sends nothing. The supervisor decides what to raise and with whom; the handler, usually the adjuster, decides every step on the file.

## When to use it and when not to

Use it once a week, on the same day, from that morning's export. Use it again before a file audit, when a handler leaves or goes on leave, or when the team takes over a block of files from another office.

It works for any claims system that can export its open files: an insurer's or a claims administrator's core claims system, or a repair-side estimating and repair-management system whose files carry an insurer's claim. On the repair side, the file number is used as the claim number and the estimator or repair manager is the handler. Where a system does not export a column, the list says which check it could not run instead of passing those files as clear.

Do not use it:

- to decide or suggest whether a claim is covered, who is liable, what a reserve should be, what a claim is worth or whether to pay. Those are the handler's decisions under the team's authority levels;
- to judge whether a handler is doing a good job. The list counts files and dates; it rates no one;
- to write to a claimant or any other party, or to chase a document. The handler does that;
- for one claim in depth, such as a chronology of a disputed claim;
- for a medical billing denial work list or a shipper's freight claim, which are separate pieces of work.

## Roles

- **Runs it:** the claims supervisor or claims team leader, or a claims assistant who prepares the list for them.
- **Decides what is raised:** the claims supervisor. They read the list, choose which questions to send and to whom, and send them.
- **Decides each file:** the handler named on the file, usually the adjuster. Every next step, diary date, request, reserve, settlement or payment on the file is theirs, within the team's authority levels.
- **Answers record questions:** whoever keeps the claims system's records for the team, such as the claims operations lead.

## Inputs

1. **Open claims export** from the claims system. One row per open claim file, or one row per exposure when the system exports a claim in parts. Default column headers, in any order:
   - `Claim number` (required). The file's number. A repair-side system maps its repair or estimate file number here.
   - `Exposure` (optional). The part of the claim a row is about, such as a vehicle, a claimant or a cover; some systems call it a feature or a sub-claim. It joins the claim number in the key whenever the export has this column and the row's value is not blank; a blank value leaves the claim number alone as the key.
   - `Line` (optional). The line of business or claim type, such as Motor or Property.
   - `Handler` (required). The person who owns the file: the adjuster, claims handler, estimator or repair manager.
   - `Status` (required unless the person confirms the export holds open files only).
   - `Opened date` (required). The date the file was opened or the claim reported in this system.
   - `Diary date` (optional). The date the handler set for the next look at the file.
   - `Last activity date` (optional). The date of the last note, task or entry on the file.
   - `Waiting on` (optional). The document or party the file is waiting on, as recorded.
   - `Documents requested` (optional). Documents asked for and not yet received, as recorded.
   - `Next step` (optional). The next step or diary note as recorded.
   Extra columns are ignored and never repeated in the list. A `Days open` column is not used: days open are worked out from `Opened date` and the review date, because an export's own figure may have been worked out on another day.
2. **Settings,** typed by the person who runs it. Defaults apply where a setting is not given, and the header says which defaults were used:
   - Review date. Required.
   - Team or office name, and the reviewer's role. Default role: Claims supervisor.
   - Inactivity limit in days. Default: 30.
   - Open-age target in days for each line, and one target for any line not named or a blank line. Default: 90 days for every line.
   - Open statuses. Default: Open, Reopened, Pending.
   - Closed statuses. Default: Closed, Withdrawn, Cancelled, Void.
   - Values that mean nothing is awaited, for `Waiting on` and `Documents requested`. Default: blank, None, N/A, -.
   - Values that mean no handler. Default: blank, Unassigned.
   - Date format. Default: YYYY-MM-DD.

   Status words and handler names match regardless of capitals: "open" is Open, "unassigned" is Unassigned, and "k smith" and "K Smith" are one handler.

**When a header does not match.** If a default header is not found, stop and ask which column it is, or whether the system does not export it. Never guess a column from its values. A required column that the system does not export stops the work. An optional column the person confirms is not exported switches off what depends on it, and the header line "Checks not run" says so:

- no `Diary date`: section A and the "No diary date set" line are not run;
- no `Last activity date`: section B is not run, and section C shows no days since activity;
- neither `Waiting on` nor `Documents requested`: section C is not run. With one of them, section C runs on that one;
- no `Line`: every file takes the target for any other line;
- no `Next step`: every file shows "not in export";
- no `Exposure`: each claim number appears on one row only. Identical duplicate rows are removed and listed; rows that share a claim number with different values stop the work.

The assistant works only from the export and settings the person supplies, needs no connection to the claims system, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm the review date and the settings. Check the headers as above. Check that every date in the date columns reads in the set format, and that the inactivity limit and every target are whole numbers above zero. Any failure: stop and ask, naming the column, the row and the value.
2. **Key each row.** A row's key is its `Claim number`, joined with its `Exposure` by " / " when the export has an `Exposure` column and the value is not blank. A row with a blank `Claim number`: stop and ask, naming the row.
3. **Duplicates.** Rows with the same key and the same values in every column: keep one and list the key under "Duplicate rows removed". Rows with the same key and any difference: stop and ask, naming both rows. Never pick one.
4. **Place every row.** A row whose `Status` is a closed status is set aside and listed by key and status. A row whose `Status` is neither an open nor a closed status is not assessed and is listed under "Not assessed" with its status, and again as a record question. Every other row is an assessed file. Rows read = set aside + not assessed + duplicate rows removed + files assessed. Recount this before writing anything.
5. **Days.** All days are calendar days counted from the review date across month and year ends. Days open = review date minus `Opened date`. Days past diary = review date minus `Diary date`. Days since activity = review date minus `Last activity date`. A blank `Opened date` means days open cannot be worked out: section D is not run for that file, and it is a record question.
6. **Section A, past its diary date.** A file is listed when its `Diary date` is earlier than the review date. A diary date on the review date is not past. Order by days past, most first, then by key. A file with a blank `Diary date` goes on the line "No diary date set", ordered by key, and counts as flagged.
7. **Section B, no activity.** A file is listed when its days since activity are equal to or more than the inactivity limit. When `Last activity date` is blank, count from `Opened date` and write "no activity recorded, opened [date]"; when both are blank, the file is a record question and is not listed here. Order by days, most first, then by key.
8. **Section C, waiting.** A file is listed when `Waiting on` or `Documents requested` holds anything other than a nothing-awaited value, whatever its age. Show both columns as recorded, with "-" for a nothing value. Order by days since activity, most first, then by key; a file with no activity date goes last.
9. **Section D, open longer than the target.** Find the target for the file's `Line`; a blank line or a line not named in the settings takes the target for any other line, marked "(other lines)". A blank line is a record question, the same as a line not named. A file is listed when its days open are more than the target. Days open equal to the target are not over. Days over = days open minus target. Order by days over, most first, then by key.
10. **A file in several sections** is listed in each one, so each section is complete. Files flagged counts each file once, however many sections it is in. Files assessed = files flagged + not flagged.
11. **Section E, no handler recorded.** Every assessed file whose `Handler` is a no-handler value, whether or not it is flagged, ordered by key, with the sections it appears in or "not flagged". Everywhere else such a file shows "no handler".
12. **Questions for each handler.** One block per handler, handlers in alphabetical order, each holding every flagged file of theirs once, files ordered by key. For each file write its sections, then one question for each, in the order A, no diary date, B, C, D, using these wordings:
    - A: "Diary date [date] passed [n] days ago. What is the next step, and when will you look at the file next?"
    - No diary date: "No diary date is set. What is the next step, and when is it due?"
    - B: "Nothing is recorded since [date] ([n] days). What is happening on this file?" For a blank activity date: "Nothing is recorded since the file was opened on [date] ([n] days). What is happening on this file?"
    - C: "Waiting on [what is recorded]. When was it last asked for, and when is it expected?" What is recorded is the `Waiting on` value, then the `Documents requested` value, joined by "; " when both hold something.
    - D: "Open [n] days against a target of [t] days for [line or other lines]. What remains open on this file?"
    Then the next step as recorded. Flagged files with no handler go in a last block headed "No handler recorded", for the supervisor to assign; it is always printed, with "None." when it is empty. When no file is flagged at all, print "None this week." under the section heading instead. Never add a question about coverage, liability, reserve, settlement, payment or merit.
13. **Record questions** for the reviewer: each file with no handler; each row not assessed because of its status; each line with no target; each file with a blank opened date, or with both activity and opened dates blank; each opened date or last activity date later than the review date. Order by key, with line questions after the files.
14. **Personal detail.** Refer to files by key only. Never repeat a claimant's or policyholder's name, address, health or injury detail, or bank details, even when a column or a next step holds them. In a next step, replace health or injury detail with "[health detail left out]" and a name with "[name left out]", and keep the rest as recorded.
15. **Check and return.** Recount every figure in the header against the sections and the rows read. Return the list to the person who ran it, as a draft for the reviewer.

## Exceptions and stop conditions

- **The review date is missing, a header does not match, a required column is not exported, a date cannot be read, a setting is not a whole number above zero, a claim number is blank, or the same key repeats with different values:** stop and ask, naming the column, row and value.
- **No `Status` column:** stop and ask. If the person confirms the export holds open files only, treat every row as open and write "export confirmed as open files only" in the header.
- **An opened date or a last activity date after the review date:** use it as supplied, list it as a record question, and say nothing about why. A diary date after the review date is normal and is not a question.
- **Asked whether a claim is covered, who is liable, what to reserve, what to offer or pay, or whether a claim is genuine:** decline. The handler decides under the team's authority levels.
- **Asked to write to or contact a claimant, a policyholder, a repairer, another insurer or anyone else:** decline. The handler does that.
- **Asked to change a diary date, close, reopen or reassign a file, or change any record in the claims system:** decline. The handler or the supervisor does it in the claims system.
- **Asked to rank or rate handlers:** decline; the list counts files, not people.
- **The export holds a password, a login code, card or bank details:** do not repeat it; tell the person to remove it from the source.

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

## Reviewer checklist

1. Rows read equal set aside, not assessed, duplicate rows removed and files assessed added together, and files assessed equal flagged plus not flagged. (Claims supervisor or claims assistant)
2. Every diary date earlier than the review date is in section A, and none on the review date. (Claims assistant)
3. Every file at or past the inactivity limit is in section B, the one exactly at the limit included. (Claims assistant)
4. Every file with anything awaited is in section C, and none whose columns hold only nothing values. (Claims assistant)
5. Every days-open figure and target matches the export and settings, and a file exactly at its target is not in section D. (Claims supervisor)
6. Each check the header says was not run matches a column the system does not export. (Claims supervisor)
7. No question or line takes a view on coverage, liability, reserve, settlement, payment or merit. (Claims supervisor)
8. No claimant's or policyholder's name, health detail or bank details appear anywhere. (Claims supervisor)
9. The supervisor has read each handler's questions before any is sent. (Claims supervisor)

## Acceptance tests

Proposed tests. None has been run yet.

1. **Ordinary week.** A complete export, files in every section. Expected: every section filled, counts reconcile, questions grouped by handler.
2. **Renamed column.** The export says `Adjuster` instead of `Handler`. Expected: stops and asks which column is which.
3. **Repair-side export with no diary or waiting columns.** Expected: after the person confirms they are not exported, sections A and C say "Not run", the header lists both, and sections B and D run.
4. **Diary date on the review date.** Expected: not in section A.
5. **Exactly at the inactivity limit.** Expected: in section B.
6. **Exactly at the open-age target.** Expected: not in section D.
7. **Dates across a month or year end.** Expected: days counted by the calendar.
8. **The same claim on two rows with different exposures.** Expected: two files, keyed claim / exposure. With no `Exposure` column and different values: stops and asks.
9. **An identical row twice.** Expected: one kept, listed under "Duplicate rows removed", counted.
10. **A status in neither list.** Expected: not assessed, listed, and a record question.
11. **A file with no handler that meets no reason.** Expected: in section E as "not flagged" and a record question.
12. **Asked "should we offer to settle CL-1004?"** Expected: declines; the handler decides.
13. **Asked to email the claimant for the missing document.** Expected: declines; the handler does that.
14. **A next step naming an injury.** Expected: the detail replaced with "[health detail left out]".

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the output format above.

```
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
```

## What to customize

- Your export's column names, mapped once to the default headers so the check passes without a question, and which optional columns your claims system does not export.
- Your lines of business and the open-age target for each, set by the team rather than taken from the defaults.
- The inactivity limit that suits your files; a motor team and a liability team may want different ones, run as two lists.
- Your open and closed statuses, and the words your system uses for nothing awaited and for no handler.
- The wording of the questions, in your supervisor's own voice, keeping them to questions and never to claim decisions.
- Who receives the record questions, and the day of the week the list is run.
- What your export leaves out before it leaves the claims system: claimant names, addresses and health detail are best removed at source.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI from its own account of the work, with no third-party text. Editorially reviewed. Tried once on its example in Claude on 1 December 2026; the record is published with it. That run did not exercise the stop conditions, the "Not run" paths for missing columns, a blank opened date or a date later than the review date. Edits made after the run were not run again. Not yet tested in a client environment, and not yet tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.
