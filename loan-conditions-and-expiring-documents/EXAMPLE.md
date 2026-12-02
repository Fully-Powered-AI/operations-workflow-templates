# Loan conditions and expiring documents list: an example

*Illustrative example with sample data.* Lender A is an illustrative mortgage lender that exists nowhere. Its loan officers are Officer R and Officer S, and its loan processor is Processor P. Loan numbers, condition IDs, dates and descriptions are sample data, and the exports carry no borrower names. The loan processor runs the list on Wednesday 2 December 2026 from that morning's exports. First come the inputs, in full, then the list the workflow template returned.

## The inputs

### 1. Settings (typed by the loan processor)

```
Review date: 2026-12-02
Lender or team: Lender A mortgage team
Reviewer role: Loan processor (default)
Closing window: 10 days
Lock window: 7 days (default)
Milestones that leave the pipeline: Funded, Closed, Withdrawn, Cancelled, Denied (default)
Open condition statuses: Open, Requested, Received, Under review (default)
Cleared condition statuses: Cleared, Waived, Satisfied, Closed (default)
Stage order: Prior to approval, Prior to documents, Prior to closing, Prior to funding (default)
Date format: YYYY-MM-DD (default)
```

### 2. Pipeline export from the loan origination system (sample data)

```
Loan number,Loan officer,Processor,Milestone,Lock expiration,Estimated closing
LN-2041,Officer R,Processor P,Clear to close,2026-12-08,2026-12-04
LN-2042,Officer R,Processor P,Conditional approval,2026-12-10,2026-12-15
LN-2043,Officer S,Processor P,Submitted to underwriting,,2026-12-30
LN-2044,Officer S,Processor P,Processing,2026-12-20,2026-12-12
LN-2045,Officer R,Processor P,Funded,2026-11-20,2026-11-25
LN-2046,Officer S,Processor P,Conditional approval,2026-11-30,2026-11-30
LN-2047,Officer R,Processor P,Processing,,
LN-2042,Officer R,Processor P,Conditional approval,2026-12-10,2026-12-15
LN-2048,Officer S,Processor P,Application,2027-01-29,2027-01-22
```

### 3. Conditions export from the loan origination system (sample data)

```
Loan number,Condition ID,Description,Stage,Owed by,Requested,Received,Status
LN-2041,C-101,Final verbal verification of employment,Prior to funding,Processor,2026-12-01,,Open
LN-2041,C-102,Homeowners insurance declarations page,Prior to documents,Borrower,2026-11-20,2026-11-30,Received
LN-2041,C-103,Appraisal,Prior to approval,Appraiser,2026-11-05,2026-11-18,Cleared
LN-2042,C-201,Letter explaining large deposit,Prior to approval,Borrower,2026-11-24,,Open
LN-2042,C-202,Updated title commitment,Prior to documents,Title,2026-11-24,,Requested
LN-2042,C-203,Two most recent pay stubs,Prior to approval,Borrower,2026-11-24,2026-11-27,Received
LN-2043,C-301,Gift letter,Prior to approval,,2026-11-30,,Open
LN-2044,C-401,Signed purchase contract addendum,prior to approval,Loan officer,2026-11-26,,Open
LN-2044,C-402,Condominium questionnaire,Prior to closing,Third party,2026-11-23,,Pending
LN-2045,C-501,Final closing disclosure,Prior to funding,Processor,2026-11-18,2026-11-20,Cleared
LN-2046,C-601,Updated payoff statement,Prior to documents,Title,2026-11-28,,Open
LN-2049,C-901,Flood certificate,Prior to approval,Third party,2026-11-25,,Open
LN-2042,C-201,Letter explaining large deposit,Prior to approval,Borrower,2026-11-24,,Open
LN-2046,C-602,Hazard insurance invoice,,Borrower,2026-11-25,,Open
LN-2048,C-801,Second appraisal,Prior to approval,Appraiser,2026-11-20,,Waived
```

### 4. Documents export from the loan origination system (sample data)

```
Loan number,Document,Expires
LN-2041,Credit report,2027-01-15
LN-2041,Pay stub,2026-12-03
LN-2042,Credit report,2026-12-15
LN-2042,Bank statement,2026-12-10
LN-2043,Pay stub,2026-11-28
LN-2043,Pay stub,2026-12-26
LN-2044,Appraisal,2027-03-01
LN-2044,Purchase contract,
LN-2046,Credit report,2026-12-01
LN-2047,Bank statement,2026-11-29
LN-2045,Credit report,2026-12-10
LN-2050,Credit report,2027-02-01
```

## The list the workflow template returned

```
LOAN CONDITIONS AND EXPIRING DOCUMENTS: Lender A mortgage team, as of 2026-12-02

For: Loan processor. Prepared from: pipeline export 9 rows; conditions export 15 rows; documents export 12 rows.
Settings: closing window 10 days; lock window 7 days. Defaults used: reviewer role, lock window, milestones that leave the pipeline, open statuses, cleared statuses, stage order, date format.
Checks not run: none.
Files: rows read 9 · duplicate rows removed 1 · set aside by milestone 1 · files in the pipeline 7.
Conditions: rows read 15 · duplicate rows removed 1 · on files set aside 1 · no matching file 1 · cleared 2 · open 9 · status not recognised 1.
Documents: rows read 12 · duplicate rows removed 0 · on files set aside 1 · no matching file 1 · expiring before closing or passed 6 · not before closing 3 · file has no closing date 0 · no expiry recorded 1.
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

## How the figures were worked

All days are calendar days from the review date, 2026-12-02.

- **Files, rows read 9:** duplicate rows removed 1 (the second LN-2042 row, identical to the first), set aside by milestone 1 (LN-2045, Funded), files in the pipeline 7 (LN-2041, LN-2042, LN-2043, LN-2044, LN-2046, LN-2047 and LN-2048). 1 + 1 + 7 = 9.
- **Conditions, rows read 15:** duplicate rows removed 1 (the second LN-2042 / C-201 row), on files set aside 1 (C-501 on LN-2045), no matching file 1 (C-901 on LN-2049), cleared 2 (C-103 Cleared, C-801 Waived), status not recognised 1 (C-402, Pending), open 9 (C-101, C-102, C-201, C-202, C-203, C-301, C-401, C-601 and C-602). 1 + 1 + 1 + 2 + 1 + 9 = 15. C-401's stage, "prior to approval", matches Prior to approval regardless of capitals.
- **Documents, rows read 12:** no duplicates; on files set aside 1 (LN-2045's credit report); no matching file 1 (LN-2050's credit report); no expiry recorded 1 (LN-2044's purchase contract); expiring before closing or passed 6, as listed in section B; not before closing 3: LN-2041's credit report (2027-01-15, after its closing), LN-2042's credit report (2026-12-15, on its closing date, so not before it) and LN-2044's appraisal (2027-03-01). 0 + 1 + 1 + 1 + 6 + 3 = 12.
- **Section A, at a closing window of 10 days and a lock window of 7:** LN-2046's closing and lock are both 2026-11-30, 2 days before the review date, so both have passed; the lock is on the closing date, so it does not expire before it. LN-2041: closing in 2 days and lock in 6 days, inside both windows. LN-2044: closing in 10 days, exactly at the window's end, so listed; its lock is 18 days out. LN-2042: closing in 13 days and lock in 8, outside both windows, but the lock, 2026-12-10, is 5 days before the closing, 2026-12-15. LN-2043 closes in 28 days with no lock recorded, and LN-2048 closes in 51 days (29 to the end of December, then 22) with its lock 58 days out, after its closing; neither is listed. LN-2047 has no estimated closing.
- **Section B:** LN-2043's first pay stub, 2026-11-28, is 4 days past and 32 days before its closing (2 to the end of November, then 30). LN-2047's bank statement passed 3 days ago and the file has no estimated closing, so it is listed only because it has passed. LN-2046's credit report passed 1 day ago and falls after its recorded closing of 2026-11-30. LN-2041's pay stub, 2026-12-03, is 1 day before its closing on 2026-12-04. LN-2042's bank statement, 2026-12-10, is 5 days before 2026-12-15. LN-2043's second pay stub, 2026-12-26, is 4 days before 2026-12-30. Both LN-2043 pay stubs are kept and each line names the other's date.
- **Section C:** every one of the 7 files in the pipeline is shown, in order of estimated closing with LN-2047, which has none, last. Open conditions 2 + 2 + 1 + 3 + 1 + 0 + 0 = 9, plus C-402 shown as not recognised. C-201 and C-203 were both requested on 2026-11-24, so they follow condition ID.
- **Section D:** Borrower 4, Loan officer 1, Processor 1, Title 2 and Not recorded 1: 4 + 1 + 1 + 2 + 1 = 9, the open count. C-402 is not in section D because its status is not recognised.

The list is a draft. The loan processor and the loan officer decide what to chase and with whom, the underwriter decides every condition, and nothing in the list says whether any loan should close.
