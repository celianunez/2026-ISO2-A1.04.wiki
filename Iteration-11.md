# Iteration 11

<div class="meta"><span class="pill">Elaboration</span><span class="pill">Week W47</span><span class="pill">Iteration 11</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W47 · 2026-11-16 → 2026-11-22 · builds block 2

## Requirements

### HU-02 · Receive notifications and reminders

**As a** patient, **I want** to receive notices about my appointments, the preparation and the availability of reports, **so that** I attend properly prepared and know when results are ready.

- I receive a reminder before each appointment with the configured lead time.
- When the test requires preparation (fasting, contrast), the notice includes the instructions.
- I receive a notice when a report becomes available.
- If I cancel or reschedule an appointment, the previous reminder is no longer sent.

`5 SP · Block 2 · CU-05, CU-06 · depends on HU-13`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-05 | Send notification | System | Scheduler (timer) |
| CU-06 | Consult notification inbox | User | Patient |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C14 | Notifications | Reminders, preparation, report notices and the patient inbox |
| C16 | Job scheduler | The timer: due reminders and follow-up generation |
| C21 | Messaging adapter | Email/push channel, a stub at first |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/11-...` | ☐ Not started |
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
