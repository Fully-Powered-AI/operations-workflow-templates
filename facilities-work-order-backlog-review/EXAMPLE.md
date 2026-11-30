# Facilities work order backlog review: an example

*Illustrative example with sample data.* Campus A is an illustrative two-building college campus with a car park and a generator pad. Its buildings are Hall A and Hall B, its technicians are Tech R and Tech S, and its outside contractors are Contractor A, Contractor B and Contractor C. None of them exists. The facilities manager prepares the page on Monday 30 November 2026, ahead of a budget conversation with the director of campus operations. First come the inputs, in full, then the page the workflow template returned.

## The inputs

### 1. Settings (typed by the facilities manager)

```
Site: Campus A
Today: 2026-11-30
Facilities manager role: Facilities manager
Reports to: Director of campus operations
Priorities: P1 Emergency, P2 Urgent, P3 Routine, P4 Planned (default)
Open statuses: Open, Assigned, In progress, On hold, Waiting parts (default)
No one assigned: blank, Unassigned (default)
Preventive categories: Preventive (default)
Life-safety categories: Fire alarm, Sprinkler, Emergency lighting, Fire door, Elevator, Generator, Medical gas (default)
Repeat rule: 3 or more orders on one asset opened in the last 90 days (default)
Decision cap: 5 (default)
```

### 2. Open work-order export (sample data)

```
Work order,Opened,Location,Asset,Category,Priority,Status,Assigned to,Due
WO-2093,2026-11-02,Hall B / Lab 2,FH-B2,Preventive,P3,Assigned,Tech R,2026-11-09
WO-2099,2026-11-04,Hall B / Room 201,FCU-B201,HVAC,P3,Completed,Tech S,2026-11-11
WO-2101,2026-11-03,Hall A / Room 104,AHU-A2,HVAC,P2,Assigned,Tech R,2026-11-10
WO-2107,2026-11-12,Hall A / Room 104,AHU-A2,HVAC,P2,Open,,2026-11-19
WO-2112,2026-11-20,Hall B / Lab 2,FH-B2,Lab exhaust,P1,In progress,Contractor A,2026-11-21
WO-2115,2026-11-21,Hall A / Stair 1,EL-A1,Emergency lighting,P2,Open,Unassigned,2026-11-28
WO-2118,2026-11-23,Hall B / Room 210,DR-B210,Doors and locks,P3,Waiting parts,Tech S,2026-11-27
WO-2120,2026-11-24,Hall A / Room 104,AHU-A2,HVAC,P3,Open,,2026-12-08
WO-2122,2026-11-25,Hall B / Restroom 1,PL-B1,Plumbing,P3,Assigned,Tech S,2026-12-02
WO-2124,2026-11-26,Hall A / Lobby,EV-A1,Elevator,P2,Assigned,Contractor B,2026-11-27
WO-2126,2026-11-27,Grounds / Lot C,LT-C4,Exterior lighting,P4,Open,,2026-12-18
WO-2128,2026-10-15,Hall B / Room 205,WIN-B205,Windows,P4,On hold,Tech R,2026-11-14
WO-2130,2026-11-28,Hall A / Room 110,,Furniture,P3,Open,,
```

### 3. Preventive maintenance schedule export (sample data)

```
PM task,Asset,Location,Category,Frequency,Last done,Next due,Window days,Assigned to
PM-01,AHU-A2,Hall A / Room 104,HVAC,Quarterly,2026-08-04,2026-11-04,14,Tech R
PM-02,FH-B2,Hall B / Lab 2,Lab exhaust,Monthly,2026-09-28,2026-10-28,7,Tech R
PM-03,EL-A1,Hall A / Stair 1,Emergency lighting,Monthly,2026-11-02,2026-12-02,7,Tech S
PM-04,FA-PANEL,Hall A / Electrical room,Fire alarm,Annual,2025-11-10,2026-11-10,14,Contractor C
PM-05,BLR-1,Hall B / Plant room,Heating,Annual,2025-10-20,2026-10-20,30,Contractor A
PM-06,RF-B,Hall B / Roof,Roofing,Semiannual,,2026-11-15,14,Tech S
PM-07,GEN-1,Grounds / Generator pad,Generator,Monthly,2026-11-12,2026-12-12,7,Contractor B
```

### 4. Service commitments list (sample data)

```
Location,Commitment,Needed by
Hall A / Room 104,Classroom in use for the spring term,2027-01-11
Hall B / Lab 2,Teaching lab with a working fume hood for the spring term,2027-01-11
Hall A / Lobby,Step-free access to the upper floors,
```

### 5. Closed work orders, last 90 days (sample data)

```
Work order,Opened,Location,Asset,Category,Priority,Status,Assigned to,Due,Closed
WO-1950,2026-08-18,Hall B / Lab 2,FH-B2,Lab exhaust,P2,Closed,Contractor A,2026-08-25,2026-08-24
WO-1988,2026-09-08,Hall A / Room 104,AHU-A2,HVAC,P2,Closed,Tech R,2026-09-15,2026-09-12
WO-2034,2026-10-06,Hall A / Room 104,AHU-A2,HVAC,P3,Closed,Tech R,2026-10-20,2026-10-14
WO-2041,2026-10-09,Hall B / Lab 2,FH-B2,Lab exhaust,P2,Closed,Contractor A,2026-10-16,2026-10-15
WO-2066,2026-10-21,Hall B / Restroom 1,PL-B1,Plumbing,P3,Closed,Tech S,2026-10-28,2026-10-23
```

## The page the workflow template returned

```
FACILITIES WORK ORDER BACKLOG REVIEW: Campus A, as of 2026-11-30

For: Facilities manager. Prepared from: 13 open work-order rows, 7 preventive schedule lines, 3 service commitments, 5 closed work orders for 90 days. Defaults used: priorities, open statuses, no-one values, preventive and life-safety categories, repeat rule, decision cap.
Counts: open 12 · overdue 7, preventive orders not counted (plus 1 with no due date) · preventive slipped 5 of 7 · repeat assets 1 · unassigned 5 · life-safety flags 3 · decisions 4.
Rows set aside: WO-2099, Completed.

LIFE-SAFETY FLAGS, for the Facilities manager to pass to the responsible person
WO-2124 · Elevator · Hall A / Lobby · 3 days overdue · assigned to Contractor B · commitment: Hall A / Lobby, standing
WO-2115 · Emergency lighting · Hall A / Stair 1 · 2 days overdue · assigned to no one
PM-04 · Fire alarm · Hall A / Electrical room · 6 days past window · assigned to Contractor C

A. OVERDUE BY PRIORITY
P1 Emergency: 1
WO-2112 · Hall B / Lab 2 · FH-B2 · Lab exhaust · due 2026-11-21, 9 days overdue · In progress · Contractor A · commitment: Hall B / Lab 2, needed by 2027-01-11
P2 Urgent: 4
WO-2101 · Hall A / Room 104 · AHU-A2 · HVAC · due 2026-11-10, 20 days overdue · Assigned · Tech R · commitment: Hall A / Room 104, needed by 2027-01-11
WO-2107 · Hall A / Room 104 · AHU-A2 · HVAC · due 2026-11-19, 11 days overdue · Open · no one · commitment: Hall A / Room 104, needed by 2027-01-11
WO-2124 · Hall A / Lobby · EV-A1 · Elevator · due 2026-11-27, 3 days overdue · Assigned · Contractor B · LIFE SAFETY · commitment: Hall A / Lobby, standing
WO-2115 · Hall A / Stair 1 · EL-A1 · Emergency lighting · due 2026-11-28, 2 days overdue · Open · no one · LIFE SAFETY
P3 Routine: 1
WO-2118 · Hall B / Room 210 · DR-B210 · Doors and locks · due 2026-11-27, 3 days overdue · Waiting parts · Tech S
P4 Planned: 1
WO-2128 · Hall B / Room 205 · WIN-B205 · Windows · due 2026-11-14, 16 days overdue · On hold · Tech R
No due date: WO-2130 · Hall A / Room 110 · Open · no one

B. PREVENTIVE WORK PAST ITS WINDOW
PM-02 · FH-B2 · Hall B / Lab 2 · Lab exhaust · Monthly · next due 2026-10-28, window ended 2026-11-04, 26 days past · last done 2026-09-28 · Tech R · open preventive order: WO-2093 · commitment: Hall B / Lab 2, needed by 2027-01-11
PM-01 · AHU-A2 · Hall A / Room 104 · HVAC · Quarterly · next due 2026-11-04, window ended 2026-11-18, 12 days past · last done 2026-08-04 · Tech R · commitment: Hall A / Room 104, needed by 2027-01-11
PM-05 · BLR-1 · Hall B / Plant room · Heating · Annual · next due 2026-10-20, window ended 2026-11-19, 11 days past · last done 2025-10-20 · Contractor A
PM-04 · FA-PANEL · Hall A / Electrical room · Fire alarm · Annual · next due 2026-11-10, window ended 2026-11-24, 6 days past · last done 2025-11-10 · Contractor C · LIFE SAFETY
PM-06 · RF-B · Hall B / Roof · Roofing · Semiannual · next due 2026-11-15, window ended 2026-11-29, 1 day past · last done no record · Tech S
Schedule lines to check: none
Preventive orders with no schedule line: none

C. REPEAT ORDERS ON THE SAME ASSET (3 or more opened since 2026-09-01)
AHU-A2 · Hall A / Room 104 · 5 orders: WO-1988 opened 2026-09-08, closed 2026-09-12; WO-2034 opened 2026-10-06, closed 2026-10-14; WO-2101 opened 2026-11-03, Assigned; WO-2107 opened 2026-11-12, Open; WO-2120 opened 2026-11-24, Open · commitment: Hall A / Room 104, needed by 2027-01-11
A count of orders is not a cause.

D. NO ONE ASSIGNED
WO-2107 · P2 · Hall A / Room 104 · HVAC · opened 2026-11-12, 18 days open · due 2026-11-19 · overdue · commitment: Hall A / Room 104, needed by 2027-01-11
WO-2115 · P2 · Hall A / Stair 1 · Emergency lighting · opened 2026-11-21, 9 days open · due 2026-11-28 · overdue · LIFE SAFETY
WO-2120 · P3 · Hall A / Room 104 · HVAC · opened 2026-11-24, 6 days open · due 2026-12-08 · commitment: Hall A / Room 104, needed by 2027-01-11
WO-2130 · P3 · Hall A / Room 110 · Furniture · opened 2026-11-28, 2 days open · due none
WO-2126 · P4 · Grounds / Lot C · Exterior lighting · opened 2026-11-27, 3 days open · due 2026-12-18

DECISIONS FOR THIS WEEK (4 of at most 5)
1. Hall A / Room 104, needed by 2027-01-11. Facts: AHU-A2 has 5 orders opened since 2026-09-01; WO-2101 is 20 days overdue with Tech R; WO-2107 is 11 days overdue with no one assigned; WO-2120 has no one assigned and is due 2026-12-08; PM-01 is 12 days past its window. To decide: who takes WO-2107 and WO-2120, a new date for PM-01, and what, if anything, is done about the five orders on AHU-A2 opened since 2026-09-01 before 2027-01-11. Decides: Facilities manager.
2. Hall B / Lab 2, needed by 2027-01-11. Facts: WO-2112 (P1, lab exhaust on FH-B2) is 9 days overdue and in progress with Contractor A; PM-02 on FH-B2 is 26 days past its window, with WO-2093 open with Tech R. To decide: the date by which WO-2112 must be finished, and when PM-02 is done. Decides: Facilities manager.
3. PM-05, BLR-1, Hall B / Plant room. Facts: Annual Heating task, 11 days past its window, with Contractor A. To decide: a new date for PM-05. Decides: Facilities manager.
4. PM-06, RF-B, Hall B / Roof. Facts: Semiannual Roofing task, 1 day past its window, no record of when it was last done, with Tech S. To decide: a date for PM-06, and whether when it was last done can be traced. Decides: Facilities manager.
Not on this list: the life-safety flags above, and everything else in A to D.

SUMMARY FOR THE Director of campus operations
As of 30 November 2026, Campus A has 12 open work orders. Seven orders, not counting preventive work, are past their due date (1 emergency, 4 urgent, 1 routine and 1 planned), and one more has no due date. Five of the 7 scheduled preventive tasks have slipped past their window, the longest by 26 days. Five orders have no one assigned. Asset AHU-A2 in Hall A / Room 104 has had 5 orders opened since 1 September 2026. Hall A / Room 104 and Hall B / Lab 2 are needed by 11 January 2027 for the spring term, and both have decisions listed for this week. Three life-safety items are flagged for the facilities manager to pass to the people responsible: an Elevator order and an Emergency lighting order past their due dates, and a Fire alarm preventive task past its window.

Draft for the Facilities manager. Nothing has been closed, reassigned, approved or sent.
```

## How the figures were worked

- **Open 12:** 13 rows read, less WO-2099, whose status, Completed, is not an open status.
- **Overdue 7:** every open order other than the preventive WO-2093 whose due date is before 2026-11-30: WO-2112, WO-2101, WO-2107, WO-2124, WO-2115, WO-2118 and WO-2128. WO-2120, WO-2122 and WO-2126 are due later; WO-2130 has no due date.
- **Days overdue:** today minus the due date, for example 2026-11-30 minus 2026-11-10 is 20 days for WO-2101.
- **Preventive slipped 5 of 7:** the window ends on next due plus window days. PM-02: 2026-10-28 plus 7 is 2026-11-04, so 26 days past. PM-01: 2026-11-04 plus 14 is 2026-11-18, 12 days. PM-05: 2026-10-20 plus 30 is 2026-11-19, 11 days. PM-04: 2026-11-10 plus 14 is 2026-11-24, 6 days. PM-06: 2026-11-15 plus 14 is 2026-11-29, 1 day. PM-03 and PM-07 are not yet due.
- **Repeat window:** 90 days before 2026-11-30 is 2026-09-01. AHU-A2 has five orders opened on or after that date. FH-B2 has two that count: WO-1950 was opened before the window, and WO-2093 is a preventive order, so neither is counted. PL-B1 has two.
- **Unassigned 5:** WO-2107, WO-2120, WO-2126 and WO-2130 are blank; WO-2115 says Unassigned.
- **Life-safety flags 3:** the overdue Elevator and Emergency lighting orders and the slipped Fire alarm task. The emergency-lighting and generator tasks, PM-03 and PM-07, are not yet due, so they are not flagged.
- **Decisions 4:** the two commitment locations with items that are not life-safety come first. The Lobby's only item is the elevator order, which is a life-safety flag, so it gets no decision. Every overdue urgent or emergency order and the repeat asset are already covered or flagged. The two slipped preventive tasks not yet covered, PM-05 and PM-06, fill the list, which stays under the cap of 5.

The page is a draft. The facilities manager decides each item, makes any change in the maintenance system, and edits and sends the summary.
