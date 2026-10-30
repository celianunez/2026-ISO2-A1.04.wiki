# Iteration 16

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W48</span><span class="pill">Iteration 16</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W48 · 2026-11-23 → 2026-11-29 · builds block 3

## Requirements

### HU-24 · Integrate RIS/PACS (DICOM)

**As an** administrator, **I want** to integrate the RIS/PACS through DICOM, **so that** images are retrieved without duplicating them.

- Images are retrieved from the PACS via DICOM.
- The integration has a replaceable adapter and a simulator.
- Integration failures are recorded and do not block the rest of the system.

`5 SP · Block 3 · CU-43`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-43 | Retrieve images from the PACS | System | System |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C11 | Image access | DICOM web viewer access; degrades when the PACS is down |
| C20 | RIS/PACS adapter | DICOM query/retrieve gateway plus simulator |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/16-...` | ☐ Not started |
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
