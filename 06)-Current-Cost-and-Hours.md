# 06) Current Cost and Hours

<div class="meta"><span class="pill">Planned vs. real</span><span class="pill">Updated every iteration</span><span class="pill">Evidence for the delivery</span></div>

This page answers one question: **what has the project cost so far, and how far is it from the
estimate?** The plan is in [03) Budget and Estimation](03%29-Budget-and-Estimation); this page
records reality. Right now no iteration is closed, so the real columns are at zero.

## How the numbers are produced

| Field | Source |
|---|---|
| Estimated hours (no AI) | Story points converted with the table of [03) Budget and Estimation](03%29-Budget-and-Estimation) |
| Estimated hours (AI) | Half of the previous column (factor 0.5) |
| Real hours | Time logged by the owner of the iteration, from the issue and the PR |
| Real cost | Real hours × 37.50 €/h (blended rate, assumption) |
| Status | `Not started` → `In progress` → `In review` → `Done` |

The real hours include analysis, design, implementation, tests and the review of the pull request.
They do **not** include meetings: meeting time is added separately below, as the reference project
did.

## Cost and hours per iteration

| Iteration | Story | Estimated h (no AI) | Estimated h (AI) | Real h | Real cost (€) | Status |
|---|---|---:|---:|---:|---:|---|
| [Iteration 00](Iteration-00) | — | 40 | 24 |  |  |  |
| [Iteration 01](Iteration-01) | HU-17 | 14 | 7 |  |  |  |
| [Iteration 02](Iteration-02) | HU-18 | 14 | 7 |  |  |  |
| [Iteration 03](Iteration-03) | HU-23 | 14 | 7 |  |  |  |
| [Iteration 04](Iteration-04) | HU-20 | 14 | 7 |  |  |  |
| [Iteration 05](Iteration-05) | HU-19 | 14 | 7 |  |  |  |
| [Iteration 06](Iteration-06) | HU-06 | 14 | 7 |  |  |  |
| [Iteration 07](Iteration-07) | HU-12 | 14 | 7 |  |  |  |
| [Iteration 08](Iteration-08) | HU-13 | 14 | 7 |  |  |  |
| [Iteration 09](Iteration-09) | HU-26 | 8 | 4 |  |  |  |
| [Iteration 10](Iteration-10) | HU-01 | 14 | 7 |  |  |  |
| [Iteration 11](Iteration-11) | HU-02 | 14 | 7 |  |  |  |
| [Iteration 12](Iteration-12) | HU-21 | 24 | 12 |  |  |  |
| [Iteration 13](Iteration-13) | HU-10 | 8 | 4 |  |  |  |
| [Iteration 14](Iteration-14) | HU-09 | 14 | 7 |  |  |  |
| [Iteration 15](Iteration-15) | HU-25 | 8 | 4 |  |  |  |
| [Iteration 16](Iteration-16) | HU-24 | 14 | 7 |  |  |  |
| [Iteration 17](Iteration-17) | HU-07 | 14 | 7 |  |  |  |
| [Iteration 18](Iteration-18) | HU-08 | 8 | 4 |  |  |  |
| [Iteration 19](Iteration-19) | HU-14 | 8 | 4 |  |  |  |
| [Iteration 20](Iteration-20) | HU-15 | 14 | 7 |  |  |  |
| [Iteration 21](Iteration-21) | HU-03 | 8 | 4 |  |  |  |
| [Iteration 22](Iteration-22) | HU-04 | 8 | 4 |  |  |  |
| [Iteration 23](Iteration-23) | HU-05 | 4 | 2 |  |  |  |
| [Iteration 24](Iteration-24) | HU-11 | 14 | 7 |  |  |  |
| [Iteration 25](Iteration-25) | HU-16 | 14 | 7 |  |  |  |
| [Iteration 26](Iteration-26) | HU-22 | 14 | 7 |  |  |  |
| [Iteration 27](Iteration-27) | — | 20 | 12 |  |  |  |
| **Total** | | **382** | **197** | **0** | **0.00** | |

## Cumulative summary

| Concept | Planned | Real | Deviation |
|---|---:|---:|---:|
| Hours without AI (stories 1–26) | 322 | 0 | −322 |
| Hours with AI (scenario) | 161 | 0 | −161 |
| Hours of Iteration 0 and 27 | 60 | 0 | −60 |
| **Total hours** | **382** | **0** | **−382** |
| Cost without AI | 14,325.00 € | 0.00 € | −14,325.00 € |
| Cost with AI (scenario) | 7,387.50 € | 0.00 € | −7,387.50 € |
| Meeting hours | – | 0 | – |
| Meeting cost (37.50 €/h) | – | 0.00 € | – |

> The deviation is negative because the work has not started. It becomes meaningful from the first
> closed iteration, and it is reviewed in every retrospective.

## Cost graphs

The reference wiki shows two charts, one per iteration and one cumulative. We produce the same two
figures from the table above once there is data:

1. **Cost per iteration** — estimated vs. real cost of each iteration.
2. **Incremental total cost** — cumulative real cost against the cumulative estimate.

The data comes from the same table, so the chart cannot disagree with the numbers. Charts are
exported as images into `wiki/assets/` and embedded here.

## Meeting cost

| Meeting | Date | Hours | Cost (€) | Minutes |
|---|---|---:|---:|---|
| – | – | 0 | 0.00 | – |

Meetings are recorded when the minutes are written. A meeting of six people for one hour costs
6 h × 37.50 € = 225.00 €, so the minutes should state the real duration.

## Rules

1. The owner of an iteration updates the real hours **before** closing the issue.
2. A number that cannot be justified with an issue or a PR is not entered.
3. If an iteration exceeds its estimate by more than 50 %, the reason is written in the minutes and
   the estimate of similar stories is reviewed.
4. The totals are checked in the weekly review and reported in
   [11) Self-Assessment](11%29-Self-Assessment) at the end of the project.

## Related pages

- [03) Budget and Estimation](03%29-Budget-and-Estimation) — the estimate this page compares against.
- [04) Agenda](04%29-Agenda) — the weeks the hours are spent in.
- [07) Iterations](07%29-Iterations) — the status of every iteration.
