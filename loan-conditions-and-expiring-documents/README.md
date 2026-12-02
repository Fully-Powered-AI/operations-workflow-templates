# Loan conditions and expiring documents list

Every loan file with open conditions by stage, who owes each, documents expiring before closing and near rate locks. The processor decides every step.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Loan conditions and expiring documents list on our website](https://fullypowered.ai/workflows/loan-conditions-and-expiring-documents/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Operations and process improvement · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/loan-conditions-and-expiring-documents/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document)*

## The outcome

The processor starts the day knowing where every loan file stands. Each file in the pipeline appears with its open conditions grouped by stage, prior to approval, prior to documents, prior to closing and prior to funding, exactly as the loan origination system records them, with who owes each one and how long ago it was requested. The same open conditions are gathered again by who owes them, so the borrower's list, the title company's list and the loan officer's list are each in one place.

Above that, the dates come first. Files whose estimated closing or rate lock falls inside the processor's own windows, or has passed, are listed at the top, along with any file whose lock expires before its estimated closing. Every document whose recorded expiry date falls before the file's closing date, or has already passed, is listed with how many days it falls short.

Counts at the top add up to every row in each export. Funded and withdrawn files, duplicates, statuses the settings do not cover, and conditions or documents on a loan number missing from the pipeline are listed or counted by name, never quietly dropped. The gaps in the records come last, as plain questions.

The list makes no credit, underwriting, pricing or eligibility decision and says nothing about whether a loan should close. It gives no advice to a borrower, contacts no one, clears or waives no condition and changes no record. The loan processor and the loan officer decide every next step, and the underwriter decides every condition.

## Who starts the work, and when

The loan processor runs it every working morning, from that morning's exports, before chasing conditions. A processing assistant can prepare the list. It also earns a run before a pipeline meeting with loan officers, when a processor takes over another processor's files, and when several closings are booked for the same week.

The processor reads the list and decides what to chase and with whom. The loan officer decides what a borrower is told. Whoever keeps the loan origination system's records answers the record questions.

## What they supply

- **The pipeline export from your loan origination system:** one row per loan file, with its loan number, loan officer, processor, milestone, rate lock expiration and estimated closing date as recorded.
- **The conditions export from your loan origination system:** one row per condition, with its loan number, condition ID, description, stage, who owes it, the dates requested and received, and its status.
- **The documents export from your loan origination system,** if your system keeps expiry dates: one row per document, with its loan number, its name and its recorded expiry date.
- **The settings:** the review date, the processor's closing window (14 days by default) and lock window (7 days by default), the milestones that mean a file has left the pipeline, and the words your system uses for open and cleared conditions and for its stages.

Each export has set column headings. If one does not match, the work stops and asks which column is which rather than guessing. When an optional column is not exported, such as the lock expiration, the list says which check it could not run, and never shows those files as clear.

The list needs no borrower's personal financial details. It never asks for an account number or an identity number, and it stops if an export holds one, or a column recording a fair lending protected characteristic, and asks for it to be removed at source. Files are named by loan number only, and borrower names, income, assets and credit scores in an export are ignored and never repeated.

It works from the exports a person takes from the system. It needs no connection to your loan origination system and never asks for a password or a login code.

## What comes out

One list in a fixed order:

1. **The header:** the settings used, any check that could not run, and counts that reconcile every row of each export.
2. **Dates near:** files whose estimated closing or lock is inside its window or has passed, or whose lock expires before closing, soonest closing first.
3. **Documents expiring before closing:** each document whose recorded expiry is before the file's closing, or has passed, with the days to expiry and the days short of closing; then the documents with no expiry recorded.
4. **Open conditions by file:** every file in the pipeline, each with its open conditions by stage, who owes each, and when it was requested and received. A file with none says so.
5. **Open conditions by who owes them:** the borrower, the title company, the loan officer and every other party, each with their own list.
6. **Record questions:** a file with no estimated closing, a closing date that has passed, a condition with no one recorded as owing it, a status the settings do not cover.

Every section says "None." when it is empty. The list closes by saying that every condition, document and date is as recorded and that nothing was cleared, changed or sent.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Operations and process improvement](https://fullypowered.ai/functions/operations-and-process-improvement/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), where the morning look at every open file is how a processing team keeps loans moving to closing.
- [Finance and investment](https://fullypowered.ai/industries/finance-and-investment/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), where a mortgage lender's processors each carry a pipeline of loan files, every one with its own conditions, documents and rate lock.
- [Real estate](https://fullypowered.ai/industries/real-estate/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), where a closing date set in the purchase contract depends on the loan's conditions being cleared and its documents still current on the day.
- [Professional services](https://fullypowered.ai/industries/professional-services/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), where a mortgage broker's processor tracks files placed with several lenders, each with its own conditions list.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), where each processor keeps a personal spreadsheet beside the loan origination system and the team has no single morning view.
- [Growth & scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), when the pipeline grows faster than one processor can read file by file.

It is not [Transaction deadline check](https://fullypowered.ai/workflows/transaction-deadline-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), which reads a real estate brokerage's transaction system for contract milestones such as inspection, financing and closing dates on each deal; this one reads a lender's or broker's loan origination system for loan conditions, document expiry and rate locks. It is not [Title commitment open-items list](https://fullypowered.ai/workflows/title-commitment-open-items-list/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), which works through one title commitment's requirements and exceptions for a single closing, where this one covers every loan file in the pipeline. And it is not [Lender draw package index](https://fullypowered.ai/workflows/lender-draw-package-index/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document), where a construction borrower assembles a draw request for its lender from its own accounting records; this one sits on the lender's or broker's side of the loan.

## What has to change for your company

- **Your exports' column names,** mapped once to the set headings, and which optional columns your loan origination system does not export.
- **Your windows:** the closing window and lock window the processor wants, rather than the defaults.
- **Your milestones and statuses:** which milestones mean a file has left the pipeline, and the words your system uses for open and cleared conditions.
- **Your stages,** if your system names them differently or uses more of them.
- **What leaves the system:** borrower names, income, assets and any account detail are best removed from the exports at source.
- **Who answers the record questions,** and the time each morning the list is run.
- **Your AI product.** It runs in ChatGPT, Claude, Copilot or Gemini from the exports you supply.

## What has been checked

FullyPowered AI wrote this workflow template in its own words from its own account of the work. It was editorially reviewed on 2 December 2026. It was tried once in Claude on its own example on 2 December 2026, and the record of that run is in its trial. The run did not exercise the stop paths or the requests the workflow declines, and a few edits made after the editorial review were not run again. It has not been tested in a client environment, or as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on a past morning your processor remembers, with hard cases written in advance: a renamed column, an export with no lock expiration column, a closing exactly at the window's end, a lock on the closing date, a document expiring on the closing date, the same condition on two rows, a status the settings do not cover, an export carrying an account number, and a request to say whether a loan can close on Friday. The processor checks every count and date against the loan origination system before anyone relies on the list. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document) describes the record we keep.

- Written by FullyPowered AI.
- Sources and rights reviewed.
- Editorially reviewed on 2 December 2026.
- Package format checked by script on every release.
- Tried once on its example in Claude on 2 December 2026. The record is in [TRIAL.md](TRIAL.md).
- Not yet tested in a client environment.

## What is in this folder

- [TEMPLATE.md](TEMPLATE.md): the complete workflow template. Roles, inputs, the procedure, exceptions and stop conditions, the output format, a reviewer checklist, acceptance tests, the instructions for an AI assistant and what to customize.
- [EXAMPLE.md](EXAMPLE.md): a worked example.
- [TRIAL.md](TRIAL.md): what came out when the template was tried on its example.
- [SKILL.md](SKILL.md): the technical file, for AI products that load packaged instructions from a folder.
- [SOURCES.md](SOURCES.md): what the workflow template drew on, with licences.
- [LICENSE](LICENSE): MIT. Use it, change it, make it yours.

## Start using it

1. Read [EXAMPLE.md](EXAMPLE.md) to see what a good result looks like.
2. Open [TEMPLATE.md](TEMPLATE.md) and set every item under "What to customize" to your own rules, roles and limits.
3. Give your AI assistant the instruction block and the output format from the template, with your own limits in place of the ones the instructions leave open in square brackets. Paste them in as custom instructions in ChatGPT, Claude, Copilot or Gemini, or copy this whole folder into a product that loads `SKILL.md` packages. This folder stands alone; you do not need the rest of the repository.
4. Run it on past work first, using the reviewer checklist and acceptance tests in the template, before anyone relies on it.

## Related workflow templates

- [Transaction deadline check](https://fullypowered.ai/workflows/transaction-deadline-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document)
- [Title commitment open-items list](https://fullypowered.ai/workflows/title-commitment-open-items-list/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document)
- [Lender draw package index](https://fullypowered.ai/workflows/lender-draw-package-index/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=operations-loan-conditions-and-expiring-documents&from=gh-loan-conditions-and-expiring-document).
