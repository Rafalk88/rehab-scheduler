# Rehab Scheduler – appointment system for outpatient rehabilitation
![Control panel - registration form,slot suggestions and room utilisation](./screenshots/1.9.1/control-panel.png)

> **Status:** active development · current version **1.10.9** · private project · source code and data are not published

A tool for centralised patient registration in an outpatient rehabilitation department.
It replaces separate paper logbooks kept by each treatment room with a single point of registration:
a patient is entered once, and the system assigns them to treatment rooms, enforces capacity limits,
applies National Health Fund (NFZ) billing rules, tracks attendance and prepares documents for printing.

This repository contains a project description only. Source code, data and internal document templates
remain private – the tool processes special-category personal data (GDPR).

---

## Problem

- Each treatment room kept its own logbook, so patients walked from room to room to book their treatments.
- The same patient data was copied by hand many times by different staff members.
- There was no shared view of room utilisation or free slots in upcoming treatment cycles.
- NFZ billing rules were applied manually for every patient.
- Attendance at the start of a cycle and no-shows were not tracked in one place.

## Solution

An Excel workbook with VBA macros, **generated from Python code** (openpyxl) and verified automatically
(headless recalculation in LibreOffice, print previews).

| Area | What it does |
| --- | --- |
| Registration | One form; suggests only time slots that are free for the whole 10-day treatment cycle |
| Finding a date | Finds the 3 nearest treatment cycles with space in every required room, on demand – also when rescheduling |
| Scheduling | Star schema: a fact table of sessions (patient × room × day) plus dimensions (rooms, procedures, cycles, calendar) |
| Business rules | NFZ billing products, procedure pairing, capacity limits, staff shift rotation, therapist working days |
| Consultations | Physiotherapy consultations before treatments are prescribed, with room capacity reserved in advance |
| Attendance | Patient statuses (waiting → awaiting decision → in progress / no-show → completed), cycle-start settlement sheet |
| Changes | Schedule exceptions, cancellations, room blocks (leave, equipment failure) with a call list of affected patients |
| Documents | Automatically filled A5/A4 printouts for patients, staff and referring physicians |
| Archive | Moves settled cycles to an archive with their final status; records older than 12 months go to password-protected yearly files |
| Calendar | Public holidays calculated automatically, clinic days off, room hours per weekday, cycle numbering by year (2027/01) |
| Backups | Automatic copies on open, every 30 minutes when changed and on close, with rotation |
| Guidebook | Built-in user guide: 22 chapters, goal → steps → expected result, clickable contents, printable with version and page numbers |
| Safeguards | Sheet protection, "who and when" audit trail, overlap warnings, workbook/macro version check, synthetic data only outside the production environment |

## Scale (December 2026)

- 24 worksheets, ~510k formulas, ~2,500 lines of VBA, capacity of 1,200 active patient records
- 8 treatment rooms + physiotherapy consultations, a catalogue of 65 ICD-9 procedures mapped to billing products
- ~1,700–1,900 referrals per year (1,881 in 2025)

## How the project is run

- **Backlog in GitHub Issues** – every idea or bug goes into an issue first (labels: `bug`, `enhancement`, `cosmetic`, `documentation`, `later`, `procedure` for work rules without code), grouped into milestones per release; procedures have their own `Work organisation` milestone.
- **Scheduling by value, not by arrival** – ideas come when someone has them; they are planned by value and dependencies, and features that would have to be rebuilt are postponed until the new architecture is in place.
- **Refinement before building** – issues are reviewed, merged or closed before a release is planned; requirements and open questions are written down in the issue.
- **Release rhythm** – bugs are fixed immediately (patch), cosmetic changes are batched, each new feature gets its own minor version. Small fixes found while testing a delivered version get a fourth number (e.g. 1.10.7.1–1.10.7.3) and one changelog entry once the version is accepted.
- **Measure before and after** – performance changes are made only with a baseline from the built-in performance log and a measurement after the change; larger changes are rolled out in steps, each measured separately.
- **Definition of done** – tested in daily work, entry in [CHANGELOG.md](CHANGELOG.md) and the latest release in this README, guidebook updated, version number in the file name, the workbook and the macros.
- **Domain rules with a legal basis** – scheduling rules are checked against the Polish act on publicly funded health care services and NFZ guidance, and kept as written rules approved by the head of department.
- **Methods in practice** – iterative and incremental development (Agile) with a Kanban-style backlog of GitHub issues scheduled by value and dependencies; Lean build–measure–learn with performance baselines before and after each change; user-centred design – rules and edge cases come from daily work at the registration desk and from the staff who will use each view; technical spikes before architectural decisions; semantic versioning, changelog and a definition of done for every release.
- **AI-assisted development** – code, analyses and documentation are built with Claude (Anthropic) via the GitHub integration. Requirements, domain rules, decisions, testing in daily work and acceptance of every release are done by the author; every change to this repository is approved by the author first.

## Tech stack

`Python` · `openpyxl` · `Excel` · `VBA` · `LibreOffice (headless)` · data modelling (star schema)

Next stage: an analytical model in **Power BI / Power Query** on synthetic data
(room utilisation, contract fulfilment, no-show rates, seasonality of registrations).

## Design principles for 2.0

Version 1.x taught one lesson above all: the workload was not caused by any single heavy operation, but by every operation paying for the whole system. Saving one patient marked most of ~512,000 formulas as dirty – the spreadsheet equivalent of keeping all state at the root of a component tree and re-rendering everything on every change. Version 2.0 applies the patterns modern front-end frameworks use to avoid that:

- **Compute only what is needed, only when it is needed.** Saving a patient writes that patient's rows and nothing else; occupancy is computed when the occupancy view is opened.
- **State lives outside the view.** All data is in a shared database file; Excel workbooks are views that hold no patient data.
- **Render on demand.** Only the view on screen is loaded; others cost nothing until opened.
- **Fetch only what is on screen.** Long lists are paginated in the database: the database filters and sorts, and the application receives only the record keys and then the details of the current page. The aim is not speed – at this scale the gain is small – but data minimisation (personal data of patients who are not on screen never leaves the database) and resistance to growth (a page costs the same with 60 records or 60,000). The database engine has no OFFSET clause, so paging uses a sorted key list with the record ID as the last sort key, which keeps the order stable when values tie.
- **Refresh only on change.** Change counters in the database tell an application whether anything changed since it last looked – a cheap check, like HTTP 304, instead of reloading.
- **Batch writes.** Data is written to the sheet in one block, never cell by cell.
- **Correctness before speed, both by design.** Short transactions, check-and-change in one statement, record versions and database-level integrity rules keep several users safe on one data file.
- **Measured, not assumed.** Every operation has a performance budget (#18) and is measured before and after; background tasks are verified in the log.

## Planned releases

Version numbers are preliminary and may shift as priorities change.

### 1.10.10 – Last 1.x release before the rebuild
Small changes that do not affect the measurements; then a week of performance measurements in daily work as the baseline for 2.0.0.
- [ ] Cancel and Edit buttons moved under "Save patient"
- [ ] List of patients for the final physiotherapy visit

### 2.0.0 – New architecture and production release
Rolled out in three measured steps, so the effect of each step is visible in the performance log.
- [ ] Step 1 – data file separated from the registration application; safe writes, data schema version
- [ ] Step 2 – occupancy table updated incrementally instead of the session fact table; slot proposals computed in memory once
- [ ] Step 3 – read-only applications for treatment rooms and the head of department; reprint of the care card
- [ ] Folder structure and release package; one-time migration from the 1.x workbook
- [ ] Written scheduling rules approved by the head of department, legal status verified
- [ ] Clean production version without test data or test patients
- [ ] Final settings: real room limits, staff breaks, procedure catalogue review
- [ ] Authorship and version footer, VBA project protection
- [ ] Approval by IT and the data protection officer before going live with real data

### 2.1.0 – Features on the new architecture
- [ ] Patients under an assigned physiotherapist (outside the schedule), registered in the hospital system on the day
- [ ] Notifications on the control panel (automatic and manual reminders, snooze / done)
- [ ] Cover for an absent therapist – patients split evenly, printout per covering person
- [ ] Attendance table with signature fields on the patient slip

### 2.2.0 – Waiting list and scheduling rules
- [ ] Patient category: entitled to out-of-order care / urgent / stable
- [ ] Entitled patients: earliest cycle where all hard-limit treatments fit; soft-limit rooms may be exceeded
- [ ] Capacity reserved for urgent patients, released gradually before the cycle start
- [ ] Filling freed places: call list of candidates within the legal window (7th–30th day), category order, fit check
- [ ] Indicators: days from registration to start per category, reserve usage, urgent vs. stable first free date
- [ ] Limits per cycle based on staff availability (holiday season)
- [ ] Parameters set from an analysis of 12–24 months of waiting-list and capacity data

### Later
- [ ] Rebuild of the session fact table if further performance gains are needed
- [ ] Separate statistics workbook (Power Query, read-only) – utilisation, no-shows, seasonality
- [ ] Analytical model in Power BI on synthetic data – waiting times by category, capacity vs. staff, reserve simulation;
      deliberately built from several sources (waiting-list export, workbook archive, staff schedule, monthly statistics)

### Done
- [x] 1.0–1.3 – Registration, scheduling, NFZ billing rules, printouts, control panel, search, archive
- [x] 1.4 – Performance optimisation
- [x] 1.5 – Room blocks, cancellation from search
- [x] 1.6 – Physiotherapy consultations, record editing, double-sided printing
- [x] 1.7 – Attendance and cycle settlement
- [x] 1.8 – Finding the nearest free treatment cycle
- [x] 1.9 – Calculation performance
- [x] 1.10 – Multi-year operation
- [x] 1.10.7 – Performance measurements and file diagnostics
- [x] 1.10.8 – Procedure entry by name, patient slip polish
- [x] 1.10.9 – Tax ID on the patient slip, test patients for the development period

## Latest release

### 1.10.10 – 2026-12-30
- **Added:** list of patients for the final physiotherapy visit – patients of a cycle who had a consultation, alphabetical, with a tick column; A4 printout (#27)
- **Changed:** "Cancel / resignation" and "Complete / edit" buttons moved under "Save patient", reachable without scrolling (#35)
- **Changed:** the children's group is decided by registration with one question before the first date search (age limit from the national ID, default 26); the answer is kept until the form is cleared or the ID changes; the group is no longer derived from a procedure code (#42)
- **Changed:** performance log – time spent in dialogs is recorded in a separate "Okienka" column, so "Sekundy" shows processing time only; a log with the old header is set aside once and a new one started; the measurements viewer and guidebook cover the new column (#43)
- **Changed:** the procedure pick list accepts the number from the list or the code; an invalid entry shows a message and asks again
- **Fixed:** the 30-minute backup never ran in the Polish-language Excel – the timer named the workbook module by its English name; it is now addressed by the module's code name, which works in every language version
- **Fixed:** dates stored as numbers (cells without a date format) were ignored in the room-block patient list and cycle end dates
- **Fixed:** call list after a room block – dates shown as text (not as a number like 11.01), patients ordered by appointment time, list cleared when the block is cancelled
- **Performance:** no change compared with 1.10.9.1, as planned for the last 1.x release. Processing time without dialogs (median), baseline for 2.0.0 (#18): saving a patient 1.5 s, finding a date 2.7 s, slot proposals 1.25 s, backup 2.0 s, opening the file 3–4 s

Full history of changes: [CHANGELOG.md](CHANGELOG.md)
