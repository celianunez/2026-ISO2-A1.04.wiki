# 06) Current Cost and Hours

<div class="meta"><span class="pill">Planned vs. real</span><span class="pill">Updated every iteration</span><span class="pill">Evidence for the delivery</span></div>

This page answers one question: **what has the project cost so far, and how far is it from the
estimate?** The plan is in [03) Budget and Estimation](03%29-Budget-and-Estimation); this page
records reality as far as it can be measured.

The members did not log their hours during the iterations (see [11) Self-Assessment](11%29-Self-Assessment)).
This page therefore shows two kinds of figures, always labelled:

- **Reported real hours**: time that each member reported for their own work, in the *Real* row of
  the issue or in [#301](https://github.com/celianunez/2026-ISO2-A1.04/issues/301): **414.83 h** from 5
  members (table below). Celia and David reported every iteration (partly as retrospective estimates
  of their own); Carlos also reported every iteration. Alejandro and Pablo reported some issues; George and Orhan reported none.
- **Activity-based estimate**: hours reconstructed from the GitHub activity of every member
  (method below). It is an estimate, not a timesheet; it covers the work that was not reported and
  is the basis of the cost.

## How the numbers are produced

| Field | Source |
|---|---|
| Estimated hours (no AI) | Story points converted with the table of [03) Budget and Estimation](03%29-Budget-and-Estimation) |
| Estimated hours (AI) | Half of the previous column (factor 0.5) |
| Reported real hours | Time reported by the member in the issue or in #301 |
| Activity-based hours (estimate) | GitHub activity of each member, grouped in work sessions (method below) |
| Cost | Activity-based hours × 37.50 €/h (blended rate, assumption) |
| Status | `Not started` → `In progress` → `In review` → `Done` |

The real hours include analysis, design, implementation, tests and the review of the pull request.
They do **not** include meetings: meeting time is added separately below, as the reference project
did.

## Cost and hours per iteration

| Iteration | Stories | Estimated h (no AI) | Estimated h (AI) | Reported real h | Activity-based h (estimate) | Cost (€) | Status |
|---|---|---:|---:|---:|---:|---:|---|
| [Iteration 0](Iteration-00) | — (skeleton, CI, configuration test) | 40 | 24 | 43.5 | 23.5 | 881.25 | Done |
| [Iteration 1](Iteration-01) | HU-18, HU-20, HU-19, HU-17, HU-23 | 70 | 35 | 60 | 58.6 | 2,197.50 | Done |
| [Iteration 2](Iteration-02) | HU-21, HU-12, HU-06 | 52 | 26 | 61.5 | 54.8 | 2,055.00 | Done |
| [Iteration 3](Iteration-03) | HU-13, HU-01, HU-26, HU-02 | 50 | 25 | 52.5 | 35.7 | 1,338.75 | Done |
| [Iteration 4](Iteration-04) | HU-10, HU-09, HU-24, HU-25 | 44 | 22 | 35 | 28.0 | 1,050.00 | Done |
| [Iteration 5](Iteration-05) | HU-07, HU-08, HU-14, HU-15, HU-03 | 52 | 26 | 53.5 | 77.3 | 2,898.75 | Done |
| [Iteration 6](Iteration-06) | HU-04, HU-05, HU-11, HU-16, HU-22 | 54 | 27 | 71 | 61.6 | 2,310.00 | Done |
| [Iteration 7](Iteration-07) | — (integration, packaging, delivery) | 20 | 12 | 37.83 | 21.3 | 798.75 | Done (`v1.0.0`, 15/12; activity counted to 14/12, 23:00) |
| **Total** | | **382** | **197** | **414.83** | **360.8** | **13,530.00** | |

Each iteration ends when its configuration tag was created (`cfg-iter00` 24/11 … `cfg-iter06` 14/12);
work before 24/11 (plans, requirements, configuration test) is counted in Iteration 0.

## Activity-based estimate per member

| Member | It 0 | It 1 | It 2 | It 3 | It 4 | It 5 | It 6 | It 7 | **Total** | Commits | Co-authored | Reviews | Comments | Wiki commits |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Alejandro | 1.0 | 1.8 | 6.0 | 2.3 | 5.6 | 10.8 | 4.9 | 0.5 | **32.9** | 75 | 12 | 0 | 9 | 6 |
| Carlos | 3.8 | 17.8 | 13.8 | 8.3 | 5.3 | 24.8 | 13.2 | 6.5 | **93.5** | 181 | 18 | 90 | 58 | 17 |
| Celia | 4.2 | 8.4 | 5.1 | 8.9 | 0.5 | 8.2 | 6.3 | 3.8 | **45.4** | 115 | 2 | 11 | 7 | 34 |
| David | 10.2 | 16.8 | 16.6 | 13.2 | 8.1 | 14.7 | 14.2 | 5.4 | **99.2** | 222 | 42 | 101 | 174 | 105 |
| George | 0.5 | 2.6 | 0.0 | 0.0 | 0.0 | 4.1 | 6.1 | 0.0 | **13.3** | 2 | 32 | 1 | 0 | 0 |
| Orhan | 0.0 | 1.0 | 1.4 | 0.0 | 0.0 | 3.2 | 1.0 | 0.0 | **6.6** | 0 | 13 | 0 | 0 | 0 |
| Pablo | 3.9 | 10.3 | 11.9 | 3.0 | 8.4 | 11.5 | 15.8 | 5.1 | **69.9** | 118 | 16 | 56 | 49 | 30 |
| **Total** | 23.5 | 58.6 | 54.8 | 35.7 | 28.0 | 77.3 | 61.6 | 21.3 | **360.8** | | | | | |

## Reported real hours per member

| Member | It 0 | It 1 | It 2 | It 3 | It 4 | It 5 | It 6 | It 7 | **Total** | Source | Coverage |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| Alejandro | – | – | 3.5 | – | – | – | – | – | **3.5** | [#65](https://github.com/celianunez/2026-ISO2-A1.04/issues/65), [#101](https://github.com/celianunez/2026-ISO2-A1.04/issues/101) | Partial |
| Carlos | 20 | 17.5 | 13 | 10 | 15 | 20 | 25 | 2 | **122.5** | [#26](https://github.com/celianunez/2026-ISO2-A1.04/issues/26), [#69](https://github.com/celianunez/2026-ISO2-A1.04/issues/69), [#134](https://github.com/celianunez/2026-ISO2-A1.04/issues/134), [#301](https://github.com/celianunez/2026-ISO2-A1.04/issues/301) | Complete |
| Celia | 5 | 8 | 6 | 15 | 4 | 9 | 11 | 2.83 | **60.83** | [#301](https://github.com/celianunez/2026-ISO2-A1.04/issues/301) (every iteration; It 0–2, It 4 and part of It 3 are her own retrospective estimates) | Complete |
| David | 18.5 | 27.5 | 27 | 22.5 | 16 | 24.5 | 24 | 32 | **192** | [#301](https://github.com/celianunez/2026-ISO2-A1.04/issues/301) (every iteration, his own retrospective estimate; It 7 includes the 2.4 h of [#302](https://github.com/celianunez/2026-ISO2-A1.04/issues/302)) | Complete |
| George | – | – | – | – | – | – | – | – | **–** | – | Not reported |
| Orhan | – | – | – | – | – | – | – | – | **–** | – | Not reported |
| Pablo | – | 7 | 12 | 5 | – | – | 11 | 1 | **36** | [#35](https://github.com/celianunez/2026-ISO2-A1.04/issues/35), [#66](https://github.com/celianunez/2026-ISO2-A1.04/issues/66), [#142](https://github.com/celianunez/2026-ISO2-A1.04/issues/142), [#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250), [#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262), [#304](https://github.com/celianunez/2026-ISO2-A1.04/issues/304) | Partial |
| **Total** | 43.5 | 60 | 61.5 | 52.5 | 35 | 53.5 | 71 | 37.83 | **414.83** | | |

A use case is counted once, for the member who reported it: CU-04 ([#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250)) and CU-22 ([#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262)) were done and reported by Pablo, with George and Orhan as co-authors. The reported hours are a lower bound of the real effort: the work that nobody reported is only visible in the activity-based estimate above.

**Method.** Events of each member: commits authored under their own account (every commit of the 181
pull requests and of the local history of the code repository), commits to the wiki, pull request
reviews, comments on issues and pull requests, and every commit that names them in a
`Co-authored-by` trailer (113 commits; the AI agents named as co-authors are not counted). The
events of a member are grouped into work sessions (a gap of more than 2 h starts a new one); a
session counts from its first to its last event plus 0.5 h for the work before the first event.
A co-authored commit counts once for each person it names, at the time of the commit.

**Limits.** The estimate misses work that leaves no trace on GitHub (reading, manual tests, work in
documents outside the repository, the team chat) and so it is a lower bound for most members. The
time of the AI agents is counted for the member who committed their work. Meetings are not included.

## Cumulative summary

| Concept | Planned | Reported real | Activity-based (estimate) | Deviation of the estimate |
|---|---:|---:|---:|---:|
| Hours without AI (stories, It 1–6) | 322 | 333.5 | 316.0 | −6.0 |
| Hours with AI (stories, It 1–6, scenario) | 161 | 333.5 | 316.0 | +155.0 |
| Hours of Iterations 0 and 7 | 60 (36 with AI) | 81.33 | 44.8 | −15.2 (+8.8 with AI) |
| **Total hours** | **382** (197 with AI) | **414.83** | **360.8** | **−21.2** (+163.8 with AI) |
| Cost without AI | 14,325.00 € | 15,556.13 € | 13,530.00 € | −795.00 € |
| Cost with AI (scenario) | 7,387.50 € | 15,556.13 € | 13,530.00 € | +6,142.50 € |
| Meeting hours | – | not reported | – | – |
| Meeting cost (37.50 €/h) | – | – | – | – |

> The activity-based total is 6 % below the estimate without AI and 83 % above the estimate with AI
> (factor 0.5). The reported real hours point the same way: in the 17 issues with a real figure and an
> estimate, the real time is 0.70 of the estimate without AI, not 0.50
> ([11) Self-Assessment](11%29-Self-Assessment), section 5).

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
