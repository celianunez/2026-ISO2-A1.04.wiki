# Iteration 17

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W48</span><span class="pill">Iteration 17</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W48 · 2026-11-23 → 2026-11-29 · builds block 3

## Requirements

### HU-07 · Order periodic follow-up tests

**As a** physician, **I want** to order tests with a recurrence interval, **so that** future booking needs are generated automatically.

- I can only schedule follow-up for tests marked as suitable for it.
- I define the interval and the number of repetitions or the end date.
- The system generates the future requests on the corresponding dates.
- I can suspend or modify the series and the future requests are updated.

`5 SP · Block 3 · CU-14, CU-15, CU-16 · depends on HU-06`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-14 | Prescribe periodic follow-up | User | Physician |
| CU-15 | Manage a follow-up series | User | Physician |
| CU-16 | Generate future requests | System | Scheduler (timer) |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C7 | Diagnostic requests | Prescription, follow-up series, filters and the request status |
| C16 | Job scheduler | The timer: due reminders and follow-up generation |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/17-...` | ☐ Not started |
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
