# 06) Current Cost and Hours

<div class="meta"><span class="pill">Planned vs. real</span><span class="pill">Updated every iteration</span><span class="pill">Evidence for the delivery</span></div>

This page answers one question: **what has the project cost so far, and how far is it from the
estimate?** The plan is in [03) Budget and Estimation](03%29-Budget-and-Estimation); this page
records reality. Iterations 0–5 are closed up to CFG-05 `0.6.0`; the real hours have not been logged yet, so the real columns are still at zero. CU-22 is the exception: its 7 h are already logged in its issues ([#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262), [#263](https://github.com/celianunez/2026-ISO2-A1.04/issues/263) and [#264](https://github.com/celianunez/2026-ISO2-A1.04/issues/264)). CU-04 is the other one: its 4 h are logged in its issues ([#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250), [#251](https://github.com/celianunez/2026-ISO2-A1.04/issues/251) and [#252](https://github.com/celianunez/2026-ISO2-A1.04/issues/252)), 2,5 h for the server part and 1,5 h for the client part. Iteration 7 is the third one with hours logged in its issues: 1 h with AI for the tests of the RC coverage gate ([#304](https://github.com/celianunez/2026-ISO2-A1.04/issues/304), estimate 2 h without AI) and 1,5 h with AI for the regression of the 26 use cases ([#295](https://github.com/celianunez/2026-ISO2-A1.04/issues/295), estimate 2,5 h without AI); the fix of CU-17 is logged by its owner in [#294](https://github.com/celianunez/2026-ISO2-A1.04/issues/294). The row of Iteration 6 is completed by the owner of the iteration when it closes.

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

| Iteration | Stories | Estimated h (no AI) | Estimated h (AI) | Real h | Real cost (€) | Status |
|---|---|---:|---:|---:|---:|---|
| [Iteration 0](Iteration-00) | — (skeleton, CI, configuration test) | 40 | 24 |  |  |  |
| [Iteration 1](Iteration-01) | HU-18, HU-20, HU-19, HU-17, HU-23 | 70 | 35 |  |  |  |
| [Iteration 2](Iteration-02) | HU-21, HU-12, HU-06 | 52 | 26 |  |  |  |
| [Iteration 3](Iteration-03) | HU-13, HU-01, HU-26, HU-02 | 50 | 25 |  |  |  |
| [Iteration 4](Iteration-04) | HU-10, HU-09, HU-24, HU-25 | 44 | 22 |  |  |  |
| [Iteration 5](Iteration-05) | HU-07, HU-08, HU-14, HU-15, HU-03 | 52 | 26 |  |  |  |
| [Iteration 6](Iteration-06) | HU-04, HU-05, HU-11, HU-16, HU-22 | 54 | 27 |  |  |  |
| [Iteration 7](Iteration-07) | — (integration, packaging, delivery) | 20 | 12 |  |  |  |
| **Total** | | **382** | **197** | **0** | **0.00** | |

## Cumulative summary

| Concept | Planned | Real | Deviation |
|---|---:|---:|---:|
| Hours without AI (stories, It 1–6) | 322 | 0 | −322 |
| Hours with AI (scenario) | 161 | 0 | −161 |
| Hours of Iterations 0 and 7 | 60 | 0 | −60 |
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
