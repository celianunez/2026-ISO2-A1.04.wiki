# Iteration 21

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W49</span><span class="pill">Iteration 21</span><span class="pill">3 SP</span><span class="pill">8 h without AI</span></div>

Week W49 · 2026-11-30 → 2026-12-06 · builds block 3

## Requirements

### HU-03 · Consult my test history

**As a** patient, **I want** to consult the diagnostic tests performed on me, **so that** I have access to my history.

- I see my performed tests ordered by date, with test type and report status.
- I can open the report when it is available.
- I only access my own data; every access is recorded for audit.

`3 SP · Block 3 · CU-07, CU-08 · depends on HU-09, HU-20`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-07 | Consult test history | User | Patient |
| CU-08 | Consult the report of a test | User | Patient; Physician |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C10 | Diagnostic reports | Draft, review and sign with versioning; patient history |
| C15 | Audit | Append-only audit of every access to clinical data |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/21-...` | ☐ Not started |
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
