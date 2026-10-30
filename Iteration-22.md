# Iteration 22

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W50</span><span class="pill">Iteration 22</span><span class="pill">3 SP</span><span class="pill">8 h without AI</span></div>

Week W50 · 2026-12-07 → 2026-12-13 · builds block 4

## Requirements

### HU-04 · Submit incidents and satisfaction surveys

**As a** patient, **I want** to report incidents and rate the care received, **so that** I contribute to improving the service.

- I can submit an incident with a description and, optionally, link it to an appointment.
- After a completed test I can answer a satisfaction survey once.
- I receive confirmation of the submission and can see the status of my incidents.

`3 SP · Block 4 · CU-09, CU-10 · depends on HU-20`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-09 | Submit incident | User | Patient |
| CU-10 | Answer satisfaction survey | User | Patient |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C12 | Incidents & surveys | Patient incidents and the satisfaction survey |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/22-...` | ☐ Not started |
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
