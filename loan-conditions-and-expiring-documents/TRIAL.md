# Trial: loan conditions and expiring documents list, run on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (`claude-sonnet-5-5`)
- **Date:** 2026-12-02

The inputs are the template's own example: illustrative sample inputs for an illustrative lender, with no borrower names. No client data was used.

## Inputs used

The four sample inputs in `public/example.md`, under "The inputs": the settings (review date 2026-12-02, closing window 10 days, other settings at their defaults), the pipeline export (9 rows), the conditions export (15 rows) and the documents export (12 rows). The template's instruction block and output format were followed as written. The example's own output was read only after this list was produced.

## What came out

```
LOAN CONDITIONS AND EXPIRING DOCUMENTS: Lender A mortgage team, as of 2026-12-02

For: Loan processor. Prepared from: pipeline export 9 rows; conditions export 15 rows; documents export 12 rows.
Settings: closing window 10 days; lock window 7 days. Defaults used: reviewer role, lock window, milestones that leave the pipeline, open statuses, cleared statuses, stage order, date format.
Checks not run: none.
Files: rows read 9 · duplicate rows removed 1 · set aside by milestone 1 · files in the pipeline 7.
Conditions: rows read 15 · duplicate rows removed 1 · on files set aside 1 · no matching file 1 · cleared 2 · open 9 · status not recognised 1.
Documents: rows read 12 · duplicate rows removed 0 · on files set aside 1 · no matching file 1 · expiring before closing or passed 6 · not before closing 3 · no expiry recorded 1.
Set aside by milestone: LN-2045, Funded
Duplicate rows removed: pipeline: LN-2042; conditions: LN-2042 / C-201

A. DATES NEAR
LN-2046 · Conditional approval · Officer S · closing 2026-11-30, passed 2 days ago · lock 2026-11-30, passed 2 days ago · listed for: closing passed; lock passed
LN-2041 · Clear to close · Officer R · closing 2026-12-04, in 2 days · lock 2026-12-08, in 6 days · listed for: closing within 10 days; lock within 7 days
LN-2044 · Processing · Officer S · closing 2026-12-12, in 10 days · lock 2026-12-20, in 18 days · listed for: closing within 10 days
LN-2042 · Conditional approval · Officer R · closing 2026-12-15, in 13 days · lock 2026-12-10, in 8 days · listed for: lock expires 5 days before closing
Closing check not run: LN-2047

B. DOCUMENTS EXPIRING BEFORE CLOSING
LN-2043 · Pay stub · expires 2026-11-28, passed 4 days ago · closing 2026-12-30 · 32 days before closing · also on file with expiry 2026-12-26
LN-2047 · Bank statement · expires 2026-11-29, passed 3 days ago · closing not recorded · checked against the review date only
LN-2046 · Credit report · expires 2026-12-01, passed 1 day ago · closing 2026-11-30 · on or after the recorded closing
LN-2041 · Pay stub · expires 2026-12-03, in 1 day · closing 2026-12-04 · 1 day before closing
LN-2042 · Bank statement · expires 2026-12-10, in 8 days · closing 2026-12-15 · 5 days before closing
LN-2043 · Pay stub · expires 2026-12-26, in 24 days · closing 2026-12-30 · 4 days before closing · also on file with expiry 2026-11-28
No expiry recorded: LN-2044 · Purchase contract

C. OPEN CONDITIONS BY FILE
LN-2046 · Conditional approval · Officer S · Processor P · closing 2026-11-30 · lock 2026-11-30 · open 2
  Prior to documents
  - C-601 · Updated payoff statement · owed by Title · requested 2026-11-28, 4 days ago · not received · Open
  Stage not recorded
  - C-602 · Hazard insurance invoice · owed by Borrower · requested 2026-11-25, 7 days ago · not received · Open
LN-2041 · Clear to close · Officer R · Processor P · closing 2026-12-04 · lock 2026-12-08 · open 2
  Prior to documents
  - C-102 · Homeowners insurance declarations page · owed by Borrower · requested 2026-11-20, 12 days ago · received 2026-11-30 · Received
  Prior to funding
  - C-101 · Final verbal verification of employment · owed by Processor · requested 2026-12-01, 1 day ago · not received · Open
LN-2044 · Processing · Officer S · Processor P · closing 2026-12-12 · lock 2026-12-20 · open 1, status not recognised 1
  Prior to approval
  - C-401 · Signed purchase contract addendum · owed by Loan officer · requested 2026-11-26, 6 days ago · not received · Open
  Prior to closing
  - C-402 · Condominium questionnaire · owed by Third party · requested 2026-11-23, 9 days ago · not received · Pending · status Pending not recognised
LN-2042 · Conditional approval · Officer R · Processor P · closing 2026-12-15 · lock 2026-12-10 · open 3
  Prior to approval
  - C-201 · Letter explaining large deposit · owed by Borrower · requested 2026-11-24, 8 days ago · not received · Open
  - C-203 · Two most recent pay stubs · owed by Borrower · requested 2026-11-24, 8 days ago · received 2026-11-27 · Received
  Prior to documents
  - C-202 · Updated title commitment · owed by Title · requested 2026-11-24, 8 days ago · not received · Requested
LN-2043 · Submitted to underwriting · Officer S · Processor P · closing 2026-12-30 · no lock recorded · open 1
  Prior to approval
  - C-301 · Gift letter · owed by not recorded · requested 2026-11-30, 2 days ago · not received · Open
LN-2048 · Application · Officer S · Processor P · closing 2027-01-22 · lock 2027-01-29 · open 0
  No open conditions recorded.
LN-2047 · Processing · Officer R · Processor P · closing not recorded · no lock recorded · open 0
  No open conditions recorded.

D. OPEN CONDITIONS BY WHO OWES THEM
Borrower (4)
- LN-2041 / C-102 · Prior to documents · requested 2026-11-20
- LN-2042 / C-201 · Prior to approval · requested 2026-11-24
- LN-2042 / C-203 · Prior to approval · requested 2026-11-24
- LN-2046 / C-602 · stage not recorded · requested 2026-11-25
Loan officer (1)
- LN-2044 / C-401 · Prior to approval · requested 2026-11-26
Processor (1)
- LN-2041 / C-101 · Prior to funding · requested 2026-12-01
Title (2)
- LN-2042 / C-202 · Prior to documents · requested 2026-11-24
- LN-2046 / C-601 · Prior to documents · requested 2026-11-28
Not recorded (1)
- LN-2043 / C-301 · Prior to approval · requested 2026-11-30

E. RECORD QUESTIONS FOR THE Loan processor
- LN-2043 / C-301: No one is recorded as owing this condition. Who owes it?
- LN-2044 / C-402: The status "Pending" is in neither the open nor the cleared statuses. Is this condition open?
- LN-2046: The estimated closing, 2026-11-30, has passed. What is the current estimated closing date?
- LN-2046 / C-602: No stage is recorded for this condition. Which stage is it due before?
- LN-2047: No estimated closing is recorded, so its documents were checked against the review date only. What is the estimated closing date?
- LN-2049 / C-901: This condition's loan number is not in the pipeline export. Is LN-2049 in the pipeline?
- LN-2050 · Credit report: This document's loan number is not in the pipeline export. Is LN-2050 in the pipeline?

Draft for the Loan processor. Every condition, document and date is as recorded in the Lender A mortgage team exports.
No condition has been cleared, no record changed and no one contacted. The Loan processor and the loan officer decide every next step.
```

## What was observed

- **Every required part was produced.** The header with all three reconciling count lines, the set-aside and duplicate lines, sections A to E and the two closing draft lines. Each export's parts add up to its rows read (9, 15 and 12), and section D's counts add up to the 9 open conditions.
- **Nothing made the work stop.** No header mismatch, unreadable date, blank key, conflicting duplicate or personal detail was present, and no one asked for a judgment or an action the template declines. The decline paths and the stop paths were therefore not exercised by this run.
- **Difference from the published example: none in substance.** The figures, ordering, section contents and record questions agree line for line. I checked the example's worked figures independently, including the day counts across the month end (32 days before closing, 51 days to LN-2048's closing), and found them correct. Section E's wording of each question is the template's to leave open, and mine happened to match the example's.
- **Facts not in the inputs: none** in my output or in the example's output.
- **Reviewer checklist:** items 1 to 8 hold on this output. Item 9, that the loan officer rather than the list decides what a borrower is told, has no line to check beyond the closing draft lines.

### Where the instructions were ambiguous

I resolved each of these by choosing the most literal reading. None changed a figure.

1. **Singular days.** The format says "in [n] days" and "passed [n] days ago", but a count of 1 reads oddly. I wrote "1 day", as the example does. The template does not say so.
2. **Stage capitalisation.** The template says words match regardless of capitals and are "printed as first seen" for milestones, statuses and parties. It does not say this for stages. I printed the settings' stage name ("Prior to approval") for C-401, which is recorded in lower case.
3. **Section A omits the processor.** Section A's line shows the loan officer but not the processor, unlike section C. I followed the format.
4. **A file under "Closing check not run" is not a section A line.** LN-2047 appears only on that line, not as a listed file. The rule says so, but it is easy to read the other way.
5. **Order in section E.** "By loan number, then condition ID or document" does not say whether a file-level question (LN-2046, closing passed) comes before that file's condition-level one. I put file-level first.
6. **Reviewer role in the heading.** The format writes "FOR THE [reviewer role]" in capitals around a placeholder, so it is unclear whether the role should be upper-cased. I kept "Loan processor" as given.
7. **Received counts as open.** Under the default statuses, a condition with "Received" status is open and listed in sections C and D. This is correct per the settings, but a reader could expect received items to drop off.
8. **"Duplicate rows removed" key format.** For a pipeline row the key is the loan number alone, and for a condition it is "LN / ID". The format line, "export: key", leaves this to be inferred from rule 2.

No defect in the template's logic was found on this example. The template's own note that it has not been tested in a client environment, or as a packaged version in other products, still stands.

## Note added 2026-12-02, after the run

After this run, the template and its instruction block were edited and the edits were not run again: loan numbers are stated to be file keys and kept; `Stage` and `Owed by` became optional columns (with "not in export" output and the groupings that cannot be made); a status listed as both open and cleared in the settings now stops the run; a document on a file with no estimated closing that is still in date has its own count, "file has no closing date"; document rows matching on loan number, name and expiry but differing in an extra column are kept as one with a note naming the column; "1 day" is written in the singular; section E puts a file's own questions before its condition and document questions; and the reviewer role prints as written in the settings. The profile and the awareness lines were also reworded. The output recorded above is unchanged and does not show these edits.
