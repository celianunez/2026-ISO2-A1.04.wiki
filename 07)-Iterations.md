# 07) Iterations

<div class="meta"><span class="pill">28 iterations</span><span class="pill">4 phases</span><span class="pill">26 user stories</span><span class="pill">1 HU = 1 CU = 1 iteration</span></div>

Every iteration delivers **one functional requirement** through its use cases, with analysis,
design, implementation and tests. Iteration 0 builds the skeleton and proves the workflow;
Iteration 27 integrates and packages the final delivery. Each iteration has its own page with the
same structure: requirements, analysis, design, implementation, Definition of Done and effort.

## Phase map

| Phase | Iterations | Focus | Exit criterion |
|---|---|---|---|
| Inception | 0 | Skeleton, CI, workflow, configuration test | CI green and branch protection proved |
| Elaboration (alpha) | 1–12 | Cross-cutting base and booking core (blocks 1–2) | Contracts frozen, first full path works |
| Construction (beta) | 13–26 | Execution, reports, images and exploitation (blocks 3–4) | Initial operational capability |
| Transition | 27 | Integration, packaging, documentation | Tagged delivery on 15 Dec 2026 |

## Iteration index

| Iteration | Phase | Week | User story | Use cases | SP | Hours | Status |
|---|---|---|---|---|---:|---:|---|
| [Iteration 00](Iteration-00) | Inception | W44 | — | — | — | 40 | Not started |
| [Iteration 01](Iteration-01) | Elaboration | W45 | [HU-17](01%29-Requirements) | CU-36 | 5 | 14 | Not started |
| [Iteration 02](Iteration-02) | Elaboration | W45 | [HU-18](01%29-Requirements) | CU-37 | 5 | 14 | Not started |
| [Iteration 03](Iteration-03) | Elaboration | W45 | [HU-23](01%29-Requirements) | CU-45 | 5 | 14 | Not started |
| [Iteration 04](Iteration-04) | Elaboration | W45 | [HU-20](01%29-Requirements) | CU-40 | 5 | 14 | Not started |
| [Iteration 05](Iteration-05) | Elaboration | W45 | [HU-19](01%29-Requirements) | CU-38, CU-39 | 5 | 14 | Not started |
| [Iteration 06](Iteration-06) | Elaboration | W46 | [HU-06](01%29-Requirements) | CU-13 | 5 | 14 | Not started |
| [Iteration 07](Iteration-07) | Elaboration | W46 | [HU-12](01%29-Requirements) | CU-25, CU-26, CU-27 | 5 | 14 | Not started |
| [Iteration 08](Iteration-08) | Elaboration | W46 | [HU-13](01%29-Requirements) | CU-28 | 5 | 14 | Not started |
| [Iteration 09](Iteration-09) | Elaboration | W46 | [HU-26](01%29-Requirements) | CU-29, CU-30 | 3 | 8 | Not started |
| [Iteration 10](Iteration-10) | Elaboration | W46 | [HU-01](01%29-Requirements) | CU-01, CU-02, CU-03, CU-04 | 5 | 14 | Not started |
| [Iteration 11](Iteration-11) | Elaboration | W47 | [HU-02](01%29-Requirements) | CU-05, CU-06 | 5 | 14 | Not started |
| [Iteration 12](Iteration-12) | Elaboration | W47 | [HU-21](01%29-Requirements) | CU-41, CU-42 | 8 | 24 | Not started |
| [Iteration 13](Iteration-13) | Construction | W47 | [HU-10](01%29-Requirements) | CU-22, CU-23 | 3 | 8 | Not started |
| [Iteration 14](Iteration-14) | Construction | W47 | [HU-09](01%29-Requirements) | CU-19, CU-20 | 5 | 14 | Not started |
| [Iteration 15](Iteration-15) | Construction | W48 | [HU-25](01%29-Requirements) | CU-21 | 3 | 8 | Not started |
| [Iteration 16](Iteration-16) | Construction | W48 | [HU-24](01%29-Requirements) | CU-43 | 5 | 14 | Not started |
| [Iteration 17](Iteration-17) | Construction | W48 | [HU-07](01%29-Requirements) | CU-14, CU-15, CU-16 | 5 | 14 | Not started |
| [Iteration 18](Iteration-18) | Construction | W48 | [HU-08](01%29-Requirements) | CU-17, CU-18 | 3 | 8 | Not started |
| [Iteration 19](Iteration-19) | Construction | W48 | [HU-14](01%29-Requirements) | CU-31 | 3 | 8 | Not started |
| [Iteration 20](Iteration-20) | Construction | W49 | [HU-15](01%29-Requirements) | CU-32, CU-33, CU-34 | 5 | 14 | Not started |
| [Iteration 21](Iteration-21) | Construction | W49 | [HU-03](01%29-Requirements) | CU-07, CU-08 | 3 | 8 | Not started |
| [Iteration 22](Iteration-22) | Construction | W50 | [HU-04](01%29-Requirements) | CU-09, CU-10 | 3 | 8 | Not started |
| [Iteration 23](Iteration-23) | Construction | W50 | [HU-05](01%29-Requirements) | CU-11, CU-12 | 2 | 4 | Not started |
| [Iteration 24](Iteration-24) | Construction | W50 | [HU-11](01%29-Requirements) | CU-24 | 5 | 14 | Not started |
| [Iteration 25](Iteration-25) | Construction | W50 | [HU-16](01%29-Requirements) | CU-35 | 5 | 14 | Not started |
| [Iteration 26](Iteration-26) | Construction | W50 | [HU-22](01%29-Requirements) | CU-44 | 5 | 14 | Not started |
| [Iteration 27](Iteration-27) | Transition | W51 | — | — | — | 20 | Not started |
| **Total** | | | **26 stories** | | **116** | **382** | |


Legend: *Not started* → *In progress* → *In review* → *Done*. The table is generated from
`data/plan.mjs`, so it cannot disagree with the pages or with the budget.

## What every iteration page contains

| Section | Content |
|---|---|
| Requirements | The user story, its acceptance criteria and its story points |
| Analysis | The use cases of the story, with type and primary actor |
| Design | Components and interfaces touched, from [Architecture](Architecture) |
| Implementation | Branch, contract, tests, CI and review checklist |
| Effort and status | SP, hours without/with AI, status and owners |

## Definition of Done of an iteration

- ☐ The main flow and every documented alternative flow and exception have a test.
- ☐ `mvn -B verify` is green locally and in CI.
- ☐ Permissions are checked on the server, not only in the UI.
- ☐ The pull request is reviewed by another member; the author does not merge it.
- ☐ `CHANGELOG.md` and `DECISIONS.md` are updated when the change affects them.
- ☐ The issue is closed (`Closes #…`) and the board shows it in Done.
- ☐ The real hours are written in [06) Current Cost and Hours](06%29-Current-Cost-and-Hours).

## How to start an iteration

1. Pick the next iteration from the index; read its page and its user story.
2. Refine the acceptance criteria into test cases (see [12) Testing](12%29-Testing)).
3. Create the issue and the branch `feature/<iteration>-<short-name>` from `develop`.
4. Fix the interface and contract before implementing (see [Development Workflow](Development-Workflow)).
5. Implement, test, open the PR and ask for a review.
6. Update the iteration page: status, real hours and links to the PR.

## Related pages

- [01) Requirements](01%29-Requirements) — the full specification of every story.
- [02) Use Cases](02%29-Use-Cases) — the use cases delivered by each iteration.
- [03) Budget and Estimation](03%29-Budget-and-Estimation) — hours and cost.
- [04) Agenda](04%29-Agenda) — which week each iteration runs in.
- [12) Testing](12%29-Testing) — the test cases of each iteration.
