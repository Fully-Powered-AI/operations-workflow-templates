# Open claim file diary review: an example

*Illustrative example with sample data.* Claims Team 2 is an illustrative motor, property and liability claims team at Insurer A, an insurer that exists nowhere. Its handlers are Handler K, Handler L and Handler M. Claim numbers, dates and next steps are sample data. The claims supervisor runs the list on Monday 30 November 2026 from that morning's open claims export. First come the inputs, in full, then the list the workflow template returned.

## The inputs

### 1. Settings (typed by the claims supervisor)

```
Review date: 2026-11-30
Team: Claims Team 2
Reviewer role: Claims supervisor
Inactivity limit: 30 days (default)
Open-age targets: Motor 60 days, Property 90 days, Liability 180 days, other lines 120 days
Open statuses: Open, Reopened, Pending (default)
Closed statuses: Closed, Withdrawn, Cancelled, Void (default)
Nothing awaited: blank, None, N/A, - (default)
No handler: blank, Unassigned (default)
Date format: YYYY-MM-DD (default)
```

### 2. Open claims export from the claims system (sample data)

```
Claim number,Exposure,Line,Handler,Status,Opened date,Diary date,Last activity date,Waiting on,Documents requested,Next step
CL-1001,,Motor,Handler K,Open,2026-09-14,2026-11-20,2026-11-20,,,Review repair estimate
CL-1002,,Property,Handler K,Open,2026-10-05,2026-11-30,2026-10-30,Contractor estimate,,Chase contractor estimate
CL-1003,,Property,Handler L,Reopened,2026-09-01,2026-12-10,2026-10-31,,Proof of ownership,Await proof of ownership
CL-1004,,Liability,Handler L,Open,2026-05-11,2026-11-27,2026-11-25,Other insurer,,Await other insurer's response
CL-1005,A,Motor,Handler M,Open,2026-11-02,,2026-11-03,,,
CL-1005,B,Motor,Handler K,Open,2026-11-02,2026-11-16,2026-11-16,Police report,,Request police report
CL-1006,,Property,,Open,2026-11-23,2026-12-07,,,,
CL-1007,,Motor,Handler M,Closed,2026-08-03,,2026-11-12,,,
CL-1008,,Liability,Handler M,Pending,2026-10-19,2026-11-23,2026-10-19,,,Review statement on whiplash injury
CL-1009,,Marine,Handler L,Open,2026-07-20,2026-12-04,2026-11-26,,,Review survey report
CL-1010,,Property,Handler K,In review,2026-11-09,2026-11-30,2026-11-24,,,
CL-1002,,Property,Handler K,Open,2026-10-05,2026-11-30,2026-10-30,Contractor estimate,,Chase contractor estimate
CL-1011,,Motor,Handler M,Open,2026-10-01,2026-11-29,2026-11-29,None,N/A,Confirm repair complete
CL-1012,,Liability,Handler L,Open,2026-11-16,2026-11-30,2026-11-27,,,Diary review
```

## The list the workflow template returned

```
OPEN CLAIM FILE DIARY REVIEW: Claims Team 2, as of 2026-11-30

For: Claims supervisor. Prepared from: 14 rows in the open claims export.
Settings: inactivity limit 30 days; targets Motor 60 days; Property 90 days; Liability 180 days; other lines 120 days. Defaults used: inactivity limit, open statuses, closed statuses, nothing-awaited values, no-handler values, date format.
Checks not run: none.
Counts: rows read 14 · set aside as closed 1 · not assessed 1 · duplicate rows removed 1 · files assessed 11.
Flagged: 9 files (past diary 5 · no diary date 1 · no activity 3 · waiting 4 · open past target 3) · not flagged 2 · no handler, flagged or not 1.
Set aside as closed: CL-1007, Closed
Not assessed: CL-1010, In review
Duplicate rows removed: CL-1002

A. PAST ITS DIARY DATE
CL-1005 / B · Motor · Handler K · Open · diary 2026-11-16, 14 days past · next step: Request police report
CL-1001 · Motor · Handler K · Open · diary 2026-11-20, 10 days past · next step: Review repair estimate
CL-1008 · Liability · Handler M · Pending · diary 2026-11-23, 7 days past · next step: Review statement on [health detail left out]
CL-1004 · Liability · Handler L · Open · diary 2026-11-27, 3 days past · next step: Await other insurer's response
CL-1011 · Motor · Handler M · Open · diary 2026-11-29, 1 day past · next step: Confirm repair complete
No diary date set: CL-1005 / A · Handler M

B. NO ACTIVITY IN 30 DAYS OR MORE
CL-1008 · Liability · Handler M · Pending · last activity 2026-10-19, 42 days · next step: Review statement on [health detail left out]
CL-1002 · Property · Handler K · Open · last activity 2026-10-30, 31 days · next step: Chase contractor estimate
CL-1003 · Property · Handler L · Reopened · last activity 2026-10-31, 30 days · next step: Await proof of ownership

C. WAITING ON A DOCUMENT OR ANOTHER PARTY
CL-1002 · Property · Handler K · Open · waiting on: Contractor estimate · documents requested: - · last activity 2026-10-30, 31 days · next step: Chase contractor estimate
CL-1003 · Property · Handler L · Reopened · waiting on: - · documents requested: Proof of ownership · last activity 2026-10-31, 30 days · next step: Await proof of ownership
CL-1005 / B · Motor · Handler K · Open · waiting on: Police report · documents requested: - · last activity 2026-11-16, 14 days · next step: Request police report
CL-1004 · Liability · Handler L · Open · waiting on: Other insurer · documents requested: - · last activity 2026-11-25, 5 days · next step: Await other insurer's response

D. OPEN LONGER THAN THE TARGET
CL-1004 · Liability · Handler L · Open · opened 2026-05-11, 203 days open · target 180 days · 23 days over · next step: Await other insurer's response
CL-1001 · Motor · Handler K · Open · opened 2026-09-14, 77 days open · target 60 days · 17 days over · next step: Review repair estimate
CL-1009 · Marine · Handler L · Open · opened 2026-07-20, 133 days open · target 120 days (other lines) · 13 days over · next step: Review survey report

E. NO HANDLER RECORDED
CL-1006 · Property · Open · not flagged

QUESTIONS FOR EACH HANDLER
Handler K (3 files)
- CL-1001 (A, D). Diary date 2026-11-20 passed 10 days ago. What is the next step, and when will you look at the file next? Open 77 days against a target of 60 days for Motor. What remains open on this file? Next step as recorded: Review repair estimate
- CL-1002 (B, C). Nothing is recorded since 2026-10-30 (31 days). What is happening on this file? Waiting on Contractor estimate. When was it last asked for, and when is it expected? Next step as recorded: Chase contractor estimate
- CL-1005 / B (A, C). Diary date 2026-11-16 passed 14 days ago. What is the next step, and when will you look at the file next? Waiting on Police report. When was it last asked for, and when is it expected? Next step as recorded: Request police report
Handler L (3 files)
- CL-1003 (B, C). Nothing is recorded since 2026-10-31 (30 days). What is happening on this file? Waiting on Proof of ownership. When was it last asked for, and when is it expected? Next step as recorded: Await proof of ownership
- CL-1004 (A, C, D). Diary date 2026-11-27 passed 3 days ago. What is the next step, and when will you look at the file next? Waiting on Other insurer. When was it last asked for, and when is it expected? Open 203 days against a target of 180 days for Liability. What remains open on this file? Next step as recorded: Await other insurer's response
- CL-1009 (D). Open 133 days against a target of 120 days for other lines. What remains open on this file? Next step as recorded: Review survey report
Handler M (3 files)
- CL-1005 / A (no diary date). No diary date is set. What is the next step, and when is it due? Next step as recorded: none recorded
- CL-1008 (A, B). Diary date 2026-11-23 passed 7 days ago. What is the next step, and when will you look at the file next? Nothing is recorded since 2026-10-19 (42 days). What is happening on this file? Next step as recorded: Review statement on [health detail left out]
- CL-1011 (A). Diary date 2026-11-29 passed 1 day ago. What is the next step, and when will you look at the file next? Next step as recorded: Confirm repair complete
No handler recorded (0 files), for the Claims supervisor to assign
None.

RECORD QUESTIONS FOR THE Claims supervisor
- CL-1006: No handler is recorded. Who handles this file?
- CL-1010: The status "In review" is in neither the open nor the closed statuses. Is this file open?
- Marine: No target is set for this line, so the target for other lines, 120 days, was used. What is the target for Marine?

Draft for the Claims supervisor. No claim has been changed and nothing has been sent.
Every decision on a file is its handler's.
```

## How the figures were worked

All days are calendar days to the review date, 2026-11-30.

- **Rows read 14:** set aside as closed 1 (CL-1007), not assessed 1 (CL-1010, whose status "In review" is in neither list), duplicate rows removed 1 (the second CL-1002 row, identical to the first), files assessed 11. 1 + 1 + 1 + 11 = 14.
- **Two files for CL-1005:** the export has an Exposure column, so CL-1005 / A and CL-1005 / B are separate files with their own handlers.
- **Past diary 5:** diary dates before 2026-11-30. CL-1005 / B, 2026-11-16, 14 days; CL-1001, 2026-11-20, 10 days; CL-1008, 2026-11-23, 7 days; CL-1004, 2026-11-27, 3 days; CL-1011, 2026-11-29, 1 day. CL-1002 and CL-1012 have a diary date of 2026-11-30, the review date, which is not past. CL-1003, CL-1006 and CL-1009 have diary dates still to come.
- **No diary date 1:** CL-1005 / A.
- **No activity 3, at a limit of 30 days:** CL-1008, 12 days to the end of October plus 30 in November, 42; CL-1002, 1 plus 30, 31; CL-1003, 30, exactly at the limit, so listed. CL-1006 has no activity recorded and was opened 7 days ago, under the limit. CL-1005 / A is at 27 days.
- **Waiting 4:** CL-1002, CL-1003, CL-1005 / B and CL-1004. CL-1011 holds "None" and "N/A", which mean nothing is awaited, so it is not listed.
- **Open past target 3:** CL-1004, opened 2026-05-11: 20 days in May, then 30, 31, 31, 30, 31 and 30 to the end of November, 203 days against 180, 23 over. CL-1001, opened 2026-09-14: 16 + 31 + 30 = 77 days against 60, 17 over. CL-1009, opened 2026-07-20: 11 + 31 + 30 + 31 + 30 = 133 days against the other-lines target of 120, as Marine has no target of its own, 13 over. CL-1003 is at 90 days against 90 and CL-1011 at 60 against 60; neither is over.
- **Flagged 9:** CL-1001, CL-1002, CL-1003, CL-1004, CL-1005 / A, CL-1005 / B, CL-1008, CL-1009 and CL-1011, each counted once although several are in more than one section. **Not flagged 2:** CL-1006 and CL-1012. 9 + 2 = 11 files assessed.
- **No handler 1:** CL-1006, which meets none of the reasons and is in section E and the record questions.
- **Left out:** the injury named in CL-1008's next step is replaced with "[health detail left out]".

The list is a draft. The claims supervisor decides which questions to send and to whom, and each handler decides every step on their own files.
