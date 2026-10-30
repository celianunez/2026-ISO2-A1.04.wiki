# Iteration 24

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W50</span><span class="pill">Iteration 24</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W50 · 2026-12-07 → 2026-12-13 · builds block 4

## Requirements

### HU-11 · Consult operational metrics of my requests

**As a** physician, **I want** to see waiting times, resource use and follow-up compliance, **so that** I can evaluate how my requests are served.

- I see the average waiting time between request and performance, by priority.
- I see the use of technical resources for my tests.
- I see the percentage of follow-ups performed on time.
- Data is limited to my own requests and can be filtered by period.

`5 SP · Block 4 · CU-24 · depends on HU-06, HU-10`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-24 | Consult physician operational metrics | User | Physician |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C13 | Metrics & statistics | One shared metrics engine: physician, operational and global |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/24-...` | ☐ Not started |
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
