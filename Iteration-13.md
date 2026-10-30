# Iteration 13

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W47</span><span class="pill">Iteration 13</span><span class="pill">3 SP</span><span class="pill">8 h without AI</span></div>

Week W47 · 2026-11-16 → 2026-11-22 · builds block 3

## Requirements

### HU-10 · Record the execution of the test and its incidents

**As a** physician, **I want** to record how a test was performed and document clinical or operational incidents, **so that** there is traceability.

- I record the actual time, the room/equipment used and observations.
- I can link incidents (technical, clinical, patient absent) to the execution.
- The request becomes *performed* when the execution is saved.

`3 SP · Block 3 · CU-22, CU-23 · depends on HU-13`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-22 | Record test execution | User | Physician |
| CU-23 | Record execution incident | User | Physician |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C9 | Exam execution | Actual time, room/equipment, observations and incidents |
| C15 | Audit | Append-only audit of every access to clinical data |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/13-...` | ☐ Not started |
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
| 3 | 8 | 4 | Not started |

**Created by:** to be assigned · **Reviewed by:** to be assigned
