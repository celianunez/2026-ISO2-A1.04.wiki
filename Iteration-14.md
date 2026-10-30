# Iteration 14

<div class="meta"><span class="pill">Construction</span><span class="pill">Week W47</span><span class="pill">Iteration 14</span><span class="pill">5 SP</span><span class="pill">14 h without AI</span></div>

Week W47 · 2026-11-16 → 2026-11-22 · builds block 3

## Requirements

### HU-09 · Write, review and sign diagnostic reports

**As a** physician, **I want** to write, edit, review and sign the report of a test, **so that** I issue the diagnosis of my patients.

- I save drafts, edit and sign the report; once signed it is versioned and never overwritten.
- I only access reports of my assigned patients.
- Signing triggers the notice to the patient (HU-02).

`5 SP · Block 3 · CU-19, CU-20 · depends on HU-06, HU-10`

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

| Use case | Name | Type | Primary actor |
|---|---|---|---|
| CU-19 | Write report | User | Physician |
| CU-20 | Review and sign report | User | Physician |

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
| Feature branch `feature/14-...` | ☐ Not started |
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
