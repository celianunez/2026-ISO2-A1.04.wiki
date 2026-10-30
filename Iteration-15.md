# Iteration 15

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W48</span><span class="pill">Iteration 15</span><span class="pill">3 SP</span><span class="pill">8 h without AI</span></div>

Week W48 · 2026-11-23 → 2026-11-29 · builds block 3

## Requirements

### HU-25 · View DICOM images from the report

**As a** physician, **I want** to open the images of the test in a web DICOM viewer from the report, **so that** I can support the diagnosis.

- I open the viewer from the report with the images of the test.
- I only access images of my assigned patients and every access is audited.
- If the PACS is unavailable I see a clear message and can keep writing the report.

`3 SP · Block 3 · CU-21 · depends on HU-09, HU-24`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-21 | View the images of the test | User | Physician |

The use cases follow the template of [02) Use Cases](02%29-Use-Cases) and every access to
clinical data includes CU-38 (audit).

## Design

| Component | Name | Responsibility in this iteration |
|---|---|---|
| C1 | UI client | Screens for each role. No business logic |
| C2 | API / controllers | Entry point, validation, permissions checked on the server |
| C17 | Persistence | Repository implementations (JPA/JDBC) |
| C11 | Image access | DICOM web viewer access; degrades when the PACS is down |
| C15 | Audit | Append-only audit of every access to clinical data |

Interfaces and contracts are fixed before implementation; changes need a decision in
`DECISIONS.md` and a pull request.

## Implementation

| Item | State |
|---|---|
| Feature branch `feature/15-...` | ☐ Not started |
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
