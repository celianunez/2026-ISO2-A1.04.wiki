# 04) Agenda

<div class="meta"><span class="pill">30 Oct → 15 Dec 2026</span><span class="pill">Re-planned 24/11 (D-25)</span><span class="pill">8 iterations</span></div>

The agenda is the calendar view of the plan: which phase is running, which iterations are open
and what has to be delivered each week. The detailed iteration list is in
[07) Iterations](07%29-Iterations); the money is in [03) Budget and Estimation](03%29-Budget-and-Estimation).

## Calendar

**Re-planned on 24/11/2026 (D-25, proposed).** No product code existed on 24/11, while the first
version of this agenda had iterations 1–3 finished. The blocks and their order do not change; the
iterations last 2–3 days and the seven members work in parallel. The reasons and the recovery plan are
in the post-mortem of [10) Project History](10%29-Project-History). The first version is kept below
for traceability.

| Dates | Phase | Iteration | Milestones and deliverables | Configuration · label | Owner |
|---|---|---|---|---|---|
| 26 Oct – 10 Nov | Inception | 0 | Requirements v2, architecture draft, wiki, skeleton, CI, configuration test | CFG-00 · `v0.1.0` (functional baseline) ✅ | Coordinator |
| 13 Nov | – | – | **Theory report** (project, SCM and SQA plans v1.0) ✅ | – | All |
| 24 – 25 Nov | Elaboration | Foundation | Build baseline (#38), contracts of It 1 (#39), client shell (#40), re-plan (#41), agent descriptors (#42) | – | Pablo, Alejandro, Orhan, David |
| 25 – 28 Nov | Elaboration | 1 · Block 1 | Roles, SSO, audit, configuration, catalogue; `radio-app` created | CFG-01 · `0.2.0` (internal) | All |
| 29 Nov – 1 Dec | Elaboration | 2 · Block 2a | HCE, patients, prescription | CFG-02 · `v0.3.0-alpha.1` **Alpha 1** | All |
| 2 – 4 Dec | Elaboration | 3 · Block 2b | Booking, self-service, reschedule/cancel, notifications | CFG-03 · `v0.4.0-alpha.2` **Alpha 2** (architecture baseline) | All |
| 5 – 7 Dec | Construction | 4 · Block 3a | Execution, reports and images end to end | CFG-04 · `0.5.0` (internal) | All |
| 8 – 9 Dec | Construction | 5 · Block 3b | Follow-ups, request status, worklists, waiting list, patient history | CFG-05 · `0.6.0` (internal) | All |
| 10 – 12 Dec | Construction | 6 · Block 4 | Incidents and surveys, guides, metrics, operational reports, global statistics | CFG-06 · `v0.7.0-beta.1` **Beta** | All |
| 13 – 15 Dec | Transition | 7 | Regression, restore rehearsal, user guide; RC 14 Dec; **practical delivery — 15 Dec** | CFG-07 · `v1.0.0-rc.1` → `v1.0.0` **Final** | All |

Every iteration ends with a code freeze at 12:00 of its last day, the quality gate (George) and the
configuration tag (David). Who does what in each iteration: `project-plan.md` §5.4.

### First version (v1.0, 13/11/2026), kept for traceability

| Week | Dates | Phase | Iteration | Milestones and deliverables | Configuration · label | Owner |
|---|---|---|---|---|---|---|
| W44 | 26 Oct – 1 Nov | Inception | 0 | Requirements v2, architecture draft, repository audit, wiki, skeleton, CI, configuration test | CFG-00 · `v0.1.0` (functional baseline) | Coordinator |
| W45 | 2 – 8 Nov | Elaboration | 1 · Block 1 | Roles, SSO, audit, configuration, catalogue; `radio-app` created | CFG-01 · `0.2.0` (internal) | Coordinator + analysts |
| W46 | 9 – 15 Nov | Elaboration | 2 · Block 2a | **Theory report — 13 Nov**; HCE, patients, prescription | CFG-02 · `v0.3.0-alpha.1` **Alpha 1** | All |
| W47 | 16 – 22 Nov | Elaboration | 3 · Block 2b | Booking core: book, reschedule, self-service, notifications; contracts frozen | CFG-03 · `v0.4.0-alpha.2` **Alpha 2** (architecture baseline) | Analysts + designers |
| W48 | 23 – 29 Nov | Construction | 4 · Block 3a | Execution, reports and images end to end | CFG-04 · `0.5.0` (internal) | Programmers |
| W49 | 30 Nov – 6 Dec | Construction | 5 · Block 3b | Follow-ups, request status, worklists, waiting list, patient history | CFG-05 · `0.6.0` (internal) | Programmers |
| W50 | 7 – 13 Dec | Construction | 6 · Block 4 | Incidents and surveys, guides, metrics, operational reports, global statistics | CFG-06 · `v0.7.0-beta.1` **Beta** | Programmers + testers |
| W51 | 14 – 20 Dec | Transition | 7 | Code freeze (14 Dec) and **practical delivery — 15 Dec**: integrated tagged build, wiki, self-assessment | CFG-07 · `v1.0.0-rc.1` → `v1.0.0` **Final** | All |

> The table is the agenda we commit to. If a week slips, the change is recorded in the minutes and
> the agenda is updated in the same pull request — never silently. A label (alpha, beta, final) is
> given when its exit criteria are met, not when the week ends: see
> [Configurations and Releases](Configurations-and-Releases).

## Iteration load per week

| Week | Iteration | Stories | Hours without AI | Hours with AI (0.5) |
|---|---|---:|---:|---:|
| W44 | 0 | – | 40 | 24 |
| W45 | 1 | 5 | 70 | 35 |
| W46 | 2 | 3 | 52 | 26 |
| W47 | 3 | 4 | 50 | 25 |
| W48 | 4 | 4 | 44 | 22 |
| W49 | 5 | 5 | 52 | 26 |
| W50 | 6 | 5 | 54 | 27 |
| W51 | 7 | – | 20 | 12 |
| **Total** | **0–7** | **26** | **382** | **197** |

The weekly load is deliberately uneven: W45 carries the riskiest block (block 1), W46 contains the
theory report and W51 contains the delivery, so those weeks carry less implementation. The total
(382 h) is the 322 h of the stories plus 40 h of inception and 20 h of transition.

## Milestones

| Milestone | Date | Definition of done |
|---|---|---|
| Requirements and use cases agreed | 30 Oct 2026 | 26 HU and 45 CU reviewed, no open blocking question |
| Iteration 0 · functional baseline | 1 Nov 2026 (done 10 Nov) | CI green, branch protection proved with a negative test, `v0.1.0` tagged |
| Theory report | **13 Nov 2026** | Report submitted on Moodle, decisions recorded |
| **Alpha 1** | ~~15 Nov~~ → **1 Dec 2026** | Login → patient → prescription end to end; Alpha 1 quality gate passed |
| **Alpha 2** · architecture baseline | ~~22 Nov~~ → **4 Dec 2026** | Prescribe → book → notify end to end; contracts frozen; Alpha 2 gate passed |
| **Beta** · initial operational capability | ~~13 Dec~~ → **12 Dec 2026** | 26/26 stories with acceptance tests; adapters tested failing; restore rehearsed; Beta gate passed |
| **Release candidate** | 14 Dec 2026 | Code freeze, full regression green, traceability 26/26 |
| **Final delivery** `v1.0.0` | **15 Dec 2026** | Tagged build, wiki complete, self-assessment written, final audit recorded |

Exit criteria and quality gates of each label: [Configurations and Releases](Configurations-and-Releases)
and [08) Quality Report](08%29-Quality-Report).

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
- [Configurations and Releases](Configurations-and-Releases) — the configuration of every iteration and the release labels.
- [05) Meetings](05%29-Meetings) — minutes and decisions.
