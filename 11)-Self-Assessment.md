# 11) Self-Assessment

<div class="meta"><span class="pill">Final 15/12/2026</span><span class="pill">Written at the end</span><span class="pill">Evidence-based</span></div>

> This section was reserved from the first day (workflow plan §4.1, step 10) and is filled in at the
> end of the project with evidence from the repository, not with impressions.

> **Final version for #301 (15/12/2026, David).** The values come from the repository and GitHub. The
> hours are the ones reported by every member and an estimate from GitHub activity, both labelled
> ([06) Current Cost and Hours](06%29-Current-Cost-and-Hours)); the AI factor is measured in section 5;
> the contributions of every member are in section 6. Section 7 is written by each member: a row that
> says *pending* has not been submitted by its member yet.

## 1. Team collaboration

| Aspect | Description |
|---|---|
| Organisation | GitHub repository, one issue per use case part and task, one milestone per configuration (7), the wiki for the course sections |
| Roles | Coordinator and configuration manager (David), architect (Alejandro), quality lead (George), module owners (D-29); reviewers Carlos, Pablo and David (D-36) |
| Communication | Weekly meetings from 16/10 to 20/11 ([05) Meetings](05%29-Meetings)); from 28/11 no meetings (D-35): decisions in pull requests to `DECISIONS.md`, specification reviews in the issues, a team chat for the day-to-day |
| Challenges | The slippage of Elaboration (24/11, [post-mortem](10%29-Project-History#post-mortem-of-the-elaboration-slippage-24112026)), two re-plans (D-25, D-62) and a one-day iteration 6 |

## 2. What was evaluated

| Section | Content | Evidence |
|---|---|---|
| Process | How the Unified Process was actually applied, iteration by iteration | [07) Iterations](07%29-Iterations), milestones 1–7, [10) Project History](10%29-Project-History) |
| Architecture | Which decisions held, which had to change and why | `DECISIONS.md` (D-01…D-70, final review [#300](https://github.com/celianunez/2026-ISO2-A1.04/issues/300)), architecture proposal v1.6 checked on the RC ([#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299)) |
| Quality | What the tests and coverage showed | [08) Quality Report](08%29-Quality-Report), the gates of every release, CI runs |
| Use of AI | Which tasks the agents did and how they were checked | The *Use of AI* section of every PR, `AGENTS.md` |
| Estimation | Planned vs. real hours | [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) |
| Teamwork | Distribution of work, reviews, blockers | PR authors and reviewers, issues per member |

## 3. Planned vs. real

| Metric | Planned | Real (15/12/2026) | Deviation |
|---|---:|---:|---:|
| Story points delivered | 116 | 116 (26/26 stories, all in the Beta `0.7.0-beta.1`) | 0 |
| Hours without AI | 382 | 414.83 h reported by 5 members (Celia and David every iteration, partly as their own retrospective estimates; Carlos every iteration; Alejandro and Pablo only some issues); 360.8 h estimated from GitHub activity ([06) Current Cost and Hours](06%29-Current-Cost-and-Hours)) | −6 % (estimate) |
| Hours with AI (factor 0.5) | 197 | the same 360.8 h (estimate) | +83 % (estimate) |
| AI factor (real ÷ estimate without AI, same issues) | 0.50 | **0.70**: 126.23 h real against 179.5 h without AI in the 17 issues with both figures (section 5) | +0.20 |
| Coverage on domain and application code (final gate) | ≥ 75 % lines / ≥ 60 % branches | met in 19/19 modules on `1.0.0-rc.1`; lowest packages `catalogue.domain` 79 % lines, `configuration.application` 64 % branches | above the gate |
| Iterations closed | 8 | 8 (iterations 0–7; iteration 7 closed with `1.0.0` on 15/12) | 0 |
| Release labels reached (alpha 1, alpha 2, beta, RC, final) | 5 | 5 (`v0.3.0-alpha.1`, `v0.4.0-alpha.2`, `v0.7.0-beta.1`, `v1.0.0-rc.1`, `v1.0.0`) | 0 |
| Releases to `main` (CFG-00 to CFG-07, with the RC and the final) | 9 | 9 (`v0.1.0` … `v1.0.0`) | 0 |
| PRs merged | – | 172 | – |
| Tests (Maven / client) | – | 986 / 355, 0 failures, ArchUnit 0 violations | – |

The final values are taken from [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) and
[07) Iterations](07%29-Iterations), with `1.0.0` released on 15/12.

**Reviews and pull requests since the re-plan (24/11–14/12).** Merged PRs by author: David 59, Carlos 38,
Pablo 23, Alejandro 20, Celia 20. Approvals: David 69, Carlos 55, Pablo 42, Celia 5, George 1. The reviews
rested on the three reviewers of D-36.

## 4. Lessons learned

*Team lessons proposed by the coordinator from the facts of [10) Project History](10%29-Project-History);
each member adds theirs.*

### What worked

- **Contracts first and stable owners** (D-26, D-29): after 24/11 seven people worked in parallel, and the
  team released a configuration every 2–3 days, from `0.2.0` (30/11) to `1.0.0` (15/12).
- **Gates enforced, not negotiated**: the Beta candidate that missed the coverage gate was fixed with tests
  (#289), never by lowering the threshold (D-17).
- **Decisions in writing** (`DECISIONS.md`, D-35): 70 decisions with their reason, so a choice could be
  defended in a review without a meeting.
- **One use case per story with client and server parts** (D-23, D-24): every issue, branch and test had
  one clear owner.

### What did not work

- **Three weeks without product code** (to 24/11): plans and requirements were reworked before any code
  existed (post-mortem in [10) Project History](10%29-Project-History)).
- **Process slips under time pressure**: a PR into `main` by mistake (#238), a release PR merged before
  its gate verdict (#310), iteration 5 three days late (D-62).
- **Uneven distribution of the work**: five members authored every merged PR after 24/11, and most
  reviews fell on two people.

### What we would do differently

- Start the build baseline and the first use case in the same week as the plans.
- Make `develop` the default branch, so a PR cannot target `main` by mistake.
- Give every member a module and a review turn from day one, and check the distribution every week.
- Merge a release PR only after the gate verdict, as a checklist step.

### Advice for the next cohort

- Write the contracts (`api` interfaces) before the code, and freeze them per iteration.
- Put the quality gates in the build (JaCoCo, ArchUnit, enforcer) from the first iteration: a gate in a
  document is a wish; a gate in CI is a rule.
- Record every decision with its reason the day it is taken.

## 5. Honest use of AI

1. **What the agents did and how it was checked.** Every PR states its *Use of AI* (template, `AGENTS.md`
   §5). Agents (Codex, Claude Code) drafted code, tests, specifications, release notes and gate evidence;
   every PR was reviewed by a human of D-36 who was not its author, and passed CI.
2. **Rules that worked** (`AGENTS.md`, D-28): one use case part per task, signatures first and the human's
   OK, never touching the parent POM, `main`, tags or another member's module, never merging.
3. **Where the agent went wrong.** In the release of `0.3.0-alpha.1` (02/12) an agent started to edit the
   POMs, which `AGENTS.md` forbids; it noticed the rule and undid the change, and since then the
   configuration manager changes versions and tags by hand. *Each member adds the cases their review caught.*
4. **The 0.5 factor did not hold: the measured factor is 0.70.** The plan assumed that AI halves the
   effort (factor 0.5, [03) Budget and Estimation](03%29-Budget-and-Estimation)). In the 17 issues that
   have both a real figure reported by their owner and an estimate without AI, the real time is
   **126.23 h against 179.5 h** without AI, a factor of **0.70**: AI saved about 30 % of the time, not
   50 %, and the real time was 41 % above the estimate with AI (89.75 h).

   | Issue | Owner | Without AI | With AI (plan) | Real |
   |---|---|---:|---:|---:|
   | [#23](https://github.com/celianunez/2026-ISO2-A1.04/issues/23) CU-17 | Celia | 14 | 7 | 8 |
   | [#26](https://github.com/celianunez/2026-ISO2-A1.04/issues/26) CU-18 | Carlos | 14 | 7 | 17.5 |
   | [#35](https://github.com/celianunez/2026-ISO2-A1.04/issues/35) CU-23 | Pablo | 14 | 7 | 7 |
   | [#65](https://github.com/celianunez/2026-ISO2-A1.04/issues/65) Iteration 2 contracts | Alejandro | 4 | 2 | 2 |
   | [#66](https://github.com/celianunez/2026-ISO2-A1.04/issues/66) CU-21 | Pablo | 24 | 12 | 12 |
   | [#69](https://github.com/celianunez/2026-ISO2-A1.04/issues/69) CU-12 | Carlos | 14 | 7 | 13 |
   | [#101](https://github.com/celianunez/2026-ISO2-A1.04/issues/101) contract tests | Alejandro | 3 | 1.5 | 1.5 |
   | [#131](https://github.com/celianunez/2026-ISO2-A1.04/issues/131) CU-13 | Celia | 14 | 7 | 15 |
   | [#134](https://github.com/celianunez/2026-ISO2-A1.04/issues/134) CU-01 | Carlos | 14 | 7 | 10 |
   | [#142](https://github.com/celianunez/2026-ISO2-A1.04/issues/142) CU-02-S | Pablo | 10 | 5 | 5 |
   | [#204](https://github.com/celianunez/2026-ISO2-A1.04/issues/204) CU-15 | Celia | 14 | 7 | 9 |
   | [#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250) CU-04 | Pablo | 8 | 4 | 4 |
   | [#259](https://github.com/celianunez/2026-ISO2-A1.04/issues/259) CU-16 | Celia | 14 | 7 | 11 |
   | [#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262) CU-22 | Pablo | 14 | 7 | 7 |
   | [#294](https://github.com/celianunez/2026-ISO2-A1.04/issues/294) CU-17 fix | Celia | 1.5 | 0.75 | 0.83 |
   | [#302](https://github.com/celianunez/2026-ISO2-A1.04/issues/302) release RC | David | 1 | 0.75 | 2.4 |
   | [#304](https://github.com/celianunez/2026-ISO2-A1.04/issues/304) RC coverage tests | Pablo | 2 | 1 | 1 |
   | **Total** | | **179.5** | **89.75** | **126.23** |

   The factor varies a lot: the well-specified server and client parts with a fixed contract met the
   estimate with AI (CU-21, CU-23, CU-04, CU-22), while the first use cases of a module (CU-18, CU-13,
   CU-12) and the release work took longer. Two limits: the sample is the 17 issues with a real figure
   (126 of the 360.8 estimated hours), and several real figures are retrospective estimates of their
   owner (#23, #26, #131). The activity-based total of the whole project (360.8 h against 382 h without
   AI, factor 0.94) points the same way, with a weaker method.

## 6. Individual contributions (from the repository)

*Facts from GitHub, the same for every member. The reflection of each member is in section 7.*

| Member | Role | Use cases assigned (owner) | Merged PRs authored (24/11–14/12) | Approvals given | Reported real h | Activity-based h (estimate) |
|---|---|---|---:|---:|---:|---:|
| Alejandro | Architect | CU-06, CU-07, CU-20, CU-25; the contracts of every iteration | 20 | 0 | 3.5 | 32.9 |
| Carlos | Developer, reviewer (D-36) | CU-01, CU-03, CU-09, CU-12, CU-18 | 38 | 55 | 122.5 | 93.5 |
| Celia | Analyst, repository administrator | CU-13, CU-15, CU-16, CU-17 | 20 | 5 | 60.83 | 45.4 |
| David | Coordinator, configuration manager, reviewer (D-36) | CU-02, CU-11; every release from `0.2.0` to `1.0.0` | 59 | 69 | 192 | 99.2 |
| George | Quality lead | CU-04, CU-10, CU-19 | 0 | 1 | – | 13.3 |
| Orhan | Developer (client) | CU-08, CU-22, CU-26 | 0 | 0 | – | 6.6 |
| Pablo | Build / Maven, reviewer (D-36) | CU-05, CU-14, CU-21, CU-23, CU-24 | 23 | 42 | 36 | 69.9 |

The owner of a use case is not always who implemented it: CU-04 and CU-22 were implemented by Pablo
(with George and Orhan as co-authors), CU-08 and CU-26 by David (with Orhan as co-author), CU-19 by
David (with George and Pablo as co-authors), and CU-10 by David (server) and Carlos (client). The
reported hours are those of [06) Current Cost and Hours](06%29-Current-Cost-and-Hours), where the
coverage of every member is stated.

## 7. Individual self-evaluation

*Each member writes their own row (#301).*

*Carlos Ruiz Velasco, group coordinator, provided the proposed individual grades below.*

| Member | Main contribution | What they would improve | Proposed individual grade |
|---|---|---|---|
| Alejandro | As the architect I wrote the architecture proposal from v1.0 (the Alpha 2 baseline) to v1.6 (the Beta baseline), checked it against the POMs and the `api` packages at every configuration and on the release candidate, and wrote the `api` contracts of iterations 2 to 5 with their decisions (D-41 to D-60, then D-67 and D-68). I owned `radio-request`, `radio-image` and `radio-sso-adapter`, and implemented CU-06, CU-07 (server, client and diagrams) and CU-25, the contract test of `IImageService`, the patient query of CU-03 and the fix that stopped denied reads being audited as successful ones (#241). | I gave no approvals: as the architect I should have reviewed other members' pull requests instead of leaving the reviews to Carlos, Pablo and David. Some of my own work needed fixes that a more careful first pass would have avoided: my `ImageService` read the request before checking the access (#241), the PNG of two diagram PRs were not rendered from their source, and two of my contract PRs touched the same files and kept conflicting. I relied heavily on an AI agent and only recorded 3.5 real hours, so the cost of my work is not visible. I also answered the review of the CU-07 specification late, which blocked its Requirements discipline for two days. | 9/10 |
| Carlos | I worked on patient records, appointment self-service, test history, diagnostic reports, and roles and permissions. I also reviewed pull requests, helped write the user guide, and documented the database restore rehearsal and the release candidate verdict. | I would test the main workflows in the browser earlier, including what happens after a page loads or a request fails. The CU-04 loading banner showed me that successful API calls can still leave users unsure whether the page is ready. I would also record my hours and test evidence as I finish each issue, so the team can review them during the iteration. | 9/10 |
| Celia | I contributed to system configuration, appointment scheduling, waiting list management and operational reporting. I also prepared UML diagrams, maintained requirements traceability and performed the patient regression for the release candidate. | I would introduce browser-based regression tests earlier, especially for loading states, error handling and recovery. The CU-04 issue demonstrated that successful API responses and automated tests can still leave visible usability defects. | 9/10 |
| David | I coordinated the team from 24/11, when no product code existed yet: I proposed the re-plans (D-25 to D-29, D-62, D-70), kept `DECISIONS.md` and the minutes, and organised the iterations, issues and reviews. As configuration manager I released every configuration from `0.2.0` to `1.0.0-rc.1`, with its tags, deployment guide and back-merge. I owned `radio-notification`, `radio-jobs` and `radio-metrics`, and I was one of the three reviewers (59 merged PRs and 69 approvals). | I would put the release checklist in writing as a gate: I merged the release PR of the RC (#310) before its gate verdict. I would also redistribute the work and the reviews as soon as they became uneven, instead of taking over other members' tasks myself, and I would ask for the real hours at the end of every iteration, not at the end of the project. | 9/10 |
| George | As quality lead and owner of `radio-audit`, I wrote the first version of the CU-19 audit log: append-only entries, their queries, and the tests of the forbidden roles and of the append-only rule. I then worked as co-author on the audit viewer, the execution of tests and incidents (CU-10) and its diagrams, the ownership check of `radio-execution` (#272), the API and browser regression of CFG-04 (#217, #233) and the patient incidents and surveys (CU-04). | Most of my work reached the repository through other members' pull requests, so it is hard to trace, and after 24/11 I did not author a pull request of my own. As quality lead I should have run the gates myself: the release candidate gate and the final audit had to be reassigned on 14/12 (#298). I would open my own pull requests, keep the quality tasks in my calendar and tell the team as soon as I could not meet a deadline. *Written by David from the repository with George's permission, 15/12/2026.* | 9/10 |
| Orhan | I joined the project as a client developer and was assigned the physician's request list and agenda (CU-08), global statistics (CU-22), and appointment changes for admissions (CU-26). David and Pablo led the implementation of those pages, and I was credited as a co-author. | I would take ownership of a small client change earlier and carry it through implementation, testing, and review. If I could not finish an assigned page before the deadline, I would tell the team sooner and record what was done and what still needed testing. *Confirmed by Orhan via Carlos, 15/12/2026.* | 9/10 |
| Pablo | I set up and maintained the Maven skeleton of the project (the module structure, the `radio-common` and `radio-app` baselines and the build gates — enforcer, ArchUnit and JaCoCo — that every later configuration reused). I implemented the catalogue, the HCE, SSO and RIS/PACS simulators, the daily worklist, the clinical guides and follow-up calendar, the global statistics and the patient incidents and surveys (CU-23, CU-21, CU-24, CU-14, CU-05, CU-22 and CU-04), in both the client and the server part, with their design diagrams. I also approved 42 pull requests as a reviewer of D-36 and closed the project by running the admin/admissions regression of the release candidate and the final functional and physical audits of `1.0.0`, together with the quality report of the wiki. | I would have designed the acceptance tests of my use cases together with the person who wrote the flow, before letting the agent draft them: in CU-14 and CU-04 the reviews of Carlos and David found defects (the room compared before taking the lock, the destination rooms offered by the client) that a test designed together would have caught earlier. I also took on too much documentation and audit work at the end of the project instead of giving it back to the team, which is part of why the reviews ended up concentrated on two people, and I should have recorded my real hours at the end of each iteration instead of reconstructing them now. | 9/10 |

> A self-assessment that only lists successes is not a self-assessment. The specification evaluates
> the reflection, not the absence of problems.

## 8. Group self-assessment

**Proposed group grade: 8/10.** We delivered the full functional scope and can trace it through reviewed code, tests, and releases. An 8 also reflects real weaknesses in our process: we replanned after falling behind, review work was uneven, and we did not record time consistently during the iterations.

We delivered all 26 use cases and published [version 1.0.0](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0). The final configuration audit recorded 986 passing Java tests, 355 passing client tests, and coverage above the release thresholds. The [project diary](10%29-Project-History) records the Elaboration delay, the resulting re-plan, and the configuration and review mistakes that we corrected during the project. These are part of our assessment of how consistently we applied the process.

For example, [FR-17 appears in the requirements traceability matrix](Requirements-Traceability-Matrix). It maps to [CU-17](https://github.com/celianunez/2026-ISO2-A1.04/issues/23), its client and server changes ([#88](https://github.com/celianunez/2026-ISO2-A1.04/pull/88) and [#87](https://github.com/celianunez/2026-ISO2-A1.04/pull/87)), and client and server test evidence, including `cu-17.test.mjs` and `ConfigurationAuditIT`. It was first delivered in [CFG-01, version 0.2.0](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01). The release candidate also verified the [reminder-hours improvement](https://github.com/celianunez/2026-ISO2-A1.04/pull/308), which is included in 1.0.0.

## 9. Course evaluation

We liked working on a complete project through several iterations. Using GitHub for issues and pull requests, and CI to check each change, helped us see how requirements, implementation, testing, and releases fit together.

We found it difficult to locate all the submission requirements and work out which materials the instructor expected. We would give students one submission checklist at the start of the course and hold a short mid-course review so teams can check their evidence and address gaps before the deadline.

## Related pages

- [10) Project History](10%29-Project-History) — the facts this reflection is based on.
- [08) Quality Report](08%29-Quality-Report) — the quality evidence.
- [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) — the numbers.
