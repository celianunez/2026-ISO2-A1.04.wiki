# Iteration 6 Page

**Construction** · **10/12/2026 → 12/12/2026** (re-planned, D-25) · planned in v1.0: W50 · Block 4 — Exploitation

**Configuration:** CFG-06 · `0.7.0-beta.1` · **Beta** — see [Configurations and Releases](Configurations-and-Releases).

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

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-04 | Pat·4 | CU-04 Submit incidents and satisfaction surveys | CU-04-C | CU-04-S | 4 | 6 |
| FR-05 | Pat·5 | CU-05 Consult clinical guides and follow-up calendar | CU-05-C | CU-05-S | 4 | 6 |
| FR-11 | Ph·6 | CU-11 Consult operational metrics of my requests | CU-11-C | CU-11-S | 4 | 6 |
| FR-16 | Adm·5 | CU-16 Generate operational reports | CU-16-C | CU-16-S | 4 | 6 |
| FR-22 | Sys·5 | CU-22 Consult global statistics and usage reports | CU-22-C | CU-22-S | 4 | 6 |

One use case per functional requirement, with a client part and a server part (D-23, D-24). The flows of each use case and the template are in [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v0.3). Modules created (+) or changed (~) in this iteration:

- **+ `radio-feedback`** (C10): patient incidents and the satisfaction survey.
- **+ `radio-metrics`** (C11): one shared metrics engine: physician, operational and global.
- **~ `radio-catalogue`** (C3): clinical guides.
- **~ `radio-request`** (C5): follow-up calendar.
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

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
