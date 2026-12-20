# Rehab Scheduler – appointment system for outpatient rehabilitation
![Control panel - registration form,slot suggestions and room utilisation](./start-panel-1.9.1.png)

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
- **Definition of done** – tested in daily work, changelog entry, guidebook updated, version number in the file name, the workbook and the macros.
- **Domain rules with a legal basis** – scheduling rules are checked against the Polish act on publicly funded health care services and NFZ guidance, and kept as written rules approved by the head of department.
- **AI-assisted development** – code, analyses and documentation are built with Claude (Anthropic) via the GitHub integration. Requirements, domain rules, decisions, testing in daily work and acceptance of every release are done by the author; every change to this repository is approved by the author first.

## Tech stack

`Python` · `openpyxl` · `Excel` · `VBA` · `LibreOffice (headless)` · data modelling (star schema)

Next stage: an analytical model in **Power BI / Power Query** on synthetic data
(room utilisation, contract fulfilment, no-show rates, seasonality of registrations).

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

## Changelog

Versioning follows [Semantic Versioning](https://semver.org): MAJOR – breaking changes to the workbook structure,
MINOR – new features or substantial internal improvements, PATCH – fixes and small adjustments.

### 1.10.9 – 2026-12-20
- **Changed:** patient slip header – REGON and tax ID (NIP) on one line, the NFZ contract number on its own line below
- **Added:** test patients for the development period – two reserved national IDs that cannot exist (month and day 00), one adult and one child; accepted by the form without duplicate or no-show warnings, otherwise behaving like normal patients; tagged "test" in the performance log; to be removed before 2.0.0
- **Changed:** guidebook – clicking a chapter in the table of contents shows the chapter title at the top of the screen
- **Fixed:** the version number in the performance log was read by Excel as a date (1.10.8 → 1.10.2008); it is now written as "v1.10.9", and "Show measurements" repairs older entries

### 1.10.8 – 2026-12-20
- **Added:** a procedure can be entered by a fragment of its name (e.g. "mas") – one match inserts the code, several show a numbered pick list; the drop-down offers "name – code"; the cell always keeps only the code, and the conversion happens before slot proposals, so it adds no recalculation
- **Changed:** patient slip – consultation date on two lines ("Mon 04.01.2027" / "9:00"), larger font, built without regional-format functions; larger gap under the logo, department block centred
- **Fixed:** no automatic backups when the workbook is opened read-only (other users' sessions could rotate out the registrar's backups)
- **Changed:** guidebook – starting mid-cycle and entering a procedure by name

### 1.10.7 – 2026-12-20
- **Added:** performance log – how long the workbook's operations take (saving a patient, slot proposals, finding a date, archiving, settlement, room blocks, printing, backups, opening and saving the file); one row per event in a CSV file in a separate folder, buffered in memory and written on save, every 30 minutes and on close; no patient or staff data
- **Added:** when a record is edited, the log notes how many times slot proposals were recalculated and whether a consultation (0021) was changed into treatments
- **Added:** "File diagnostics" and "Show measurements" buttons in Settings; guidebook chapter on measurements and diagnostics
- **Fixed:** when a consultation (0021) was changed into treatments, the reserved massage / group / whirlpool / manual therapy hour could be lost depending on the order in which codes were typed
- **Performance:** the list of free consultation slots is written in one block instead of up to 344 single cell writes. Measured with the new log (patient with a consultation): consultation slot list 15.6 s → 0.3 s, slot proposals 17.5 s → 2.1 s, "Find a date" 24.4 s → 5.3 s, loading a record for editing 23.2 s → 6.2 s
- **Baseline for the next releases:** opening the file ~15 s (of which the backup copy ~13 s), saving the file ~17 s, saving a patient ~10 s

### 1.10.6 – 2026-12-15
- **Changed:** patient slip header simplified – logo and institution name, then department name, address and registration numbers centred, with clear spacing
- **Changed:** printed guidebook font reduced to 10 pt (headings scaled accordingly) – 8 A4 pages

### 1.10.5 – 2026-12-15
- **Changed:** patient slip header follows the institution's official letterhead layout (logo and institution name, department details left-aligned) – it is an external document

### 1.10.4 – 2026-12-15
- **Changed:** printed guidebook – larger font (12 pt), page layout fitted to A4 portrait, footer with version number and page numbers ("Page 2 / 12")

### 1.10.3 – 2026-12-15
- **Changed:** "Find a date" also works when editing a record (rescheduling) – it searches only cycles after the patient's current start date
- **Changed:** guidebook – new chapter on rescheduling at the patient's request

### 1.10.2 – 2026-12-15
- **Fixed:** macro compile error in the per-weekday room hours check (a variable name clashed with a VBA keyword); build now checks variable names against VBA keywords

### 1.10.1 – 2026-12-15
- **Changed:** built-in user guide rewritten as a guidebook – 20 chapters covering every feature step by step (goal → steps → expected result → notes), with a clickable table of contents, status glossary and troubleshooting table

### 1.10.0 – 2026-12-15
- **Added:** public holidays 2026–2040 calculated automatically (including Christmas Eve), plus a list of clinic-specific days off – both shift cycle end dates
- **Added:** cycle numbering by year (2027/01, 2027/02…) and a button that moves the cycle list forward once a year, keeping massage shift rotation and manually changed dates
- **Added:** room opening hours per weekday (e.g. shorter Thursdays); slot proposals and date search skip slots outside those hours
- **Added:** automatic backups – on open, every 30 minutes when changed, on close (16 recent + 14 daily copies)
- **Added:** archive records older than 12 months move to password-protected yearly files (Archiwum_YYYY.xlsx)
- **Added:** reminders on the control panel – a cycle has ended since the last archiving; active records approaching the capacity limit
- **Added:** red warning when the date in the workbook is stale (macros disabled or the file left open overnight)
- **Changed:** capacity raised from 1,000 to 1,200 active patient records

### 1.9.1 – 2026-12-14
- **Added:** version number on the control panel, with a warning when the pasted macros are a different version than the workbook
- **Changed:** release files are named with their version number (workbook and macro file)

### 1.9.0 – 2026-12-14
- **Changed:** performance – saving a patient, clearing the form, restoring a no-show and room blocks no longer recalculate the whole workbook after every written cell
- **Changed:** display-only sheets (daily list, free slots, settlement) are calculated only while open and refresh on activation
- **Changed:** full recalculation before every printout

### 1.8.3 – 2026-12-14
- **Changed:** restoring a no-show patient also fills in surname and first name; the prompt shows the patient's name

### 1.8.2 – 2026-12-14
- **Fixed:** archiving and settlement confirmation recalculated the whole workbook after every written cell, freezing Excel for minutes; calculation is now suspended and data written in blocks

### 1.8.1 – 2026-12-14
- **Fixed:** runtime error when the list of proposed cycles was longer than 255 characters
- **Added:** version number at the top and an end marker at the bottom of the macro file, to detect incomplete pasting

### 1.8.0 – 2026-12-14
- **Added:** "Find a date" button – the 3 nearest treatment cycles (up to 8 months ahead) with space in every required room: cycle limit, room limits, a free time slot on all 10 days for slot-based rooms and, for consultations, a free slot in the 2 weeks before the start; full cycles are listed with the reason
- **Added:** the search runs on demand in VBA memory – no new formulas, no extra recalculation while typing

### 1.7.0 – 2026-12-14
- **Added:** patient statuses – waiting → awaiting decision (from the start day) → in progress / no-show → completed; nothing changes automatically
- **Added:** settlement sheet – pick a cycle start date, mark only no-shows, confirm; decisions are reversible
- **Added:** a no-show frees the patient's time slots immediately
- **Added:** reminder on the control panel – patients awaiting a decision and records ready for archiving
- **Added:** registration warnings – overlapping active cycle for the same patient; previous no-show (loads previous procedure codes and adds a note)
- **Added:** daily list shows consultation reservations; archive stores the final status
- **Changed:** archiving rules – cancellations immediately, completed cycles after their end, no-shows only after confirmation, patients awaiting a decision never

### 1.6.3 – 2026-12-14
- **Added:** consultation slot occupancy per cycle; markers showing which rooms are reserved for a consultation
- **Changed:** cancelled and completed records shown in grey; daily list printed page by page

### 1.6.2 – 2026-12-14
- **Changed:** back side of the patient care card fills the whole A5 page, thinner table lines

### 1.6.1 – 2026-12-08
- **Fixed:** consultation slot list did not appear (date of birth from the national ID read as a number instead of a date)
- **Fixed:** "room full" warning checked every massage room instead of the one selected
- **Fixed:** current hours and consultation date not loaded when editing a record
- **Changed:** consultation slots sorted from the date closest to the cycle start; shorter labels that fit the form field
- **Changed:** daily consultation list redesigned to match the paper template (A5 landscape, two parallel stations, therapist selectable per row)

### 1.6.0 – 2026-12-07
- **Added:** physiotherapy consultations (code 0021) with a weekly therapist schedule, free-slot selection and room reservation
- **Added:** edit / complete a patient record from search (replace the consultation with prescribed treatments)
- **Added:** "reprint last document" button
- **Changed:** patient care card printed double-sided on A5; referral letter printed as two separate copies

### 1.5.0 – 2026-12-07
- **Added:** room blocks (leave, illness, equipment failure) with a printable call list of affected patients
- **Added:** cancel / withdraw a patient directly from search

### 1.4.0 – 2026-12-04
- **Changed:** performance optimisation – removed volatile functions, instant response while typing

### 1.3.0 – 2026-12-03
- **Added:** control panel, search including archive, archive with automatic backup, patient slip and referral letter

### 1.0.0 – 1.2.0 – 2026-12-02 / 03
- **Added:** data model, scheduling, NFZ billing rules, patient care card, daily lists, capacity limits

---

*Private project. All examples in this description are generic; the repository contains no patient data or internal materials.*
