# 03) Budget and Estimation

<div class="meta"><span class="pill">116 SP</span><span class="pill">322 h without AI</span><span class="pill">161 h with AI</span><span class="pill">8 iterations</span></div>

The estimate comes from `historias_de_usuario_SESCAM_v2.xlsx` (sheet *Parámetros*) and is kept in
sync with the iteration plan of [07) Iterations](07%29-Iterations) and `docs/plans/project-plan.md` §5–§7.
If an iteration changes, the hours and the cost change with it.

## Design decisions

We follow the recommendations given in the course:

- Each functional requirement maps to **exactly one use case** (1:1).
- Each use case is realised in **one and only one iteration** (1:1), but server and
  infrastructure work may share an iteration with its use case because they are complementary.
- One user story = one functional requirement, delivered in exactly one iteration. An iteration
  delivers a **block** of stories in one week, so the plan has **8 iterations** (D-21; why in
  `project-plan.md` §5.2). Three stories were split from an original one and keep the same total
  effort (see [01) Requirements](01%29-Requirements)).
- Iteration 0 (inception) and Iteration 7 (transition) are estimated separately, because they
  deliver no functional requirement.

## Iterations per phase

| Phase | Iterations | Content |
|---|---|---|
| Inception | 0 | Skeleton, CI, workflow and configuration test |
| Elaboration | 1–3 | Cross-cutting base and booking core (blocks 1, 2a, 2b) · alpha 1 and alpha 2 |
| Construction | 4–6 | Execution, reports, follow-up and exploitation (blocks 3a, 3b, 4) · beta |
| Transition | 7 | Integration, packaging, documentation and final review · release candidate and final |

## Positions and salary

Proposed rates, **to be confirmed in `DECISIONS.md`**. They are course-scale assumptions, not
market salaries.

| Role | Who | Price/hour (€) |
|---|---|---:|
| Requirements manager / coordinator | 1 member | 40.00 |
| Analyst | 2 members | 50.00 |
| Designer | 2 members | 45.00 |
| Programmer | 3 members | 30.00 |
| Tester | 2 members | 20.00 |

Because the team is small, everyone plays several roles. The budget uses a **blended rate of
37.50 €/h**, obtained from an assumed distribution of 30 % analysis, 20 % design, 35 %
implementation and 15 % testing. The distribution is an assumption; the rate is the only number
that needs changing if the team decides otherwise.

## Estimation model

| Story points | Hours without AI | Hours with AI |
|---:|---:|---:|
| 2 | 4 | 2 |
| 3 | 8 | 4 |
| 5 | 14 | 7 |
| 8 | 24 | 12 |
| 13 | 40 | 20 |

The AI factor is **0.5**: the estimated human time is halved. It is an **initial assumption, not a
measurement**. Once two iterations have real data, the factor is replaced by the team's measured
velocity in [06) Current Cost and Hours](06%29-Current-Cost-and-Hours).

## Estimated cost of the project

| Phase | Iterations | Stories | SP | Hours without AI | Hours with AI | Cost without AI (€) | Cost with AI (€) |
|---|---|---:|---:|---:|---:|---:|---:|
| Inception | Iteration 0 | 0 | 0 | 40 | 24 | 1,500.00 | 900.00 |
| Elaboration | Iterations 1–3 | 12 | 61 | 172 | 86 | 6,450.00 | 3,225.00 |
| Construction | Iterations 4–6 | 14 | 55 | 150 | 75 | 5,625.00 | 2,812.50 |
| Transition | Iteration 7 | 0 | 0 | 20 | 12 | 750.00 | 450.00 |
| **Total** | **0–7** | **26** | **116** | **382** | **197** | **14,325.00** | **7,387.50** |

> Meetings, coordination and the 10 % contingency are **not** included in the table. The reference
> project added meeting costs afterwards; we do the same in [06) Current Cost and Hours](06%29-Current-Cost-and-Hours)
> once the first minutes exist.

## How to read the numbers

- **Story points** measure relative size, not time. The hours are the team's conversion table.
- **Without AI** is the budget baseline and the number used for planning.
- **With AI** is a scenario, not a promise. It is shown separately so a bad estimate cannot hide
  behind the factor of 0.5.
- **Iterations 0 and 7** add 60 hours without AI (40 + 20) and 36 hours with AI (24 + 12). They are
  included in the phase table because they are real work, even if they carry no story points.

## Documentation

The source spreadsheet (`historias_de_usuario_SESCAM_v2.xlsx`) stays in the repository. This page
is the readable summary; the spreadsheet is the calculation.

## Related pages

- [01) Requirements](01%29-Requirements) — the 26 stories and their story points.
- [04) Agenda](04%29-Agenda) — when each phase happens.
- [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) — planned vs. real.
- [07) Iterations](07%29-Iterations) — the iteration-by-iteration breakdown.
