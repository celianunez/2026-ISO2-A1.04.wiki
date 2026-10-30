# Iteration 20

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W49</span><span class="pill">Iteration 20</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W49 · 2026-11-30 → 2026-12-06 · builds block 3

## Requirements

### HU-15 · Manage waiting lists and priorities

**As** admissions staff, **I want** to manage the waiting list, the priority levels and the slots that are freed, **so that** the most urgent cases are attended first.

- The waiting list is ordered by priority and seniority.
- When a slot is freed, the system proposes the most prioritised compatible request.
- I can change a priority with a recorded justification.

`5 SP · Block 3 · CU-32, CU-33, CU-34 · depends on HU-13, HU-17`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-32 | Manage waiting list | User | Admissions |
| CU-33 | Change the priority of a request | User | Admissions |
| CU-34 | Propose a freed slot | System | Scheduler (timer) |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C8 | Scheduling | Agenda, free slots, booking, change requests, worklists, waiting list |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/20-...` | ☐ Not started |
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
