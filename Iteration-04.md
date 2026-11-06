# Iteration 4 Page

**Construction** · Week W48 (23/11/2026 → 29/11/2026) · Block 3a — Execution, reports and images

## Requirements

First half of block 3: the test is performed, the radiologist writes and signs the report and opens the DICOM images retrieved from the PACS.

- **HU-10: Record the execution of the test and its incidents**  
  **As a** physician, **I want** to record how a test was performed and document clinical or operational incidents, **so that** there is traceability.

- **HU-09: Write, review and sign diagnostic reports**  
  **As a** physician, **I want** to write, edit, review and sign the report of a test, **so that** I issue the diagnosis of my patients.

- **HU-24: Integrate RIS/PACS (DICOM)**  
  **As an** administrator, **I want** to integrate the RIS/PACS through DICOM, **so that** images are retrieved without duplicating them.

- **HU-25: View DICOM images from the report**  
  **As a** physician, **I want** to open the images of the test in a web DICOM viewer from the report, **so that** I can support the diagnosis.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

*Use case diagram: pending.*

| **FR#** | **USE CASE** | **PRIORITY** | **ITERATION** | **DEFINITION** |
|---|---|---|---|---|
| FR-10 | CU-22 | 3 | 4 | Record test execution |
| FR-10 | CU-23 | 3 | 4 | Record execution incident |
| FR-09 | CU-19 | 3 | 4 | Write report |
| FR-09 | CU-20 | 3 | 4 | Review and sign report |
| FR-24 | CU-43 | 3 | 4 | Retrieve images from the PACS |
| FR-25 | CU-21 | 3 | 4 | View the images of the test |

Use cases follow the template of [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Layered modular monolith (see [Architecture](Architecture)). Components touched in this iteration:

- **C1 · UI client**: Screens for each role. No business logic.
- **C2 · API / controllers**: Entry point, validation, permissions checked on the server.
- **C9 · Exam execution**: Actual time, room/equipment, observations and incidents.
- **C10 · Diagnostic reports**: Draft, review and sign with versioning; patient history.
- **C11 · Image access**: DICOM web viewer access; degrades when the PACS is down.
- **C15 · Audit**: Append-only audit of every access to clinical data.
- **C17 · Persistence**: Repository implementations (JPA/JDBC).
- **C20 · RIS/PACS adapter**: DICOM query/retrieve gateway plus simulator.

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-4-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 16 | 44 | 22 | Not started |
