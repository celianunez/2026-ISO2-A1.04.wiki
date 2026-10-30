# Iteration 06

<div class="meta"><span class="pill">Elaboration</span><span class="pill">Week W46</span><span class="pill">Iteration 6</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W46 · 2026-11-09 → 2026-11-15 · builds block 2

## Requirements

### HU-06 · Prescribe a diagnostic test

**As a** physician, **I want** to prescribe a test stating clinical indication, justification and priority, **so that** admissions can book the patient.

- I select the patient and the test type from the catalogue; indication and justification are mandatory.
- Priority (urgent, preferential, routine) is mandatory.
- The system warns me if the test has safety restrictions or needs contrast and informed consent.
- The request stays in status *pending appointment* and is visible to admissions.

`5 SP · Block 2 · CU-13 · depends on HU-12, HU-18, HU-23`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-13 | Prescribe diagnostic test | User | Physician |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C7 | Diagnostic requests | Prescription, follow-up series, filters and the request status |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/6-...` | ☐ Not started |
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
| 5 | 14 | 7 | Not started |

**Created by:** to be assigned · **Reviewed by:** to be assigned
