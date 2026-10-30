# Iteration 12

<div class="meta"><span class="pill">Elaboration</span><span class="pill">Week W47</span><span class="pill">Iteration 12</span><span class="pill">8 SP</span><span class="pill">24 h without AI</span></div>

Week W47 · 2026-11-16 → 2026-11-22 · builds block 2

## Requirements

### HU-21 · Integrate HCE and admission (FHIR/HL7)

**As an** administrator, **I want** to integrate the health record and admission with HL7 and FHIR, **so that** patient data is obtained without duplicating it.

- Patient data is obtained from admission/HCE via FHIR or HL7.
- The integration has a replaceable adapter and a simulator.
- Integration failures are recorded and do not block the rest of the system.

`8 SP · Block 2 · CU-41, CU-42`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-41 | Obtain patient data from HCE/admission | System | System |
| CU-42 | Record integration failure | System | System |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C6 | Patients | Register, update and deactivate patients; data from HCE/admission |
| C19 | HCE / admission adapter | FHIR/HL7 gateway plus simulator |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/12-...` | ☐ Not started |
| Interface and contract | ☐ |
| Unit and acceptance tests | ☐ |
| CI green | ☐ |
| Pull request reviewed by a teammate | ☐ |

### Definition of Done

- ☐ `mvn -B verify` is green locally and in CI.
- ☐ Main flow and every alternative flow and exception have a test.
- ☐ Permissions checked on the server, not only in the UI.
- ☐ Documentation and `CHANGELOG.md` updated.
- ☐ Issue linked (`Closes #…`) and moved to Done on the board.

## Effort and status

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 8 | 24 | 12 | Not started |

**Created by:** to be assigned · **Reviewed by:** to be assigned
