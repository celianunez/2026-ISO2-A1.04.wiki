# Project Overview

<div class="meta"><span class="pill">Comprehensive management system for radiodiagnostics</span><span class="pill">SESCAM</span><span class="pill">Draft v0.1</span></div>

## Purpose

SESCAM needs to coordinate diagnostic imaging tests (X-ray, ultrasound, mammography, CT, MRI) between four groups of people — patients, physicians, admissions staff and system administrators — and three hospital systems that already exist: the corporate SSO, the electronic health record (HCE) and the RIS/PACS that stores the images.

Today that coordination is manual and telephone-based. The project builds one system that:

- lets a physician prescribe a test with a clinical indication, a justification and a priority;
- lets admissions book it in a compatible slot, without overlaps, and manage waiting lists by priority;
- records how the exam was actually performed and any incident;
- lets the radiologist write, review, sign and version the report, opening the images from a web DICOM viewer;
- lets the patient confirm or cancel appointments, read the preparation instructions, consult the report, their history and the clinical guides, and answer a satisfaction survey;
- audits every access to clinical data and produces operational and global statistics.

## Scope

**In scope**

- 26 user stories organised in 4 epics: patient (5), physician (7), admissions (6), system administrator (8).
- Authentication through corporate SSO — **simulated**.
- Patient data from HCE/admission via FHIR/HL7 — **simulated**.
- Image retrieval from RIS/PACS via DICOM — **simulated**. Images are never copied or stored.
- Notifications (reminders, preparation, report available) through a decoupled channel — email stub and in-app inbox.

**Out of scope**

- Real connections to hospital systems. Every external system sits behind a replaceable adapter with a simulator (HU-20, HU-21, HU-24).
- Real patient data. Fictitious data only.
- Image storage, image processing or diagnosis support.
- Mobile native applications.

## Actors

| Actor | Type | Responsibility |
|---|---|---|
| Patient | Person | Manages own appointments, reads guides, reports, incidents and surveys |
| Physician | Person | Prescribes tests and follow-ups, records execution, writes and signs reports |
| Admissions staff | Person | Registers patients, books/reschedules appointments, worklists, waiting list |
| System administrator | Person | Configuration, roles, catalogue, audit, statistics |
| Corporate SSO | External system | Identifies users; the role comes from the corporate identity |
| HCE / admission | External system | Source of patient demographic data (FHIR/HL7) |
| RIS / PACS | External system | Stores and serves the DICOM images |
| Email / push channel | External system | Delivery channel for notifications |
| Timer (scheduler) | Internal actor | Sends due reminders and generates follow-up requests |

## Constraints and decided items

| Item | What we work with |
|---|---|
| Language and build | Java with Maven, multi-module (one submodule per component). JDK 17 as a placeholder, to confirm in `DECISIONS.md` |
| How modules talk | Only through interfaces. A module never uses another module's implementation classes |
| Process | Unified Process: use-case driven, iterative, architecture-centric. 1 requirement = 1 use case (same number, with a client and a server part) = 1 iteration. SemVer per component. Git Flow |
| Team decisions | Similar functionalities share a module; everything in English; OpenCode as the agent tool; the coordinator administers the repository |
| Confirmed by the professor | The repository `2026-ISO2-A1.04` can be public; SSO, EHR and RIS/PACS are simulated, not connected; fictitious data only |
| Course tools | Eclipse and Visual Paradigm (licences on the Virtual Campus); agentic environments such as OpenCode and VS Code are allowed |
| Documentation language | English |

## Deliverables and deadlines

| Deliverable | Date | Evidence |
|---|---|---|
| Theory report | 13 November 2026 | Moodle submission |
| Practical delivery | 15 December 2026 | Repository evidence: wiki, commits, issues, Kanban board, Insights |

## Epics at a glance

| Epic | User stories | Story points | Hours without AI | Hours with AI |
|---|---:|---:|---:|---:|
| 1 — Patient | 5 | 18 | 48 | 24 |
| 2 — Physician | 7 | 29 | 80 | 40 |
| 3 — Admissions | 6 | 26 | 72 | 36 |
| 4 — System administrator | 8 | 43 | 122 | 61 |
| **Total** | **26** | **116** | **322** | **161** |

> Iteration 0 (inception) and the final integration/ packaging iteration are not included: they are estimated separately.

## Success criteria

1. Every use case in the iteration has acceptance tests for its main flow and for each documented alternative flow and exception.
2. CI is green on every pull request and the build works on all six machines.
3. The full traceability chain works: meeting → issue → board → branch → PR → review → merge.
4. No real patient data, credentials or secrets in the repository.
5. The final delivery integrates all components in one tagged build.
