# Iteration 18

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W48</span><span class="pill">Iteration 18</span><span class="pill">3 SP</span><span class="pill">8 h without AI</span></div>

Week W48 · 2026-11-23 → 2026-11-29 · builds block 3

## Requirements

### HU-08 · Follow the status of my requests and see the agendas

**As a** physician, **I want** to see the status of my requests and the available agendas, **so that** I know when the tests will be performed.

- I see my requests with their status (pending, booked, performed, reported, cancelled).
- I can filter by patient, priority and status.
- I can consult the free slots by test type, without modifying them.

`3 SP · Block 3 · CU-17, CU-18 · depends on HU-06, HU-13`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-17 | Consult the status of my requests | User | Physician |
| CU-18 | Consult available agenda | User | Physician; Admissions |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C7 | Diagnostic requests | Prescription, follow-up series, filters and the request status |
| C8 | Scheduling | Agenda, free slots, booking, change requests, worklists, waiting list |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/18-...` | ☐ Not started |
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
