# 10) Project History

<div class="meta"><span class="pill">Chronological log</span><span class="pill">From git history</span><span class="pill">Updated after each milestone</span></div>

This page records how the project actually evolved: what was created, when, and what had to be
corrected. It is written from the repository history, not from memory. The plan is in
[04) Agenda](04%29-Agenda); this is what really happened.

## Key updates

### September 2026

1. **Initial setup (29/09/2026)** — repository created, `README.md` and `.gitignore` added, and the
   issue template `tarea.md` with the RADIT disciplines, contracts and Given/When/Then criteria.
2. **Base documents (06/10/2026)** — `DECISIONS.md` and `pom.xml` added as empty files, and the
   first feature branch (`feature/CU00-initial-structure`, PR #3) merged into `main`. At this point
   the repository had structure but no content.

### October 2026

3. **Requirements and estimates (27/10/2026)** — `historias_de_usuario_SESCAM_v2.xlsx` uploaded on
   `feature/HDU-file`: 26 user stories, 112 tasks, 45 use cases, traceability and the estimation
   parameters.
4. **Project structure proposal (27/10/2026)** — `Project Structure.pdf` on its own branch: Maven
   multi-module layout, coding conventions, open questions and risks (PR #4).
5. **Workflow proposal (27/10/2026)** — `Development Workflow and Configuration Plan.pdf`: Git
   Flow, PR rules, commit format, agent rules, Definition of Done, CI and the configuration test.
6. **Quality strategy (27/10/2026)** — `quality-testing-strategy.md` on
   `feature/Quality-characteristics-and-testing` (PR #8): ISO/IEC 25010 priorities, test approach
   and quality gates.
7. **Architecture proposal (27/10/2026)** — `architecture-proposal.md` on
   `alejandroacena7546-patch-1`: 21 components, interfaces, component diagram, AD-01…AD-10 and the
   request lifecycle.
8. **Documentation baseline (30/10/2026)** — this wiki built: the 12 course sections, a page per
   iteration and the meeting template, generated from the team's own documents.

### November 2026

9. **Architecture and decisions (04–05/11/2026)** — architecture proposal v0.3 (17 components = Maven
   modules), `DECISIONS.md` D-01…D-13 and the open points P-01…P-13.
10. **Workflow and configuration test (05–10/11/2026)** — development workflow v0.2, `CONTRIBUTING.md`,
    PR and issue templates, parent POM with JUnit 5, JaCoCo and the enforcer, CI (`mvn -B verify`) and
    the ArchUnit architecture test (PR #12); release `0.1.0` merged into `main` on 10/11 (PR #13, CFG-00).
    The tags `v0.1.0` / `cfg-iter00` were not pushed at the time (see problem 7).
11. **Theory report (13/11/2026)** — project, SCM and SQA plans approved as v1.0 and submitted on Moodle
    (D-22); decisions D-01…D-21 accepted by the team.
12. **Use cases redone (23/11/2026)** — one use case per functional requirement (26 CU, D-23), each with
    a client and a server part (D-24); use case diagrams per iteration; issues #23–#37 of Iteration 1.
13. **Re-plan (24/11/2026)** — no product code yet; compressed calendar (D-25), contracts first (D-26),
    open points resolved (D-27), agent descriptors (D-28), team of 7 with module owners (D-29); David
    becomes coordinator and Orhan joins. Foundation issues #38–#42 opened. See the post-mortem below.

## Milestones

| Milestone | Planned | Actual | State |
|---|---|---|---|
| Repository created | – | 29/09/2026 | ✅ |
| Issue template | – | 29/09/2026 | ✅ |
| Requirements v2 | – | 27/10/2026 | ✅ |
| Architecture draft | – | 27/10/2026 | ✅ |
| Quality strategy | – | 27/10/2026 | ✅ |
| Wiki baseline | – | 30/10/2026 | ✅ |
| Iteration 0 (CI + configuration test) | W45 | 10/11/2026 (`0.1.0`, PR #13) | ✅ |
| Theory report | 13/11/2026 | 13/11/2026 | ✅ |
| Elaboration baseline (Alpha 2) | W47 → re-planned 04/12/2026 (D-25) | – | 🟡 Re-planned |
| Initial operational capability (Beta) | W50 → re-planned 12/12/2026 (D-25) | – | 🟡 Re-planned |
| Final delivery | 15/12/2026 | – | ⏳ |

## Identified problems and resolutions

| # | Problem | Found | Resolution | State |
|---|---|---|---|---|
| 1 | `DECISIONS.md` and `pom.xml` were added empty | 27/10/2026 | Fill them through a PR in Iteration 0; the parent POM is part of the configuration test | ✅ Resolved 10/11 (PR #12, #13) |
| 2 | The documentation lives on five different branches | 27/10/2026 | Consolidate it in the wiki and keep the sources in the repository; the coordinator audits the branches | 🟡 In progress |
| 3 | The architecture was proposed outside `main` and never reviewed | 27/10/2026 | Review AD-01…AD-10 in a meeting and record the accepted ones in `DECISIONS.md` | ✅ Resolved 13/11 (D-01…D-21 accepted) |
| 4 | No CI, no branch protection and no code | 30/10/2026 | Iteration 0: parent POM, `ci.yml`, protection proved with a negative test | 🟡 CI and configuration test done 10/11; branch protection and code still pending (#38) |
| 5 | The estimate with AI (factor 0.5) is an assumption, not a measurement | 30/10/2026 | Replace it with real velocity after two closed iterations (see [06) Current Cost and Hours](06%29-Current-Cost-and-Hours)) | 🟡 Planned |
| 6 | Requirements and use cases were written in Spanish while the process requires English | 30/10/2026 | Keep the wiki in English; translate identifiers and titles when the issues are created | ✅ Resolved (`user_stories.xlsx` in English, PR #18) |
| 7 | Release `0.1.0` merged into `main` but the tags `v0.1.0` and `cfg-iter00` were never pushed, so CFG-00 cannot be checked out by tag | 24/11/2026 | Tags created on the merge commit of PR #13 (`528be3b`) by the configuration manager; the release checklist (`CONTRIBUTING.md` §6) is followed at every configuration | ✅ Resolved: `v0.1.0` and `cfg-iter00` pushed, also `cfg-iter01` (30/11) |
| 8 | Three weeks of slippage: on 24/11 no product code existed, while the plan had iterations 1–3 finished | 24/11/2026 | Re-plan D-25…D-29 and post-mortem below | 🟡 In progress |
| 9 | `release/0.2.0` (CFG-01) was merged into `develop` but not into `main`, because the plan only sent the labelled configurations to `main`; Git Flow merges every release branch into both, and `main` stayed at `0.1.0` | 30/11/2026 | **D-40**: every configuration is released to `main` with `vX.Y.Z` and `cfg-iter0N`; CFG-01 is merged into `main` and tagged `v0.2.0` ([#102](https://github.com/celianunez/2026-ISO2-A1.04/issues/102)) | ✅ Resolved 30/11 (#103, #104, `v0.2.0`) |

## Post-mortem of the Elaboration slippage (24/11/2026)

**What happened.** The plan v1.0 (13/11) had Iteration 1 in W45 and Alpha 2 on 22/11. On 24/11 the
repository had the plans, the requirements, the architecture and the configuration test, but no
product code: iterations 1–3 had not started. Delay: about three weeks, with 22 days to the delivery.

**Root causes** (from the repository history and the minutes):

| # | Cause | Evidence | Effect |
|---|---|---|---|
| 1 | The requirements were reworked twice | 45 use cases (27/10) → 26 use cases with client and server parts (D-23, D-24, 23/11) | The issues of Iteration 1 could only be created on 23/11 |
| 2 | Plans before code | W45–W46 spent on the three plans of the theory report (13/11), which the plan had scheduled together with Iteration 1–2 | No capacity left for code in those weeks; §7.4 of the project plan overestimated the capacity |
| 3 | No code owners and no dates per person | The iteration pages said "to be assigned"; nobody owned a module | Nobody could start without the others; everybody waited for the architecture to be "final" |
| 4 | Open technical points kept open | P-01…P-13 open from 05/11 to 24/11 | The build baseline (Spring Boot, database, UI) could not start |
| 5 | Team change late in the project | Coordinator change and a new member on 24/11 | Onboarding cost in the critical weeks |

**Recovery plan.**

- Compressed calendar with the same blocks and the same 26 use cases (D-25). The delivery date does not move.
- Stable module owners (D-29), so seven people work in parallel without merge conflicts.
- Contracts first (D-26): every iteration starts with the `api` interfaces, and nobody waits for the module below.
- All open points closed at once (D-27); agent descriptors so seven agents follow the same rules (D-28).
- Daily follow-up by the coordinator; a code freeze at 12:00 of the last day of every iteration.
- If an iteration does not pass its gate, the scope is cut (block 4 first, project plan §8), never the gate (D-16, D-17).

**What we would do differently.** Create the build baseline and the first use case in the same week as
the plans, with owners and dates from day one. Close open technical points in the meeting where they
are raised. Treat a requirements change after Inception as a change request with its cost in days.

## What we have learned so far

- Uploading documents to separate branches delays integration: a document is not available to the
  team until it is on `develop` and linked from the wiki.
- Empty placeholder files (`DECISIONS.md`, `pom.xml`) look like progress but block the build; the
  Definition of Done must cover them.
- The estimation model is easy to write and hard to trust. It needs real data early, not at the end.
- A generated wiki (Markdown + `node build.mjs`) keeps the twelve sections consistent with the
  iteration plan without manual copying.

## How this page is maintained

1. After every milestone, add the date and the evidence (PR, tag, run).
2. When something goes wrong, add a row to the problem table with its resolution and state.
3. Do not rewrite history: correct a wrong entry with a new line.

## Related pages

- [04) Agenda](04%29-Agenda) — what was planned.
- [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) — what it cost.
- [11) Self-Assessment](11%29-Self-Assessment) — what the team concludes.
