# 04) Agenda

<div class="meta"><span class="pill">30 Oct → 15 Dec 2026</span><span class="pill">8 working weeks</span><span class="pill">28 iterations</span></div>

The agenda is the calendar view of the plan: which phase is running, which iterations are open
and what has to be delivered each week. The detailed iteration list is in
[07) Iterations](07%29-Iterations); the money is in [03) Budget and Estimation](03%29-Budget-and-Estimation).

## Calendar

| Week | Dates | Phase | Iterations | Milestones and deliverables | Owner |
|---|---|---|---|---|---|
| W44 | 26 Oct – 1 Nov | Inception | 0 | Requirements v2, architecture draft, repository audit, wiki | Coordinator |
| W45 | 2 – 8 Nov | Elaboration | 1–5 | Iteration 0 done: parent POM, CI, configuration test, branch protection | Coordinator + analysts |
| W46 | 9 – 15 Nov | Elaboration | 6–10 | **Theory report — 13 Nov**; blocks 1 and part of 2 working | All |
| W47 | 16 – 22 Nov | Elaboration | 11–14 | Elaboration baseline: contracts, security design, first reports | Analysts + designers |
| W48 | 23 – 29 Nov | Construction | 15–19 | Execution, reports and images end to end | Programmers |
| W49 | 30 Nov – 6 Dec | Construction | 20–23 | Worklists, waiting list, patient history, incidents | Programmers |
| W50 | 7 – 13 Dec | Construction | 24–26 | Metrics, operational reports, global statistics | Programmers + testers |
| W51 | 14 – 20 Dec | Transition | 27 | **Practical delivery — 15 Dec**: integrated tagged build, wiki, self-assessment | All |

> The table is the agenda we commit to. If a week slips, the change is recorded in the minutes and
> the agenda is updated in the same pull request — never silently.

## Iteration load per week

| Week | Iterations | Stories | Hours without AI |
|---|---|---:|---:|
| W44 | 0 | – | 40 |
| W45 | 1–5 | 5 | 70 |
| W46 | 6–10 | 5 | 64 |
| W47 | 11–14 | 4 | 60 |
| W48 | 15–19 | 5 | 52 |
| W49 | 20–23 | 4 | 22 |
| W50 | 24–26 | 3 | 54 |
| W51 | 27 | – | 20 |
| **Total** | **0–27** | **26** | **382** |

The weekly load is deliberately uneven: W46 contains the theory report and W51 contains the
delivery, so those weeks carry less implementation. The total (382 h) is the 322 h of the stories
plus 40 h of inception and 20 h of transition.

## Milestones

| Milestone | Date | Definition of done |
|---|---|---|
| Requirements and use cases agreed | 30 Oct 2026 | 26 HU and 45 CU reviewed, no open blocking question |
| Theory report | **13 Nov 2026** | Report submitted on Moodle, decisions recorded |
| Iteration 0 | End of W45 | CI green, branch protection proved with a negative test |
| Elaboration baseline (alpha) | End of W47 | Contracts frozen, security design reviewed |
| Initial operational capability | End of W50 | One full path works end to end |
| Final delivery (beta) | **15 Dec 2026** | Tagged build, wiki complete, self-assessment written |

## Meeting cadence

| Meeting | When | Output |
|---|---|---|
| Weekly planning | Monday, 30 min | Iteration scope, owners, blockers |
| Review and retrospective | Friday, 30 min | Demo, metrics, decisions, updated agenda |
| Ad-hoc architecture review | When an interface changes | Decision record in `DECISIONS.md` |

Every meeting produces minutes in [05) Meetings](05%29-Meetings) and at least one issue when a
decision is taken. The chain is **meeting → decision → issue → board → branch → PR → merge**.

## Standing agenda of a planning meeting

1. Review the previous week: iterations closed, tests, defects, real hours.
2. Confirm the iterations of the week and who owns each one.
3. Identify blockers and decisions needed; assign an owner and a date.
4. Update the agenda and the board before leaving the meeting.

## Related pages

- [03) Budget and Estimation](03%29-Budget-and-Estimation) — hours and cost per phase.
- [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) — what the calendar is really costing.
- [07) Iterations](07%29-Iterations) — the iteration pages.
- [05) Meetings](05%29-Meetings) — minutes and decisions.
