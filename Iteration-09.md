# Iteration 09

<div class="meta"><span class="pill">Elaboration</span><span class="pill">Week W46</span><span class="pill">Iteration 9</span><span class="pill">3 SP</span><span class="pill">8 h without AI</span></div>

Week W46 · 2026-11-09 → 2026-11-15 · builds block 2

## Requirements

### HU-26 · Reschedule and cancel appointments and resolve change requests

**As** admissions staff, **I want** to reschedule and cancel appointments and resolve the patients' change requests, **so that** the agenda stays up to date.

- Rescheduling or cancelling frees the slot and notifies the patient.
- I can accept or reject the patients' change requests (HU-01) and the patient sees the result.
- Rescheduling follows the same compatibility and non-overlap rules as HU-13.

`3 SP · Block 2 · CU-29, CU-30 · depends on HU-01, HU-13`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-29 | Reschedule appointment | User | Admissions |
| CU-30 | Resolve appointment change request | User | Admissions |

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
| Feature branch `feature/9-...` | ☐ Not started |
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
