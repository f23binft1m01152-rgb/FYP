# Admission Eligibility & Merit Advisory Engine

A web application that computes a candidate's admission aggregate across many Pakistani universities from a single academic profile, checks program eligibility rule by rule, estimates admission likelihood from published closing merit, and recommends which programs to apply to within the number of applications the candidate can afford.

Final Year Project — BS Information Technology

---

## The problem

Every university in Pakistan publishes its own merit formula, its own eligibility conditions and its own closing merit figures. A candidate applying to ten universities has to perform ten separate calculations under ten separate rule sets, usually by hand, usually under deadline pressure, and usually without knowing whether their aggregate stands any real chance.

## What the system does

| Capability | Description |
|---|---|
| Aggregate computation | Computes the aggregate for every institution from one entered profile, with the contribution of each component shown |
| Eligibility checking | Evaluates every condition separately and names the exact rule behind every refusal |
| Likelihood estimation | Places the aggregate against recorded closing merit and reports a Safe, Moderate or Reach band with its margin |
| Portfolio recommendation | Selects a balanced set of programs within the candidate's application limit and risk attitude |
| Deadline tracking | Orders the shortlist by closing date and alerts the candidate before each deadline |

## Design principles

**Institutional knowledge is data, not code.** A merit formula is stored as text in a small formula language and interpreted at run time, so a new university is added through the administrative interface and never through a code change.

**Every number is explainable.** An aggregate carries its component breakdown, a refusal carries the rule that failed, and a likelihood band carries the figures and the number of cycles it was derived from.

**No invented certainty.** A program with no recorded closing merit is labelled as having insufficient data and is given no band at all.

## Technology

- Python 3.12, Django 5
- PostgreSQL 16
- Chart.js for trend and breakdown charts
- WeasyPrint for PDF report export
- pytest for the test suite

The formula lexer, parser and evaluator, the eligibility rule engine, the likelihood estimation strategies and the portfolio selector are written for this project. No parser generator is used.

## Documentation

| Document | Status |
|---|---|
| Software Requirements Specification (SRS) | Submitted |
| Software Design Document (SDD) | Submitted |

## Project status

| Phase | Scope | Status |
|---|---|---|
| Phase 1 | Formula language, eligibility rule engine, likelihood estimation, portfolio selection, student and administrator screens | In development |
| Phase 2 | Counsellor cohorts, bulk import, PDF export, email deadline alerts, application tracker | Planned |

## Repository layout

```
README.md                                              This file
SRS_Admission_Eligibility_and_Merit_Advisory_...docx   Software Requirements Specification
SDD_Admission_Eligibility_and_Merit_Advisory_...docx   Software Design Document
```

Source directories (`src/`, `tests/`, `data/`) are added as Phase 1 development begins.

## Author

**Danish Raza** — Roll No. F23BINFT1M01152, Section 3M

Supervisor: **Dr Rizwan Ali Shah**

---

*Last updated: 27 December 2026*
