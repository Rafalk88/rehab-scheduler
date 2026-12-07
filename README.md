# Rehab Scheduler – appointment system for outpatient rehabilitation

> **Status:** active development · private project · source code and data are not published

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

- 22 worksheets, ~430k formulas, ~1,350 lines of VBA
- 8 treatment rooms, a catalogue of 65 ICD-9 procedures mapped to billing products
- 130–310 new patients per month

## Tech stack

`Python` · `openpyxl` · `Excel` · `VBA` · `LibreOffice (headless)` · data modelling (star schema)

Next stage: an analytical model in **Power BI / Power Query** on synthetic data
(room utilisation, contract fulfilment, no-show rates, seasonality of registrations).

## Roadmap

- [x] Registration, scheduling, NFZ billing rules, printouts
- [x] Control panel, search, archive, room blocks
- [x] Physiotherapy consultations and record editing
- [ ] Attendance statuses and end-of-cycle settlement
- [ ] Multi-year operation: automatic public holidays, yearly archives, backups every 30 minutes
- [ ] Data migration between workbook versions
- [ ] Analytical model in Power BI (synthetic data)

## Work log

| Date | Work done |
| --- | --- |
| 2026-12-07 | Physiotherapy consultations, record editing, duplex printing, room blocks |
| 2026-12-04 | Performance optimisation (removed volatile functions) |
| 2026-12-03 | Control panel, search, archive, printouts for patients and physicians |
| 2026-12-02 | Data model, scheduling, NFZ billing rules, patient care card |

---

*Private project. All examples in this description are generic; the repository contains no patient data or internal materials.*
