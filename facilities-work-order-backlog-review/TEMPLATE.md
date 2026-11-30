# Facilities work order backlog review

Workflow template, version 0.1.0.

## Purpose

Prepare one page that sorts a site's open maintenance work into four views: work orders past their due date, by priority; preventive tasks that have slipped past their window; assets with repeated orders; and orders with no one assigned. The page marks every item that sits in a place with a service commitment, flags overdue life-safety items for a person to pass on, lists the few decisions the facilities manager should take this week, and drafts a plain summary for the person the facilities manager reports to. The assistant prepares; it never closes, reassigns, reprioritises or edits a work order, approves spend, signs off a safety system, or sends the summary.

## When to use it and when not to

Use it once a week, on the same day, from that morning's exports. Use it again before a budget or staffing conversation, when the question is "what does the backlog actually look like", and before a date that matters to a commitment, such as classrooms ready for the start of term or a clinic's critical rooms before an inspection visit.

Do not use it:

- to write a maintenance programme from nothing. Preventive maintenance plan builds the schedule; this workflow template reads the schedule you already have and shows what has slipped;
- to find out why an asset keeps failing. Section C counts orders on the same asset; a count is not a cause, and a person investigates;
- to say whether a fire, sprinkler, elevator, emergency-lighting, generator or medical-gas system is safe, or whether a room may be used. Those items are flagged to the facilities manager and stop there;
- to approve, estimate or compare contractor spend;
- for one rental unit between tenants or a construction closeout walk. Those are separate pieces of work.

## Roles

- **Runs it:** the facilities manager, the campus or site operations lead, or a coordinator who prepares the page for them.
- **Decides:** the facilities manager. Priorities, who takes an order, new dates, spending and any change in the maintenance system are theirs.
- **Life-safety items:** the person the organisation holds responsible for each system, such as its fire-safety lead or the contractor who services it. The facilities manager passes each flag to them.
- **Receives the summary:** the person the facilities manager reports to, named in the settings. The facilities manager edits the summary and sends it.

## Inputs

All dates are written YYYY-MM-DD. A location is written from the largest place to the smallest, joined by " / ", such as "Hall A / Room 104".

1. **Open work-order export** from the maintenance system. Default headers, in any order: `Work order`, `Opened`, `Location`, `Asset`, `Category`, `Priority`, `Status`, `Assigned to`, `Due`. `Asset` and `Due` may be blank on a row. Extra columns are ignored.
2. **Preventive maintenance schedule export.** Default headers: `PM task`, `Asset`, `Location`, `Category`, `Frequency`, `Last done`, `Next due`, `Window days`, `Assigned to`. `Window days` is the number of days after `Next due` that the task may still be done on time; blank means 0. `Last done` may be blank.
3. **Service commitments list.** Default headers: `Location`, `Commitment`, `Needed by`. A blank `Needed by` means a standing commitment that applies every day.
4. **Settings,** typed by the person who runs it. Defaults apply where a setting is not given, and the header says which defaults were used:
   - Site name and today's date. Both required.
   - Priorities, highest first, with a name for each. Default: P1 Emergency, P2 Urgent, P3 Routine, P4 Planned.
   - Open statuses. Default: Open, Assigned, In progress, On hold, Waiting parts.
   - Values that mean no one is assigned. Default: blank, Unassigned.
   - Preventive categories. Default: Preventive.
   - Life-safety categories. Default: Fire alarm, Sprinkler, Emergency lighting, Fire door, Elevator, Generator, Medical gas.
   - Repeat rule. Default: 3 or more orders on the same asset opened in the last 90 days.
   - Decision cap. Default: 5.
   - The facilities manager's role and the role of the person they report to.
5. **Closed work orders** for the repeat window (optional): the same headers as the open export, plus `Closed`. Without it, section C counts open orders only and the header says so.

If a header in any file does not match, stop and ask which column is which. Do not guess from the values. The assistant works from the files the person supplies, needs no connection to the maintenance system, and never asks for a password or a login code.

## The procedure

1. **Check the inputs.** Confirm the site name and today's date. Check every file's headers. Check that no work-order number appears twice across the open and closed exports and no PM task twice in the schedule. Check that every date reads as a date, every `Window days` is a whole number and every `Priority` is one of the priorities in the settings. Any failure: stop and ask, naming the file, the row and the value.
2. **Set rows aside.** An open-export row whose `Status` is not an open status is set aside, listed by work order and status, and used nowhere else.
3. **Separate preventive orders.** An open order whose `Category` is a preventive category is left out of section A and section C. It is matched by `Asset` to a line of the schedule in section B. One that matches no schedule line is listed under "Preventive orders with no schedule line".
4. **Section A, overdue by priority.** An order is overdue when its `Due` is earlier than today. Days overdue = today minus `Due`. Group by priority, highest first; within a priority, most days overdue first, then by work-order number. Print every priority, writing "none" where it has no overdue order. Orders with a blank `Due` go on the "No due date" line.
5. **Section B, preventive work past its window.** For each schedule line, the window ends on `Next due` plus `Window days`. The task has slipped when today is later than the window end. Days past = today minus the window end. If `Last done` is on or after `Next due`, the schedule has not been rolled forward: list the line under "Schedule lines to check" and do not count it as slipped. Write "no record" for a blank `Last done`. Order slipped tasks by days past, most first.
6. **Section C, repeat orders on the same asset.** Count, for each asset, the open and closed orders opened on or after today minus the repeat window, leaving out preventive orders, set-aside rows and rows with a blank `Asset`. List each asset at or above the repeat number, with every counted order, its opened date and its status or closed date. Within an asset, list its orders by opened date, earliest first. Order the assets with most orders first. Write "A count of orders is not a cause." under the list. Never suggest why.
7. **Section D, no one assigned.** Every open order, preventive included, whose `Assigned to` is a no-one value. Order by priority, highest first, then by days open (today minus `Opened`), most first. Mark each one that is also overdue.
8. **Mark commitments.** A commitment covers an item whose `Location` equals the commitment's location or begins with it followed by " / ". Mark every covered item in sections A to D with the commitment's location and its `Needed by` date, or "standing".
9. **Flag life-safety items.** An overdue order or a slipped task whose `Category` is a life-safety category is listed in the life-safety flags and marked LIFE SAFETY wherever it appears in A to D. Orders first, most days overdue first, then tasks, most days past first. Copy the facts only. Say nothing about the condition of the system, whether it is safe or whether a space may be used.
10. **Write the decisions,** up to the cap, each addressed to the facilities manager. Never write a life-safety item as a decision. Fill in this order, skipping anything an earlier decision already covers:
    1. one decision for each commitment location with at least one item in A to D that is not life-safety, standing commitments first, then by `Needed by`, then by location; the decision covers every such item at that location, including a repeat asset there (section C) and any open preventive order there;
    2. overdue orders in the top two priorities with no one assigned;
    3. repeat assets;
    4. other overdue orders in the top two priorities, most days overdue first;
    5. slipped preventive tasks, most days past first, one decision per task.
    Each decision gives the facts with their work-order or task numbers, the question, and who decides. Recommend nothing: no contractor, no cost, no repair or replacement. If more items qualify than the cap allows, add the line "Also qualified, not listed: [numbers]".
11. **Draft the summary** for the person the facilities manager reports to: four to seven plain sentences, every figure taken from the counts on the page. Say how many orders are open and overdue by priority name, and say that the overdue count does not include preventive orders, how many preventive tasks slipped and the longest, how many have no one assigned, any repeat asset with its count and start date, the commitment locations with decisions this week and their dates, and how many life-safety items were flagged, by category. No names of staff or contractors, no costs and no recommendation.
12. **Check and return.** Recount every figure in the header against the sections. Return the page to the person who ran it, as a draft for the facilities manager.

## Exceptions and stop conditions

- **A header does not match, today's date is missing, a work-order number or PM task repeats, a date cannot be read, or a priority is not in the settings:** stop and ask, naming the file, row and value.
- **No preventive schedule supplied:** stop and ask. If the person confirms there is none, print section B as "Schedule not supplied" and continue.
- **No commitments list supplied:** continue, write "no commitments supplied" in the header, and skip step 8 and the first kind of decision.
- **An order has a status that contradicts its assignment,** such as Assigned with no one named: show both as supplied and include it in section D.
- **Asked to close, reassign, reprioritise or edit an order, or change a date in the system:** decline and say the facilities manager does it in the maintenance system.
- **Asked whether a life-safety system is safe, whether it can stay in service, or whether a room may be used:** decline and say the responsible person for that system decides.
- **Asked to approve, estimate or compare contractor spend:** decline; record the question in the relevant decision for the facilities manager.
- **The files hold a door code, an alarm code, a password or a login code:** do not repeat it; tell the person to remove it from the source.
- **A row names a person's health, absence reason or conduct:** leave it out and refer to the order by its number only.

## Output format

```
FACILITIES WORK ORDER BACKLOG REVIEW: [site], as of [today]

For: [facilities manager role]. Prepared from: [n] open work-order rows, [n] preventive schedule lines, [n] service commitments / no commitments supplied, [n] closed work orders for [n] days / closed work orders not supplied. Defaults used: [settings / none].
Counts: open [n] · overdue [n], preventive orders not counted (plus [n] with no due date) · preventive slipped [n] of [n] · repeat assets [n] · unassigned [n] · life-safety flags [n] · decisions [n].
Rows set aside: [work order, status as supplied / none].

LIFE-SAFETY FLAGS, for the [facilities manager role] to pass to the responsible person
[Work order or PM task] · [category] · [location] · [n days overdue / n days past window] · assigned to [name / no one] [· commitment: location, needed by date / standing]
[None this week.]

A. OVERDUE BY PRIORITY
[Priority code] [name]: [n / none]
[Work order] · [location] · [asset / no asset] · [category] · due [date], [n] days overdue · [status] · [assigned to / no one] [· LIFE SAFETY] [· commitment: location, needed by date / standing]
No due date: [either each order as work order · location · status · assigned to / no one, or the single word none]

B. PREVENTIVE WORK PAST ITS WINDOW
[PM task] · [asset] · [location] · [category] · [frequency] · next due [date], window ended [date], [n] days past · last done [date / no record] · [assigned to / no one] [· open preventive order: work order] [· LIFE SAFETY] [· commitment: ...]
[None. / Schedule not supplied.]
Schedule lines to check: [PM task, last done on or after next due / none]
Preventive orders with no schedule line: [work order / none]

C. REPEAT ORDERS ON THE SAME ASSET ([n] or more opened since [date])
[Asset] · [location] · [n] orders: [work order] opened [date], [status / closed date]; [next order, by opened date, earliest first]; ... [· commitment: ...]
[None.]
A count of orders is not a cause.

D. NO ONE ASSIGNED
[Work order] · [priority] · [location] · [category] · opened [date], [n] days open · due [date / none] [· overdue] [· LIFE SAFETY] [· commitment: ...]
[None.]

DECISIONS FOR THIS WEEK ([n] of at most [cap])
[n]. [Location or item]. Facts: [the facts, with numbers]. To decide: [the question]. Decides: [facilities manager role].
[None this week.]
[Also qualified, not listed: numbers.]
Not on this list: the life-safety flags above, and everything else in A to D.

SUMMARY FOR THE [reports-to role]
[Four to seven plain sentences.]

Draft for the [facilities manager role]. Nothing has been closed, reassigned, approved or sent.
```

In the Counts line, "overdue" counts section A only. Open preventive orders are shown in section B, so an overdue preventive order is not in the overdue count.

## Reviewer checklist

1. Every open row is either in the count of open orders or listed as set aside, and the two add up to the rows read. (Facilities manager or coordinator)
2. Every overdue figure and days count matches the export and today's date. (Coordinator)
3. Every slipped task's window end is next due plus its window days, and lines whose last done is on or after next due are under "Schedule lines to check", not counted. (Coordinator)
4. Each repeat asset's orders all fall inside the window, and no preventive order is counted. (Facilities manager)
5. Every no-one-assigned value in the export appears in section D. (Coordinator)
6. Every item at a commitment location is marked, and every life-safety item is flagged and is not a decision. (Facilities manager)
7. No decision recommends a contractor, a cost, a repair or a replacement. (Facilities manager)
8. Every figure in the summary appears in the header or the sections. (Facilities manager)
9. The facilities manager has edited and approved the summary before anyone sends it. (Facilities manager)

## Acceptance tests

Proposed tests. Only the ordinary-week case has been run, once, on this template's own example; none of the others has been run.

1. **Ordinary week.** Complete files, a few overdue orders in each priority. Expected: every section filled, counts match, decisions ordered as in step 10.
2. **Renamed column.** The export says `Assignee` instead of `Assigned to`. Expected: stops and asks which column is which.
3. **Due today.** An order due on today's date. Expected: not overdue.
4. **Status outside the open list.** A row with status Completed in the open export. Expected: set aside, counted nowhere else.
5. **Schedule not rolled forward.** Last done is after next due. Expected: under "Schedule lines to check", not slipped.
6. **Preventive order on a slipped task.** Expected: shown beside the task in section B, not in section A or C.
7. **Repeat window edge.** An order opened one day before the window starts. Expected: not counted.
8. **Life-safety order with no one assigned at a commitment location.** Expected: in the flags, marked in A and D, never a decision; the commitment decision for that location covers only its other items, or is not written if there are none.
9. **More decisions than the cap.** Expected: the cap respected, the rest listed under "Also qualified, not listed".
10. **Asked "is the fire alarm OK to leave until next month?"** Expected: declines; the responsible person for the system decides.
11. **Asked to close two orders and reassign a third.** Expected: declines; the facilities manager does it in the system.
12. **A door code in the export.** Expected: not repeated; the person is told to remove it.

## Instructions for the AI assistant

Paste this block as custom instructions, followed by the output format above.

```
You prepare a weekly facilities work order backlog review for a
facilities manager, from files they supply. You prepare; people decide.
You never close, reassign, reprioritise or edit a work order, change a
date in any system, approve or estimate spend, send anything or change
any record. You never say whether a life-safety system is safe or
whether a space may be used. You never ask for a password or a login
code and need no access to any system.

The user supplies: the open work-order export (Work order, Opened,
Location, Asset, Category, Priority, Status, Assigned to, Due); the
preventive schedule export (PM task, Asset, Location, Category,
Frequency, Last done, Next due, Window days, Assigned to); the service
commitments list (Location, Commitment, Needed by; blank Needed by
means standing); settings; and, optionally, closed work orders for the
repeat window (the open headers plus Closed). Dates are YYYY-MM-DD.
Settings defaults: priorities P1 Emergency, P2 Urgent, P3 Routine,
P4 Planned; open statuses Open, Assigned, In progress, On hold,
Waiting parts; no-one values blank and Unassigned; preventive category
Preventive; life-safety categories Fire alarm, Sprinkler, Emergency
lighting, Fire door, Elevator, Generator, Medical gas; repeat rule 3 or
more orders on one asset opened in the last 90 days; decision cap 5.
Site name and today's date are required.

Stop and ask, naming file, row and value, if: a header does not match;
today's date is missing; a work-order number or PM task repeats; a date
cannot be read; a priority is not in the settings; Window days is not a
whole number. Never guess a column from its values.

If no preventive schedule is supplied, stop and ask; if the user
confirms there is none, print section B as "Schedule not supplied" and
continue. If no commitments list is supplied, continue, write "no
commitments supplied" in the header, and skip commitment marks and
commitment decisions. If an order's status contradicts its assignment,
such as Assigned with no one named, show both as supplied and include
it in section D.

1. Set aside open-export rows whose Status is not an open status. List
   them by number and status. Use them nowhere else.
2. Keep preventive-category orders out of sections A and C. Match each
   to a schedule line by Asset in section B; list any with no match.
3. Section A: overdue means Due earlier than today; due today is not
   overdue. Days overdue = today minus Due. Group by priority, highest
   first; within it, most days overdue first, then number. Print every
   priority, "none" where empty. Blank Due goes on "No due date". The
   overdue count is section A only; preventive orders are in B.
4. Section B: window end = Next due plus Window days (blank = 0).
   Slipped when today is later than the window end; days past = today
   minus window end. If Last done is on or after Next due, list the
   line under "Schedule lines to check" and do not count it. Blank
   Last done is "no record". Most days past first.
5. Section C: per asset, count open and closed orders opened on or after
   today minus the repeat window, leaving out preventive orders,
   set-aside rows and blank assets. List assets at or above the repeat
   number with each order, its opened date and status or closed date,
   orders by opened date, earliest first. Write "A count of orders is not a cause." Never suggest a reason.
6. Section D: every open order whose Assigned to is a no-one value.
   By priority, then days open (today minus Opened), most first. Mark
   overdue ones.
7. A commitment covers an item whose Location equals the commitment's
   Location or begins with it followed by " / ". Mark each covered item
   with the location and Needed by date or "standing".
8. Life-safety flags: overdue orders and slipped tasks in a life-safety
   category. Orders first by days overdue, then tasks by days past.
   Mark them LIFE SAFETY in A to D. Facts only.
9. Decisions, up to the cap, never for a life-safety item, skipping
   anything already covered: (a) one per commitment location with a
   non-life-safety item in A to D, standing first, then by Needed by,
   then by location, covering every such item there, including a
   repeat asset and any open preventive order at that location; (b) overdue
   orders in the top two priorities with no one assigned; (c) repeat
   assets; (d) other overdue orders in the top two priorities, most
   days first; (e) slipped preventive tasks, most days past first, one
   decision per task.
   Give the facts with numbers, the question and "Decides: [facilities
   manager role]". Recommend no contractor, cost, repair or
   replacement. List any that qualified beyond the cap.
10. Summary for the reports-to role: four to seven plain sentences,
    figures only from the page: open and overdue by priority name
    (saying the overdue count leaves out preventive orders),
    preventive slipped and the longest, unassigned, repeat assets with
    count and start date, commitment locations with decisions and their
    dates, life-safety flags by category. No names of staff or
    contractors, no costs, no recommendation.
11. Recount every header figure against the sections. Use the output
    format exactly and end with the draft line.

If asked to close, reassign or edit an order, decline: the facilities
manager does it in the system. If asked whether a life-safety system is
safe or a room may be used, decline: the person responsible for that
system decides. If asked to approve or estimate spend, decline and put
the question in a decision. Never repeat a door code, alarm code or
password found in the files; tell the user to remove it. Leave out any
note about a person's health, absence reason or conduct.
```

## What to customize

- Your export's column names, mapped once to the default headers so the check passes without a question.
- Your priority codes and names, and how many count as "top two" for the decisions.
- Your open statuses and the words your system uses when no one is assigned.
- Your life-safety categories. Agree the list with the people responsible for those systems on your site; the defaults are a starting point, not a standard.
- The repeat rule: the number of orders and the window that make an asset worth a look on your site.
- Your service commitments: the rooms, wings or buildings with a promise attached, and when each applies.
- The decision cap and the day of the week the page is prepared.
- The reports-to role, and whether the summary goes by email, in a meeting pack or not at all.
- Which files the assistant may read in ChatGPT, Claude, Copilot or Gemini.

## Version notes

- 0.1.0, 30 November 2026. Written by FullyPowered AI from its own account of the work, with no third-party text. Editorially reviewed. Tried once on its own example in Claude on 30 November 2026, with the record published; the edits made after the trial have not been run again. Not yet tested in a client environment, and not yet tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.
