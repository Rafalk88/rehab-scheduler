# Rehab Scheduler – appointment system for outpatient rehabilitation
![Control panel - registration form,slot suggestions and room utilisation](docs/start-panel.png)

> **Status:** active development · current version **1.6.1** · private project · source code and data are not published

A tool for centralised patient registration in an outpatient rehabilitation department.
It replaces separate paper logbooks kept by each treatment room with a single point of registration:
a patient is entered once, and the system assigns them to treatment rooms, enforces capacity limits,
applies National Health Fund (NFZ) billing rules and prepares documents for printing.

This repository contains a project description only. Source code, data and internal document templates
remain private – the tool processes special-category personal data (GDPR).

---

## Problem

- Each treatment room kept its own logbook, so patients walked from room to room to book their treatments.
- The same patient data was copied by hand many times by different staff members.
- There was no shared view of room utilisation or free slots in upcoming treatment cycles.
- NFZ billing rules were applied manually for every patient.

## Solution

An Excel workbook with VBA macros, **generated from Python code** (openpyxl) and verified automatically
(headless recalculation in LibreOffice, print previews).

| Area | What it does |
| --- | --- |
| Registration | One form; suggests only time slots that are free for the whole 10-day treatment cycle |
| Scheduling | Star schema: a fact table of sessions (patient × room × day) plus dimensions (rooms, procedures, cycles, calendar) |
| Business rules | NFZ billing products, procedure pairing, capacity limits, staff shift rotation, therapist working days |
| Consultations | Physiotherapy consultations before treatments are prescribed, with room capacity reserved in advance |
| Changes | Schedule exceptions, cancellations, room blocks (leave, equipment failure) with a call list of affected patients |
| Documents | Automatically filled A5/A4 printouts for patients, staff and referring physicians |
| Archive | Moves completed cycles to an archive, with an automatic backup |
| Safeguards | Sheet protection, "who and when" audit trail, synthetic data only outside the production environment |

## Scale (December 2026)

- 22 worksheets, ~430k formulas, ~1,400 lines of VBA
- 8 treatment rooms + physiotherapy consultations, a catalogue of 65 ICD-9 procedures mapped to billing products
- ~1,700–1,900 referrals per year (1,881 in 2025)

## Tech stack

`Python` · `openpyxl` · `Excel` · `VBA` · `LibreOffice (headless)` · data modelling (star schema)

Next stage: an analytical model in **Power BI / Power Query** on synthetic data
(room utilisation, contract fulfilment, no-show rates, seasonality of registrations).

## Planned releases

Version numbers are preliminary and may shift as priorities change.

### 1.7.0 – Attendance and cycle settlement
- [ ] Patient statuses: waiting → in progress / no-show; cancellations go straight to the archive
- [ ] "Awaiting decision" reminder from the cycle start date (status set manually, nothing changes automatically)
- [ ] No-show frees the patient's time slots immediately
- [ ] Warning when a patient being registered is already in an active or upcoming cycle
- [ ] New appointment after a no-show in one click (procedure codes copied, note added automatically)
- [ ] Archiving only after the cycle ends and only for settled patients; no-shows archived after confirmation

### 1.8.0 – Multi-year operation
- [ ] Public holidays calculated automatically, plus a manual list for clinic-specific days off
- [ ] Calendar moves forward one year with a single button
- [ ] Cycle numbering by year (e.g. 2027/01)
- [ ] Rolling 12-month archive in the workbook, older years exported to yearly archive files
- [ ] Capacity raised to 1,200 active records, with warnings when limits are approached
- [ ] Reminder to archive after each cycle ends
- [ ] Automatic backups: on open, every 30 minutes when changed, on close (rotation: 16 recent + 14 daily)
- [ ] Red warning when the workbook is opened with macros disabled

### 2.0.0 – Production release
- [ ] Data migration from a previous workbook version with one button
- [ ] Clean production version without test data
- [ ] Final settings: real room limits, staff breaks, procedure catalogue review
- [ ] Patient information text on the appointment slip
- [ ] Approval by IT and the data protection officer before going live with real data

### Later
- [ ] Separate statistics workbook (Power Query, read-only) – utilisation, no-shows, seasonality
- [ ] Analytical model in Power BI on synthetic data

### Done
- [x] 1.0–1.3 – Registration, scheduling, NFZ billing rules, printouts, control panel, search, archive
- [x] 1.4 – Performance optimisation
- [x] 1.5 – Room blocks, cancellation from search
- [x] 1.6 – Physiotherapy consultations, record editing, double-sided printing

## Changelog

Versioning follows [Semantic Versioning](https://semver.org): MAJOR – breaking changes to the workbook structure,
MINOR – new features, PATCH – fixes and small adjustments.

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
