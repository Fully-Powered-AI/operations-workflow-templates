# Trial: Facilities work order backlog review, run once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID claude-sonnet-5-5)
- **Date:** 2026-11-30

The inputs are the template's own example: illustrative sample inputs for Campus A, a two-building college campus that does not exist. No client data was used. The run was a single pass by an assistant that did not write the template.

## Inputs used

The five inputs in `public/example.md`, section "The inputs": the settings (all defaults, today 2026-11-30), the open work-order export (13 rows), the preventive schedule export (7 lines), the service commitments list (3 lines) and the closed work orders for the last 90 days (5 rows). The example's output was not read until after the page below was produced.

## What came out

The assistant followed the fenced instruction block and the output format. No stop condition applied: every header matched, every date read as a date, no number repeated, every priority was in the settings.

```
FACILITIES WORK ORDER BACKLOG REVIEW: Campus A, as of 2026-11-30

For: Facilities manager. Prepared from: 13 open work-order rows, 7 preventive schedule lines, 3 service commitments, 5 closed work orders for 90 days. Defaults used: priorities, open statuses, no-one values, preventive categories, life-safety categories, repeat rule, decision cap.
Counts: open 12 · overdue 7 (plus 1 with no due date) · preventive slipped 5 of 7 · repeat assets 1 · unassigned 5 · life-safety flags 3 · decisions 4.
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
1. Hall A / Room 104, needed by 2027-01-11. Facts: WO-2101 is 20 days overdue with Tech R; WO-2107 is 11 days overdue with no one assigned; WO-2120 has no one assigned and is due 2026-12-08; PM-01 is 12 days past its window; AHU-A2 has 5 orders opened since 2026-09-01. To decide: who takes WO-2107 and WO-2120, the dates for WO-2101 and PM-01, and what is done about the repeat orders on AHU-A2 before 2027-01-11. Decides: Facilities manager.
2. Hall B / Lab 2, needed by 2027-01-11. Facts: WO-2112 (P1, Lab exhaust, FH-B2) is 9 days overdue and In progress with Contractor A; PM-02 on FH-B2 is 26 days past its window; WO-2093, a preventive order on FH-B2, is open with Tech R. To decide: the date for WO-2112, and the date for PM-02 and whether WO-2093 is that work. Decides: Facilities manager.
3. PM-05, BLR-1, Hall B / Plant room. Facts: Annual Heating task, 11 days past its window, with Contractor A. To decide: a new date for PM-05. Decides: Facilities manager.
4. PM-06, RF-B, Hall B / Roof. Facts: Semiannual Roofing task, 1 day past its window, no record of when it was last done, with Tech S. To decide: a date for PM-06. Decides: Facilities manager.
Not on this list: the life-safety flags above, and everything else in A to D.

SUMMARY FOR THE Director of campus operations
As of 30 November 2026, Campus A has 12 open work orders. Seven are overdue: 1 Emergency, 4 Urgent, 1 Routine and 1 Planned, and one more has no due date. Five of the 7 preventive tasks have slipped past their window, the longest by 26 days. Five orders have no one assigned. Asset AHU-A2 has had 5 orders opened since 1 September 2026. Hall A / Room 104 and Hall B / Lab 2 have decisions this week, and both have a commitment needed by 11 January 2027. Three life-safety items are flagged for the facilities manager to pass on: one Elevator, one Emergency lighting and one Fire alarm.

Draft for the Facilities manager. Nothing has been closed, reassigned, approved or sent.
```

## What was observed

**Completeness.** Every part of the output format was produced. The header figures recounted correctly against the sections: 12 open plus 1 set aside makes the 13 rows read. Nothing in the template's stop conditions applied, and nothing in the files needed leaving out.

**Differences from the published example.** The figures, sets of items, orderings, flags and decisions are the same. Differences are in wording only:
- Decision 1: the example's question asks "whether five orders in three months on AHU-A2 call for a different approach"; this run asked "what is done about the repeat orders on AHU-A2". The example leaves out a date for WO-2101, which this run included. Facts were listed in a different order.
- Decision 2: this run added the question whether WO-2093 is the same work as PM-02. The example did not.
- Decisions 3 and 4: the example writes "annual heating service" and "semiannual roofing task" in lower case with "service"; this run kept the export's words. The example also asks "whether the last service can be traced" for PM-06; this run did not.
- Summary: the example calls AHU-A2 "the air handler"; this run wrote "Asset AHU-A2". The example describes the fire alarm item as an "annual service" and all three as "overdue"; this run said "flagged" and gave the categories only. Both summaries are seven sentences or fewer.
- The "Defaults used" line is worded slightly differently.

**Facts not in the inputs.** In the example's output: "air handler" (the inputs say only AHU-A2 and HVAC), "annual service" for the fire alarm panel task, and "heating service" and "roofing task" (these are drawn from Category and Frequency and are fair). Calling PM-04 "overdue" is also loose, because the template defines overdue for orders and "past window" for tasks. In this run's output no fact was added beyond the inputs, though "Facilities manager" and "Director of campus operations" come from the settings.

**Ambiguities where a guess was needed.**
1. Step 10, kind 5 says "slipped preventive tasks, most days past first". It does not say whether each task is its own decision or all are one. This run made one decision per task, as the example did. The choice affects the cap and the "Also qualified" line when many tasks slip.
2. Step 10, kind 1 says a commitment decision covers "every such item at that location". It does not say whether that includes a repeat asset (section C) and an open preventive order such as WO-2093. This run included both.
3. The count "open 12" includes WO-2093, which is open and past its due date but kept out of section A. The overdue figure (7) leaves it out. The template's step 3 explains where it goes but the header does not say overdue excludes preventive orders, so a reader recounting could get 8.
4. The order of orders inside a repeat asset in section C is not stated. This run used opened date, earliest first, as the example did.
5. The format line for "No due date" gives "[work order · location · status · assigned to / no one] / none", which can be read two ways. The example, and this run, print the work order, location, status and "no one" with no category.
6. The format puts the commitment marker at the end of a line but does not say whether a location with only a life-safety item (Hall A / Lobby) still appears on the flag line. This run marked it, as the example did.
7. Section A header says "[n / none]" and the example prints just the number. This run printed the number.
8. The decision question for a repeat asset sits close to the rule "A count of orders is not a cause" and the "never suggest why" rule. Asking what is done about repeat orders is fine, but a wording like the example's "a different approach" edges toward a recommendation. The template does not give an example question.
9. The fenced block leaves out three rules that the procedure and the stop conditions have: what to do if no schedule is supplied, if no commitments list is supplied, and for an order whose status contradicts its assignment. None arose here, but the block alone would not handle them.
10. The summary rule forbids staff names. It does not say whether a contractor name counts. This run left all names out.

**What was not tested.** Only the ordinary-week case ran. None of the template's twelve acceptance tests for refusals (asking to close orders, asking whether a fire alarm is safe) or stop conditions (renamed column, door code) was exercised.

**Note, 30 November 2026, after this run:** the published example and the template were revised following review. The example's summary no longer calls AHU-A2 "the air handler", no longer calls the fire alarm task an "annual service" or "overdue", and now says the overdue count leaves out preventive work. Decision 1 now asks what, if anything, is done about the five orders on AHU-A2, and the decisions keep the export's own task names. The differences listed above describe the example as it stood when this run was made.
