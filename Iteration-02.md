# Iteration 2 Page

**Elaboration** · Week W46 (09/11/2026 → 15/11/2026) · Block 2a — Patient data and prescription

**Configuration:** CFG-02 · `0.3.0-alpha.1` · **Alpha 1** — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

First half of block 2: patient data arrives from HCE/admission, admissions can manage it and the physician can prescribe a test.

- **HU-21: Integrate HCE and admission (FHIR/HL7)**  
  **As an** administrator, **I want** to integrate the health record and admission with HL7 and FHIR, **so that** patient data is obtained without duplicating it.

- **HU-12: Manage patient demographic data**  
  **As** admissions staff, **I want** to register, modify and deactivate patients, **so that** their data stays up to date.

- **HU-06: Prescribe a diagnostic test**  
  **As a** physician, **I want** to prescribe a test stating clinical indication, justification and priority, **so that** admissions can book the patient.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

*Use case diagram: pending.*

| **FR#** | **USE CASE** | **PRIORITY** | **ITERATION** | **DEFINITION** |
|---|---|---|---|---|
| FR-21 | CU-41 | 2 | 2 | Obtain patient data from HCE/admission |
| FR-21 | CU-42 | 2 | 2 | Record integration failure |
| FR-12 | CU-25 | 2 | 2 | Register patient |
| FR-12 | CU-26 | 2 | 2 | Modify patient data |
| FR-12 | CU-27 | 2 | 2 | Deactivate patient |
| FR-06 | CU-13 | 2 | 2 | Prescribe diagnostic test |

Use cases follow the template of [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v0.3). Modules created in this iteration:

- **`radio-hce-adapter`** (C16): FHIR/HL7 gateway plus simulator.
- **`radio-patient`** (C4): register, update and deactivate patients; data from HCE/admission.
- **`radio-request`** (C5): prescription and the request status (only this module changes it, D-07).
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-2-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 18 | 52 | 26 | Not started |
