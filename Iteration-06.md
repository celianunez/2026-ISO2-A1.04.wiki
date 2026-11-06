# Iteration 6 Page

**Construction** · Week W50 (07/12/2026 → 13/12/2026) · Block 4 — Exploitation

## Requirements

Block 4: incidents and surveys, clinical guides, operational metrics, operational reports and global statistics.

- **HU-04: Submit incidents and satisfaction surveys**  
  **As a** patient, **I want** to report incidents and rate the care received, **so that** I contribute to improving the service.

- **HU-05: Consult clinical guides and periodic follow-ups**  
  **As a** patient, **I want** to access clinical guides and my calendar of periodic reviews, **so that** I know which follow-up tests apply to me and when.

- **HU-11: Consult operational metrics of my requests**  
  **As a** physician, **I want** to see waiting times, resource use and follow-up compliance, **so that** I can evaluate how my requests are served.

- **HU-16: Generate operational reports**  
  **As** admissions staff, **I want** to generate reports on occupancy, waits and cancellations, **so that** I can evaluate how the service works.

- **HU-22: Global statistics and usage reports**  
  **As an** administrator, **I want** to see global statistics of the system, **so that** I know its use and performance.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

*Use case diagram: pending.*

| **FR#** | **USE CASE** | **PRIORITY** | **ITERATION** | **DEFINITION** |
|---|---|---|---|---|
| FR-04 | CU-09 | 4 | 6 | Submit incident |
| FR-04 | CU-10 | 4 | 6 | Answer satisfaction survey |
| FR-05 | CU-11 | 4 | 6 | Consult clinical guides |
| FR-05 | CU-12 | 4 | 6 | Consult follow-up calendar |
| FR-11 | CU-24 | 4 | 6 | Consult physician operational metrics |
| FR-16 | CU-35 | 4 | 6 | Generate operational report |
| FR-22 | CU-44 | 4 | 6 | Consult global statistics |

Use cases follow the template of [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Layered modular monolith (see [Architecture](Architecture)). Components touched in this iteration:

- **C1 · UI client**: Screens for each role. No business logic.
- **C2 · API / controllers**: Entry point, validation, permissions checked on the server.
- **C5 · Catalogue & guides**: Test types with all their attributes and the clinical guides.
- **C7 · Diagnostic requests**: Prescription, follow-up series, filters and the request status.
- **C12 · Incidents & surveys**: Patient incidents and the satisfaction survey.
- **C13 · Metrics & statistics**: One shared metrics engine: physician, operational and global.
- **C17 · Persistence**: Repository implementations (JPA/JDBC).

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-6-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 20 | 54 | 27 | Not started |
