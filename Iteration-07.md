# Iteration 07

<div class="meta"><span class="pill">Elaboration</span><span class="pill">Week W46</span><span class="pill">Iteration 7</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W46 · 2026-11-09 → 2026-11-15 · builds block 2

## Requirements

### HU-12 · Manage patient demographic data

**As** admissions staff, **I want** to register, modify and deactivate patients, **so that** their data stays up to date.

- Registration requires the mandatory fields and rejects duplicate identifiers.
- I can modify contact and demographic data with a record of the change.
- Deactivation is logical: it keeps the history and blocks new appointments.

`5 SP · Block 2 · CU-25, CU-26, CU-27 · depends on HU-18, HU-21`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-25 | Register patient | User | Admissions |
| CU-26 | Modify patient data | User | Admissions |
| CU-27 | Deactivate patient | User | Admissions |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C6 | Patients | Register, update and deactivate patients; data from HCE/admission |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/7-...` | ☐ Not started |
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
