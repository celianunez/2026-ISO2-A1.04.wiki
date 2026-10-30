# Iteration 10

<div class="meta"><span class="pill">Elaboration</span><span class="pill">Week W46</span><span class="pill">Iteration 10</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W46 · 2026-11-09 → 2026-11-15 · builds block 2

## Requirements

### HU-01 · Manage my appointments

**As a** patient, **I want** to consult, confirm, request a change of or cancel my appointments, **so that** I can manage my tests without calling the hospital.

- I see the list of my future appointments with test, date, time, room and status.
- I can confirm or cancel an appointment; a cancellation frees the slot in the agenda.
- I can request a date change; the request stays pending for admissions and I see its status.
- I cannot cancel or change past appointments or appointments of other patients.

`5 SP · Block 2 · CU-01, CU-02, CU-03, CU-04 · depends on HU-13, HU-20`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-01 | Consult my appointments | User | Patient |
| CU-02 | Confirm appointment | User | Patient |
| CU-03 | Cancel appointment | User | Patient; Admissions |
| CU-04 | Request appointment change | User | Patient |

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
| Feature branch `feature/10-...` | ☐ Not started |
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
