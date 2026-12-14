# Rehab Scheduler – appointment system for outpatient rehabilitation
![Control panel - registration form,slot suggestions and room utilisation](./start-panel-1.9.1.png)

> **Status:** active development · current version **1.9.1** · private project · source code and data are not published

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
| Finding a date | Finds the 3 nearest treatment cycles with space in every required room, on demand |
| Scheduling | Star schema: a fact table of sessions (patient × room × day) plus dimensions (rooms, procedures, cycles, calendar) |
| Business rules | NFZ billing products, procedure pairing, capacity limits, staff shift rotation, therapist working days |
| Consultations | Physiotherapy consultations before treatments are prescribed, with room capacity reserved in advance |
| Attendance | Patient statuses (waiting → awaiting decision → in progress / no-show → completed), cycle-start settlement sheet |
| Changes | Schedule exceptions, cancellations, room blocks (leave, equipment failure) with a call list of affected patients |
| Documents | Automatically filled A5/A4 printouts for patients, staff and referring physicians |
| Archive | Moves settled cycles to an archive with their final status, with an automatic backup |
| Safeguards | Sheet protection, "who and when" audit trail, overlap warnings, synthetic data only outside the production environment |

## Scale (December 2026)

- 23 worksheets, ~430k formulas, ~1,900 lines of VBA
- 8 treatment rooms + physiotherapy consultations, a catalogue of 65 ICD-9 procedures mapped to billing products
- ~1,700–1,900 referrals per year (1,881 in 2025)

## Tech stack

`Python` · `openpyxl` · `Excel` · `VBA` · `LibreOffice (headless)` · data modelling (star schema)

Next stage: an analytical model in **Power BI / Power Query** on synthetic data
(room utilisation, contract fulfilment, no-show rates, seasonality of registrations).

## Planned releases

Version numbers are preliminary and may shift as priorities change.

### 1.10.0 – Multi-year operation
- [ ] Public holidays calculated automatically, plus a manual list for clinic-specific days off
- [ ] Calendar moves forward one year with a single button
- [ ] Cycle numbering by year (e.g. 2027/01)
- [ ] Rolling 12-month archive in the workbook, older years exported to yearly archive files
- [ ] Capacity raised to 1,200 active records, with warnings when limits are approached
- [ ] Reminder to archive after each cycle ends
- [ ] Automatic backups: on open, every 30 minutes when changed, on close (rotation: 16 recent + 14 daily)
- [ ] Red warning when the workbook is opened with macros disabled
- [ ] Room opening hours per weekday

### 2.0.0 – Production release
- [ ] Data migration from a previous workbook version with one button
- [ ] Clean production version without test data
- [ ] Final settings: real room limits, staff breaks, procedure catalogue review
- [ ] Patient information text on the appointment slip
- [ ] Authorship and version footer, change log of settings, VBA project protection
- [ ] Staff schedule summary for approval
- [ ] Approval by IT and the data protection officer before going live with real data

### Later
- [ ] Rebuild of the session fact table if further performance gains are needed
- [ ] Separate statistics workbook (Power Query, read-only) – utilisation, no-shows, seasonality
- [ ] Analytical model in Power BI on synthetic data

### Done
- [x] 1.0–1.3 – Registration, scheduling, NFZ billing rules, printouts, control panel, search, archive
- [x] 1.4 – Performance optimisation
- [x] 1.5 – Room blocks, cancellation from search
- [x] 1.6 – Physiotherapy consultations, record editing, double-sided printing
- [x] 1.7 – Attendance and cycle settlement
- [x] 1.8 – Finding the nearest free treatment cycle
- [x] 1.9 – Calculation performance

## Changelog

Versioning follows [Semantic Versioning](https://semver.org): MAJOR – breaking changes to the workbook structure,
MINOR – new features or substantial internal improvements, PATCH – fixes and small adjustments.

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
