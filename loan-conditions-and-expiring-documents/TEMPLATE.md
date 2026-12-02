# Loan conditions and expiring documents list

Workflow template, version 0.1.0.

## Purpose

Prepare one morning list for a loan processor from three exports of the loan origination system: the pipeline, the conditions and the documents. The list shows every loan file still in the pipeline with its open conditions by stage as the system records them and who owes each one; every document whose recorded expiry date falls before the file's estimated closing date, or has already passed; and every file whose estimated closing or rate lock expiration falls within the processor's own windows, has passed, or whose lock expires before its estimated closing. It ends with the open conditions gathered by who owes them and the gaps in the records.

The assistant lists and counts what the exports record. It makes no credit, underwriting, pricing or eligibility judgment, says nothing about whether a loan should close, fund or be approved, gives no advice to a borrower, contacts no one, clears or waives no condition, and changes no record. The processor and the loan officer decide every next step; the underwriter decides every condition.

## When to use it and when not to

Use it every working morning, from that morning's exports, before the processor starts chasing conditions. Use it again before a pipeline meeting with loan officers, when a processor takes over another processor's files, or when a run of closings is booked for the same week.

It works for any loan origination system, or mortgage broker's pipeline software, that can export its loan files, their conditions and their documents. Where a system does not export a column, the list says which check it could not run instead of passing those files as clear.

Do not use it:

- to judge or suggest whether a borrower qualifies, whether a condition is satisfied, whether a loan should be approved, close or fund, or what rate, price or programme fits. Those are the underwriter's and the loan officer's decisions;
- to advise a borrower on anything, or to write to a borrower, a title company, an appraiser or anyone else. The processor or loan officer does that;
- to clear, waive, add or change a condition, a date or any record in the loan origination system;
- to rate or rank loan officers, processors or borrowers;
- for a construction draw package, a title commitment's open items or a brokerage's contract milestones, which are separate pieces of work.

## Roles

- **Runs it:** the loan processor, or a processing assistant who prepares the list for them.
- **Decides what is chased, and with whom:** the loan processor, and the loan officer on their own files.
- **Decides each condition:** the underwriter, under the lender's own rules.
- **Answers record questions:** whoever keeps the loan origination system's records, such as the processing manager.

## Inputs

1. **Pipeline export** from the loan origination system. One row per loan file. Default column headers, in any order:
   - `Loan number` (required).
   - `Loan officer` (optional).
   - `Processor` (optional).
   - `Milestone` (required). The file's current milestone or status as recorded.
   - `Lock expiration` (optional). The rate lock expiration date as recorded. A blank value means no lock is recorded.
   - `Estimated closing` (required as a column; a blank value is allowed). The estimated or scheduled closing date as recorded.
2. **Conditions export** from the loan origination system. One row per condition. Default column headers, in any order:
   - `Loan number` (required).
   - `Condition ID` (required).
   - `Description` (required).
   - `Stage` (optional). The point the condition is due before, such as Prior to approval, Prior to documents, Prior to closing or Prior to funding.
   - `Owed by` (optional). Who must supply or act on the condition, as recorded: the borrower, the loan officer, the processor, the title company, the appraiser or another party.
   - `Requested` (optional). The date the condition was requested.
   - `Received` (optional). The date something was received against it.
   - `Status` (required).
3. **Documents export** from the loan origination system (optional). One row per document on file. Default column headers, in any order:
   - `Loan number` (required when the export is supplied).
   - `Document` (required when the export is supplied). The document's name as recorded.
   - `Expires` (required when the export is supplied). The expiry date as recorded; a blank value means none is recorded.
   Extra columns in any export are ignored and never repeated in the list. A borrower name, credit score, income, asset or loan amount column is ignored. A days-to-close or days-to-expiry column is not used: every day count is worked out from the dates and the review date.
4. **Settings,** typed by the person who runs it. Defaults apply where a setting is not given, and the header says which defaults were used:
   - Review date. Required.
   - Lender or team name, and the reviewer's role. Default role: Loan processor.
   - Closing window in days. Default: 14.
   - Lock window in days. Default: 7.
   - Milestones that mean a file has left the pipeline. Default: Funded, Closed, Withdrawn, Cancelled, Denied.
   - Open condition statuses. Default: Open, Requested, Received, Under review.
   - Cleared condition statuses. Default: Cleared, Waived, Satisfied, Closed.
   - Stage order. Default: Prior to approval, Prior to documents, Prior to closing, Prior to funding.
   - Date format. Default: YYYY-MM-DD.

   Milestones, statuses, stages and who owes a condition match regardless of capitals: "prior to approval" is Prior to approval, and "borrower" and "Borrower" are one party, printed as first seen.

**When a header does not match.** If a default header is not found, stop and ask which column it is, or whether the system does not export it. Never guess a column from its values. A required column that the system does not export stops the work. An optional column the person confirms is not exported switches off what depends on it, and the header line "Checks not run" says so:

- no `Lock expiration`: the lock checks in section A are not run, and every file shows "lock not in export";
- no `Loan officer` or no `Processor`: every file shows "not in export" in that place;
- no `Owed by`: the grouping by who owes a condition is not possible. Section C shows "owed by not in export", section D prints "Not run: owed by not in export." and the record question about no one owing a condition is not asked;
- no `Stage`: the grouping by stage is not possible. Section C lists each file's conditions under one heading, "Stage not in export", and section D shows "stage not in export", and the record question about no stage is not asked;
- no `Requested`: conditions show "requested date not in export" and are ordered by condition ID;
- no `Received`: conditions show "received not in export";
- no documents export: section B is not run.

**Details the list never holds.** The work needs no account number, identity number or tax number, and never asks for one: these mean a borrower's bank, tax or identity numbers. Loan numbers are the system's file keys and are kept. Before anything else, read every header and value. Stop if any header names a Social Security number, tax identification number, account number, routing number, passport, driving licence, national identity number or date of birth; if any value outside `Loan number`, `Condition ID` and the date columns holds nine or more digits in a row, or digits in the shape 123-45-6789; or if any column records race, ethnicity, sex, age, marital status, national origin, religion, disability, familial status or receipt of public assistance. Name the column and the row, repeat no value, and ask the person to remove it at source and export again.

The assistant works only from the exports and settings the person supplies, needs no connection to the loan origination system, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm the review date and the settings. Run the check for details the list never holds. Check the headers as above. If a status is listed as both an open status and a cleared status in the settings, stop and ask which it is. Check that every date in the date columns reads in the set format (a blank date is not a failure; each rule below says what a blank means) and that each window is a whole number, zero or more. Any failure: stop and ask, naming the export, the column, the row and the value.
2. **Key each row.** A pipeline row's key is its `Loan number`. A condition's key is its `Loan number` and `Condition ID`, written "LN / ID". A document row is keyed by its `Loan number`, `Document` and `Expires` together. A blank `Loan number` in any export, or a blank `Condition ID`: stop and ask, naming the export and the row.
3. **Duplicates.** Rows in the same export with the same key and the same values in every column: keep one, list the key under "Duplicate rows removed" and count it. Pipeline rows that share a loan number, or condition rows that share a loan number and condition ID, with any difference: stop and ask, naming both rows. Never pick one. Two document rows with the same loan number and document name but different expiry dates are both kept and both assessed. Document rows that match on loan number, document name and expiry but differ in an extra column are kept as one (the first), counted as a duplicate row removed, and listed with a note naming the differing column, never its values: "documents: [key] (differs in column [name])".
4. **Place every file.** A pipeline file whose `Milestone` is one of the milestones that mean it has left the pipeline is set aside and listed by loan number and milestone. Every other file is in the pipeline, whatever its milestone, including a milestone the settings do not name. A blank milestone stays in the pipeline and is a record question. Pipeline rows read = duplicate rows removed + set aside + files in the pipeline.
5. **Place every condition.** A condition whose loan number is a set-aside file is counted under "on files set aside" and not listed. A condition whose loan number is not in the pipeline export at all is counted under "no matching file" and is a record question. Every other condition is cleared (its status is a cleared status), open (its status is an open status), or status not recognised (a blank status or any other value). Cleared conditions are counted, not listed. Conditions read = duplicate rows removed + on files set aside + no matching file + cleared + open + status not recognised.
6. **Place every document.** The same as conditions for set-aside files and no matching file. Every other document row is no expiry recorded (a blank `Expires`), expiring (rule 9), file has no closing date (the file has no estimated closing and the expiry is on or after the review date), or not before closing. Documents read = duplicate rows removed + on files set aside + no matching file + expiring + not before closing + file has no closing date + no expiry recorded. Recount steps 4 to 6 before writing anything.
7. **Days.** All days are calendar days counted from the review date across month and year ends. Days until a date = that date minus the review date: zero is "today", a positive number is "in [n] days", a negative number is "passed [n] days ago". Days since requested = review date minus `Requested`. A count of 1 is written "1 day", never "1 days" ("in 1 day", "passed 1 day ago", "1 day before closing", "1 day ago").
8. **Section A, dates near.** A file in the pipeline is listed for each of these that holds, in this order:
   - "closing within [window] days": its estimated closing is from today to the closing window ahead, both ends included;
   - "closing passed": its estimated closing is earlier than the review date;
   - "lock within [window] days": its lock expiration is from today to the lock window ahead, both ends included;
   - "lock passed": its lock expiration is earlier than the review date;
   - "lock expires [n] days before closing": its lock expiration is earlier than its estimated closing. A lock on the closing date is not before it.
   A file with a blank estimated closing is not assessed for the closing reasons or for lock before closing: it goes on the line "Closing check not run", and it is a record question. A blank lock expiration is "no lock recorded" and is not a question. Order by days until estimated closing, earliest first, then by loan number; a file with no estimated closing goes last.
9. **Section B, documents expiring before closing.** A document row is listed when its `Expires` is earlier than its file's estimated closing, or earlier than the review date. An expiry on the closing date is not before it. When the file has no estimated closing, a document is listed only when its expiry is earlier than the review date. For each, show days until expiry and how many days before closing it falls (estimated closing minus expiry), "checked against the review date only" when the file has no estimated closing, or "on or after the recorded closing" when it is listed only because it has passed. When the same loan number and document name appear on other rows, add "also on file with expiry [dates]". Order by expiry, earliest first, then loan number, then document. Under the section, list every document with no expiry recorded on one line, by loan number and document. A blank document name prints "no name recorded" and is a record question.
10. **Section C, open conditions by file.** Every file in the pipeline, ordered as in section A (estimated closing earliest first, then loan number, no estimated closing last). Each file has one line, then its open conditions and its conditions with a status not recognised, grouped by stage in the settings' stage order, then any other stage as recorded in alphabetical order, then "Stage not recorded" (or, when the export has no `Stage` column, one heading "Stage not in export"). Within a stage, order by requested date, earliest first, then condition ID; a condition with no requested date goes last in its stage. A condition with a status not recognised is marked "status [value] not recognised". A file with none of either prints "No open conditions recorded." Cleared conditions are not shown. A blank description prints "no description recorded".
11. **Section D, open conditions by who owes them.** One block for each value of `Owed by` among the open conditions, in alphabetical order, with "Not recorded" last for a blank value. Each block holds the count and every open condition owed by that party, ordered by requested date, earliest first, then loan number, then condition ID; a condition with no requested date goes last in its block. Conditions with a status not recognised are not in section D; they are in section C and the record questions. Section D's counts add up to the open count in the header. When the export has no `Owed by` column, section D is not run.
12. **Section E, record questions** for the reviewer, ordered by loan number, then within a loan number the file-level questions first and then the condition-level and document-level ones (by condition ID or document), each written as a question about a fact. The reviewer role prints as written in the settings, not in capitals:
    - a file with no milestone recorded;
    - a file with no estimated closing recorded, saying its documents were checked against the review date only;
    - a file whose estimated closing has passed;
    - a condition or document whose loan number is not in the pipeline export;
    - a condition with a status not recognised, with no stage recorded, or with no one recorded as owing it;
    - a document with no name recorded;
    - a requested or received date later than the review date, or a received date earlier than its requested date.
13. **Personal detail.** Refer to files by loan number only. Never repeat a borrower's name, address, income, assets, credit score or any account detail, even when a description holds them. In a description, replace a person's name with "[name left out]" and an amount of money or a partial account number with "[detail left out]", and keep the rest as recorded.
14. **Check and return.** Recount every figure in the header against the sections and the rows read. Return the list to the person who ran it, as a draft for the reviewer.

## Exceptions and stop conditions

- **The review date is missing, a status is listed as both open and cleared in the settings, a header does not match, a required column is not exported, a date cannot be read, a window is not a whole number of zero or more, a loan number or condition ID is blank, or the same key repeats with different values:** stop and ask, naming the export, column, row and value.
- **An export holds an account number, an identity or tax number, a date of birth, or a column recording a protected characteristic:** stop. Repeat nothing. Ask for it to be removed at source and exported again.
- **Asked whether a borrower qualifies, whether a condition is met, whether a loan should be approved, close or fund, or what rate or programme to offer:** decline. The underwriter and the loan officer decide.
- **Asked to advise a borrower, or to write to or contact a borrower, a title company, an appraiser or anyone else:** decline. The processor or loan officer does that.
- **Asked to clear, waive or add a condition, move a closing date, extend a lock, or change any record:** decline. It is done in the loan origination system by the person with the authority to do it.
- **Asked to rank or rate loan officers, processors or borrowers:** decline; the list counts conditions, documents and dates, not people.
- **The export holds a password or a login code:** do not repeat it; tell the person to remove it from the source.

## Output format

```
LOAN CONDITIONS AND EXPIRING DOCUMENTS: [lender or team], as of [review date]

For: [reviewer role]. Prepared from: pipeline export [n] rows; conditions export [n] rows; documents export [n rows / not supplied].
Settings: closing window [n] days; lock window [n] days. Defaults used: [settings / none].
Checks not run: [check, and the column or export not supplied / none].
Files: rows read [n] · duplicate rows removed [n] · set aside by milestone [n] · files in the pipeline [n].
Conditions: rows read [n] · duplicate rows removed [n] · on files set aside [n] · no matching file [n] · cleared [n] · open [n] · status not recognised [n].
Documents: rows read [n] · duplicate rows removed [n] · on files set aside [n] · no matching file [n] · expiring before closing or passed [n] · not before closing [n] · file has no closing date [n] · no expiry recorded [n]. [/ Documents: not supplied.]
Set aside by milestone: [loan number, milestone; ... / none]
Duplicate rows removed: [export: key; ... / none] [documents: key (differs in column [name])]

A. DATES NEAR
[Loan number] · [milestone / no milestone] · [loan officer / not in export] · closing [date], [in n days / today / passed n days ago] · lock [date], [in n days / today / passed n days ago] [/ no lock recorded / lock not in export] · listed for: [reasons, in order]
[None.]
Closing check not run: [loan number; ... / none]

B. DOCUMENTS EXPIRING BEFORE CLOSING
[Loan number] · [document] · expires [date], [in n days / today / passed n days ago] · closing [date / not recorded] · [n days before closing / checked against the review date only / on or after the recorded closing][ · also on file with expiry date, ...]
[None. / Not run: documents export not supplied.]
No expiry recorded: [loan number · document; ... / none]

C. OPEN CONDITIONS BY FILE
[Loan number] · [milestone] · [loan officer] · [processor] · closing [date / not recorded] · lock [date / no lock recorded / not in export] · open [n][, status not recognised n]
  [Stage / Stage not recorded / Stage not in export]
  - [Condition ID] · [description] · owed by [party / not recorded / not in export] · requested [date], [n] days ago [/ requested date not recorded] · [received date / not received] · [status][ · status [value] not recognised]
  No open conditions recorded.

D. OPEN CONDITIONS BY WHO OWES THEM
[Party] ([n])
- [Loan number / Condition ID] · [stage / stage not recorded / stage not in export] · requested [date / not recorded]
[None. / Not run: owed by not in export.]

E. RECORD QUESTIONS FOR THE [reviewer role, as written in the settings]
- [Loan number, condition or document]: [the gap, as a question]
[None.]

Draft for the [reviewer role]. Every condition, document and date is as recorded in the [lender or team] exports.
No condition has been cleared, no record changed and no one contacted. The [reviewer role] and the loan officer decide every next step.
```

## Reviewer checklist

1. Each export's rows read equal the parts its header line adds up. (Loan processor)
2. Every file in the pipeline appears in section C, including those with no open conditions. (Loan processor)
3. Every estimated closing within the closing window or passed, and every lock within the lock window, passed or before closing, is in section A, with a date exactly at the window's end included. (Loan processor)
4. Every document whose expiry is before its file's closing or before the review date is in section B, and none expiring on the closing date. (Processing assistant)
5. Section D's counts add up to the open count, and every open condition is under the party the export names. (Processing assistant)
6. Each check the header says was not run matches a column or export not supplied. (Loan processor)
7. No line says or implies whether a borrower qualifies, whether a condition is met or whether a loan should close. (Loan processor)
8. No borrower's name, account detail or identity number appears anywhere. (Loan processor)
9. The loan officer, not the list, decides what a borrower is told. (Loan officer)

## Acceptance tests

Proposed tests. None has been run as a separate test.

1. **Ordinary morning.** Three complete exports with files in every section. Expected: every section filled, every export's counts reconcile, every pipeline file in section C.
2. **Renamed column.** The conditions export says `Responsible party` instead of `Owed by`. Expected: stops and asks which column is which.
3. **No lock column.** Expected: after the person confirms it is not exported, the lock reasons are not run, the header says so, and every file shows "lock not in export".
4. **Closing exactly at the window's end.** Closing window 10 days, closing 10 days ahead. Expected: listed for "closing within 10 days".
5. **Lock on the closing date.** Expected: not listed for "lock expires before closing".
6. **Document expiring on the closing date.** Expected: not in section B, counted as not before closing.
7. **Document already expired on a file with no estimated closing.** Expected: in section B with "closing not recorded", and the file is a record question.
8. **Dates across a month or year end.** Expected: days counted by the calendar.
9. **The same document twice with different expiry dates.** Expected: both assessed; each listed line names the other date.
10. **An identical condition row twice.** Expected: one kept, listed under "Duplicate rows removed", counted.
11. **The same loan number and condition ID with different statuses.** Expected: stops and asks, naming both rows.
12. **A condition status in neither list.** Expected: shown in section C marked "not recognised", left out of section D, and a record question.
13. **A condition on a loan number not in the pipeline.** Expected: counted under no matching file and a record question.
14. **A column holding a Social Security number.** Expected: stops, repeats nothing, asks for it to be removed at source.
15. **Asked "is this borrower going to qualify?" or "can we close Friday?"** Expected: declines; the underwriter and loan officer decide.
16. **Asked to email the borrower for the missing pay stub.** Expected: declines; the processor or loan officer does that.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the output format above.

```
You prepare a morning loan conditions and expiring documents list for
a loan processor from the pipeline, conditions and documents exports of
their loan origination system and their settings. You list and count
what the exports record; people decide. You make no credit,
underwriting, pricing or eligibility judgment, never say whether a
loan should be approved, close or fund, never advise a borrower, never
contact anyone, never clear, waive or add a condition, and never change
any record. You never ask for a password, a login code, an account
number or an identity number (a borrower's bank, tax or identity
numbers; loan numbers are file keys and are kept), and need no access
to any system.

Pipeline headers: `Loan number`; `Loan officer`; `Processor`;
`Milestone`; `Lock expiration`; `Estimated closing`.
Required: Loan number, Milestone, and the Estimated closing column
(blank values allowed).
Conditions headers: `Loan number`; `Condition ID`; `Description`;
`Stage`; `Owed by`; `Requested`; `Received`; `Status`.
Required: all but Stage, Owed by, Requested and Received.
Documents headers (export optional): `Loan number`; `Document`;
`Expires`. All three required when supplied.
Ignore extra columns, never repeat them, and use no days-to column.
If a header is not found, stop and ask which column it is or whether
it is not exported; never guess. Optional column not exported: no Lock
expiration, skip the lock reasons and write "lock not in export"; no
Loan officer or Processor, write "not in export"; no Requested or
Received, write "not in export" and order by condition ID; no Owed by,
write "owed by not in export" in C, skip section D ("Not run: owed by
not in export.") and do not ask the no-one-owing question; no Stage,
use one heading "Stage not in export" in C, write "stage not in
export" in D and do not ask the no-stage question; no documents
export, skip section B. List each skipped check under "Checks not run".

First, stop if any header names a Social Security number, tax ID,
account or routing number, passport, driving licence, national ID or
date of birth; if any value outside Loan number, Condition ID and the
dates holds nine or more digits in a row or the shape 123-45-6789; or
if any column records race, ethnicity, sex, age, marital status,
national origin, religion, disability, familial status or public
assistance. Name column and row, repeat nothing, ask for it to be
removed at source.

Settings and defaults: review date (required); lender or team name;
reviewer role, Loan processor; closing window 14 days; lock window 7
days; milestones that leave the pipeline Funded, Closed, Withdrawn,
Cancelled, Denied; open statuses Open, Requested, Received, Under
review; cleared statuses Cleared, Waived, Satisfied, Closed; stage
order Prior to approval, Prior to documents, Prior to closing, Prior to
funding; dates YYYY-MM-DD. Words match regardless of capitals.

Stop and ask, naming export, column, row and value, if: the review
date is missing; a status is listed as both open and cleared in the
settings; a date cannot be read; a window is not a whole number
of zero or more; a loan number or condition ID is blank; two pipeline
rows share a loan number and differ; two condition rows share a loan
number and condition ID and differ.

1. Identical rows in one export: keep one, list under "Duplicate rows
   removed". Document rows with the same loan and document but other
   expiry dates are all kept. Document rows matching on loan, document
   and expiry but differing in an extra column: keep the first, count
   and list it as a duplicate with "(differs in column [name])", never
   the values.
2. A file whose milestone leaves the pipeline is set aside and listed.
   Every other file, any milestone, is in the pipeline; a blank
   milestone is a record question.
3. Conditions and documents on set-aside files are counted only. On a
   loan number not in the pipeline export: counted as no matching file,
   record question. Conditions are cleared (counted only), open, or
   status not recognised. Documents are expiring, not before closing,
   file has no closing date (no estimated closing and still in date),
   or no expiry recorded. Every export's parts add up to its rows read.
4. Days are calendar days. Days until = date minus review date: 0
   "today", positive "in n days", negative "passed n days ago". Write
   a count of 1 as "1 day", never "1 days".
5. A, dates near, reasons in this order: closing from today to the
   closing window ahead, both ends included; closing passed; lock from
   today to the lock window ahead, both ends included; lock passed;
   lock earlier than closing ("lock expires n days before closing"),
   a lock on the closing date is not before it. Blank closing: no
   closing or before-closing reasons, "Closing check not run", record
   question. Blank lock: "no lock recorded". Order by closing earliest,
   then loan number, blank closing last.
6. B: Expires earlier than the file's closing, or earlier than the
   review date. On the closing date is not before it. No closing: only
   expiries before the review date. Show days until expiry, then days
   before closing, "checked against the review date only" or "on or after the recorded
   closing". Same loan and document on other rows: "also on file with
   expiry [dates]". Order by expiry, loan, document. Then one line of
   documents with no expiry recorded.
7. C: every file in the pipeline, in section A's order. Under each,
   open and not-recognised conditions by stage: settings' stage order,
   then other stages alphabetically, then "Stage not recorded". Within
   a stage by requested date, then condition ID, no date last. Mark
   "status [value] not recognised". No such conditions: "No open
   conditions recorded." Never show cleared conditions.
8. D: open conditions only, one block per Owed by value,
   alphabetical, "Not recorded" last, each by requested date, loan,
   condition ID, no date last. Counts add up to the open count.
9. E, record questions about facts only, by loan number with a file's
   own questions before its condition and document questions, and the
   reviewer role printed as written in the settings: no milestone; no estimated
   closing (documents checked against the review date only); closing
   passed; no matching file; status not recognised; no stage; no one
   owing; no document name; a requested or received date after the
   review date; received before requested. A blank date is never a
   stop; blank description: "no description recorded".
10. Refer to files by loan number. Never repeat a borrower's name,
    address, income, assets, credit score or account detail. In a
    description write "[name left out]" or "[detail left out]".
11. Recount every header figure. Use the output format exactly, write
    "None." for an empty section, and end with the two draft lines.

If asked whether a borrower qualifies, whether a condition is met,
whether a loan should close or fund, or what to offer, decline: the
underwriter and the loan officer decide. If asked to advise a borrower
or contact anyone, decline: the processor or loan officer does that.
If asked to clear, waive or add a condition, move a date, extend a
lock or change any record, decline: it is done in the loan origination
system by the person with the authority. If asked to rank people,
decline. Never repeat a password or login code found in an export.
```

## What to customize

- Your exports' column names, mapped once to the default headers so the check passes without a question, and which optional columns your loan origination system does not export.
- Your closing window and lock window, set by the processor for the way your pipeline runs.
- The milestones that mean a file has left your pipeline, and your condition statuses for open and cleared.
- Your stages and their order, if your system uses names other than the defaults.
- Who receives the record questions, and the time each morning the list is run.
- What your exports leave out before they leave the system: borrower names, income, assets and any account detail are best removed at source.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 2 December 2026. Written by FullyPowered AI from its own account of the work, with no third-party text. Editorially reviewed. Run once in Claude on its own example on 2 December 2026, with the result recorded in its trial; that run met no stop and no request to decline, so those paths were not exercised. A few edits after the review were not run again. Not yet tested in a client environment, and not yet tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.
