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

## Milestones

| Milestone | Planned | Actual | State |
|---|---|---|---|
| Repository created | – | 29/09/2026 | ✅ |
| Issue template | – | 29/09/2026 | ✅ |
| Requirements v2 | – | 27/10/2026 | ✅ |
| Architecture draft | – | 27/10/2026 | ✅ |
| Quality strategy | – | 27/10/2026 | ✅ |
| Wiki baseline | – | 30/10/2026 | ✅ |
| Iteration 0 (CI + configuration test) | W45 | – | ❌ |
| Theory report | 13/11/2026 | – | ❌ |
| Elaboration baseline | W47 | – | ❌ |
| Initial operational capability | W50 | – | ❌ |
| Final delivery | 15/12/2026 | – | ❌ |

## Identified problems and resolutions

| # | Problem | Found | Resolution | State |
|---|---|---|---|---|
| 1 | `DECISIONS.md` and `pom.xml` were added empty | 27/10/2026 | Fill them through a PR in Iteration 0; the parent POM is part of the configuration test | 🟡 Pending |
| 2 | The documentation lives on five different branches | 27/10/2026 | Consolidate it in the wiki and keep the sources in the repository; the coordinator audits the branches | 🟡 In progress |
| 3 | The architecture was proposed outside `main` and never reviewed | 27/10/2026 | Review AD-01…AD-10 in a meeting and record the accepted ones in `DECISIONS.md` | ❌ Pending |
| 4 | No CI, no branch protection and no code | 30/10/2026 | Iteration 0: parent POM, `ci.yml`, protection proved with a negative test | ❌ Pending |
| 5 | The estimate with AI (factor 0.5) is an assumption, not a measurement | 30/10/2026 | Replace it with real velocity after two closed iterations (see [06) Current Cost and Hours](06%29-Current-Cost-and-Hours)) | 🟡 Planned |
| 6 | Requirements and use cases were written in Spanish while the process requires English | 30/10/2026 | Keep the wiki in English; translate identifiers and titles when the issues are created | 🟡 In progress |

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
