# 11) Self-Assessment

<div class="meta"><span class="pill">Draft 14/12/2026</span><span class="pill">Written at the end</span><span class="pill">Evidence-based</span></div>

> This section was reserved from the first day (workflow plan §4.1, step 10) and is filled in at the
> end of the project with evidence from the repository, not with impressions.

> **Draft for #301 (14/12/2026, David).** The values come from the repository and GitHub. The real hours,
> the AI factor and the individual self-evaluation are filled in on 15/12 with the hours of every member
> ([#301](https://github.com/celianunez/2026-ISO2-A1.04/issues/301)); each member adds their own lessons in section 4.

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

| Metric | Planned | Real (14/12/2026) | Deviation |
|---|---:|---:|---:|
| Story points delivered | 116 | 116 (26/26 stories, all in the Beta `0.7.0-beta.1`) | 0 |
| Hours without AI | 382 | 360.8, **estimated** from GitHub activity; 14.83 h logged in issues ([06) Current Cost and Hours](06%29-Current-Cost-and-Hours)) | −6 % |
| Hours with AI (factor 0.5) | 197 | the same 360.8 (estimate) | +83 % |
| Coverage on domain and application code (final gate) | ≥ 75 % lines / ≥ 60 % branches | met in 19/19 modules on `1.0.0-rc.1`; lowest packages `catalogue.domain` 79 % lines, `configuration.application` 64 % branches | above the gate |
| Iterations closed | 8 | 7 (iterations 0–6); iteration 7 closes with `1.0.0` on 15/12 | −1 until the delivery |
| Release labels reached (alpha 1, alpha 2, beta, RC, final) | 5 | 4 (`v0.3.0-alpha.1`, `v0.4.0-alpha.2`, `v0.7.0-beta.1`, `v1.0.0-rc.1`) | −1 until the delivery |
| Releases to `main` (CFG-00 to CFG-07, with the RC and the final) | 9 | 8 (`v0.1.0` … `v1.0.0-rc.1`) | −1 until the delivery |
| PRs merged | – | 172 | – |
| Tests (Maven / client) | – | 986 / 355, 0 failures, ArchUnit 0 violations | – |

The final values are taken from [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) and
[07) Iterations](07%29-Iterations) once `1.0.0` is released.

**Reviews and pull requests since the re-plan (24/11–14/12).** Merged PRs by author: David 59, Carlos 38,
Pablo 23, Alejandro 20, Celia 20. Approvals: David 69, Carlos 55, Pablo 42, Celia 5, George 1. The reviews
rested on the three reviewers of D-36.

## 4. Lessons learned

*Team lessons proposed by the coordinator from the facts of [10) Project History](10%29-Project-History);
each member adds theirs.*

### What worked

- **Contracts first and stable owners** (D-26, D-29): after 24/11 seven people worked in parallel, and the
  team released a configuration every 2–3 days, from `0.2.0` (30/11) to `1.0.0-rc.1` (14/12).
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
4. **The 0.5 factor**: compared with the real hours on 15/12 (#301).

## 6. Individual self-evaluation

*Each member writes their own row (#301).*

| Member | Main contribution | What they would improve |
|---|---|---|
| Alejandro | pending | pending |
| Carlos | pending | pending |
| Celia | I contributed to system configuration, appointment scheduling, waiting list management and operational reporting. I also prepared UML diagrams, maintained requirements traceability and performed the patient regression for the release candidate. | I would introduce browser-based regression tests earlier, especially for loading states, error handling and recovery. The CU-04 issue demonstrated that successful API responses and automated tests can still leave visible usability defects. |
| David | I coordinated the team from 24/11, when no product code existed yet: I proposed the re-plans (D-25 to D-29, D-62, D-70), kept `DECISIONS.md` and the minutes, and organised the iterations, issues and reviews. As configuration manager I released every configuration from `0.2.0` to `1.0.0-rc.1`, with its tags, deployment guide and back-merge. I owned `radio-notification`, `radio-jobs` and `radio-metrics`, and I was one of the three reviewers (59 merged PRs and 69 approvals). | I would put the release checklist in writing as a gate: I merged the release PR of the RC (#310) before its gate verdict. I would also redistribute the work and the reviews as soon as they became uneven, instead of taking over other members' tasks myself, and I would ask for the real hours at the end of every iteration, not at the end of the project. |
| George | Not submitted by the member | Not submitted by the member |
| Orhan | pending | pending |
| Pablo | pending | pending |

> A self-assessment that only lists successes is not a self-assessment. The specification evaluates
> the reflection, not the absence of problems.

## Related pages

- [10) Project History](10%29-Project-History) — the facts this reflection is based on.
- [08) Quality Report](08%29-Quality-Report) — the quality evidence.
- [06) Current Cost and Hours](06%29-Current-Cost-and-Hours) — the numbers.
