# Iteration 03

<div class="meta"><span class="pill">Elaboration</span><span class="pill">Week W45</span><span class="pill">Iteration 3</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W45 · 2026-11-02 → 2026-11-08 · builds block 1

## Requirements

### HU-23 · Manage the catalogue of test types

**As an** administrator, **I want** to maintain the catalogue of tests with their attributes, **so that** physicians and admissions work with correct information.

- I can create, edit and deactivate test types with modality, equipment/room, duration, preparation, contrast and consent, restrictions, priority and follow-up suitability.
- A deactivated test cannot be requested but is kept in the history.
- Mandatory fields are validated.

`5 SP · Block 1 · CU-45 · depends on HU-18`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-45 | Manage the catalogue of test types | User | Administrator |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C5 | Catalogue & guides | Test types with all their attributes and the clinical guides |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/3-...` | ☐ Not started |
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
