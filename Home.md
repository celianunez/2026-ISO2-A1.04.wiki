# SESCAM Radiodiagnostics · Project Wiki

<div class="meta"><span class="pill">Software Engineering II</span><span class="pill">2026/2027</span><span class="pill">Group 3A1.04</span><span class="pill">Team of 7</span><span class="pill">Unified Process</span></div>

Comprehensive management system for radiodiagnostics and medical imaging at **SESCAM**
(*Servicio de Salud de Castilla-La Mancha*). The system covers the whole life of a diagnostic
imaging test: a physician prescribes it, admissions books it, the exam is performed, the
radiologist writes and signs the report, and the patient follows the result without calling
the hospital.

This wiki is the single entry point for the project documentation: requirements, use cases,
budget, agenda, meetings, iterations, quality, version control, project history, self-assessment
and testing. It is written in Markdown and rendered as a static site, and it can also be
published directly as the GitHub wiki of the repository.

## Team · Group 3A1.04

| Name | Role | Modules owned (D-29) |
|---|---|---|
| David | Coordinator, secretary, configuration manager | `radio-notification`, `radio-jobs`, `radio-metrics` |
| Alejandro | Architect (contracts of each iteration) | `radio-auth`, `radio-sso-adapter`, `radio-request`, `radio-image` |
| Pablo | Build / Maven | `radio-common`, `radio-catalogue`, `radio-hce-adapter`, `radio-pacs-adapter` |
| George | Quality lead | `radio-audit`, `radio-execution`, `radio-feedback` |
| Celia | Analyst, repository administrator | `radio-configuration`, `radio-scheduling` |
| Carlos | Coordinator, developer, reviewer (D-36) | `radio-patient`, `radio-report`, roles in `radio-auth` |
| Orhan | Developer (joined 24/11/2026) | the client (`radio-app/src/main/resources/static/`) |

## Wiki index

| # | Section | What you will find |
|---|---|---|
| 01 | [Requirements](01%29-Requirements) | 26 user stories in 4 epics, with acceptance criteria |
| 02 | [Use Cases](02%29-Use-Cases) | 26 use cases (1 FR : 1 CU) with client and server parts, actors and the template |
| 03 | [Budget and Estimation](03%29-Budget-and-Estimation) | Effort, phases, roles, rates and cost |
| 04 | [Agenda](04%29-Agenda) | Calendar, milestones and deadlines |
| 05 | [Meetings](05%29-Meetings) | Minutes index, template and decision log |
| 06 | [Current Cost and Hours](06%29-Current-Cost-and-Hours) | Planned vs. real hours and money |
| 07 | [Iterations](07%29-Iterations) | Plan of the 8 iterations, with one page each |
| 08 | [Quality Report](08%29-Quality-Report) | ISO/IEC 25010 characteristics and evidence |
| 09 | [Version Control](09%29-Version-Control) | Branching, SemVer and the version matrix |
| 10 | [Configurations and Releases](Configurations-and-Releases) | Configuration per iteration, alpha/beta/final, environments, rollback |
| 11 | [Project History](10%29-Project-History) | What happened, when, and what went wrong |
| 12 | [Self-Assessment](11%29-Self-Assessment) | Team reflection, evidence-based |
| 13 | [Testing](12%29-Testing) | Strategy, test cases and current status |

## Additional documentation

- [Testing P1 — Parking fee calculator](https://github.com/ISO-2026-2027/ISO2-2025-Grupo3A04G1-Testing-P1)
- [Testing P2 — Scholarship eligibility](https://github.com/ISO-2026-2027/ISO2-2025-GrupoA04-Testing-P2)
- [Testing P3 — Greenhouse irrigation advisor](https://github.com/ISO-2026-2027/ISO2-2025-GrupoA04-Testing-P3)

<div class="cards">
<a class="card" href="https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/user-guide.md"><b>User Guide</b><span>Sign-in, startup and the workflows of the four demo roles</span></a>
<a class="card" href="Project-Overview"><b>Project Overview</b><span>Scope, actors, constraints and deadlines</span></a>
<a class="card" href="Architecture"><b>Architecture</b><span>17 components (= Maven modules), interfaces and decisions</span></a>
<a class="card" href="Module-Structure"><b>Module Structure</b><span>Maven layout and coding conventions</span></a>
<a class="card" href="Development-Workflow"><b>Development Workflow</b><span>Git Flow, PR rules and agent rules</span></a>
<a class="card" href="Configuration-Test"><b>Configuration Test</b><span>End-to-end proof of the toolchain</span></a>
<a class="card" href="Risks-and-Open-Questions"><b>Risks and Open Questions</b><span>What can go wrong and what is undecided</span></a>
<a class="card" href="Glossary"><b>Glossary</b><span>Domain and course vocabulary</span></a>
</div>

## Status at a glance

*Updated 15/12/2026, after the final release `v1.0.0`.*

| Area | State |
|---|---|
| Requirements and use cases | ✅ Elicited (26 HU / 26 CU, 1 FR : 1 CU, D-23, D-24) |
| Plans | ✅ Project, SCM and SQA plans v1.0 submitted on 13/11 (D-22); compressed calendar accepted (D-25), iterations 6 and 7 re-planned (D-62, D-70) |
| Decisions | ✅ D-01 to D-70 with a final status; none left *Proposed* ([#300](https://github.com/celianunez/2026-ISO2-A1.04/issues/300), #314) |
| Architecture | ✅ Proposal v1.6 checked against the release candidate `5da63e2` with no differences ([#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299)) |
| Repository structure | ✅ 19 Maven modules: 18 `radio-*` modules plus `radio-app`; `radio-feedback` and `radio-metrics` arrived with CFG-06 |
| CI and review | ✅ CI (`mvn -B verify`, ArchUnit, enforcer, JaCoCo) on every PR; `develop` needs a green CI and an approved review to merge (D-36) |
| Code and tests | ✅ 26 of 26 use cases in `1.0.0`; regression of the 26 use cases with the 4 roles green on the RC ([#295](https://github.com/celianunez/2026-ISO2-A1.04/issues/295)); coverage gate 75 % lines / 60 % branches passed; CU-04 *Loading…* bug fixed after the RC ([#311](https://github.com/celianunez/2026-ISO2-A1.04/issues/311), #313) |
| Quality | ✅ RC gate PASS (14/12) and final gate [PASS](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7717593680) (15/12, FCA and PCA by Pablo, verdict by Carlos, [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298)); [Quality Report](08%29-Quality-Report) with the CFG-05, CFG-06 and CFG-07 gates |
| User documentation | ✅ [User guide](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/user-guide.md) for the four demo roles ([#297](https://github.com/celianunez/2026-ISO2-A1.04/issues/297)) |
| Iterations delivered | ✅ 8 of 8 · CFG-07 [`v1.0.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0) released on 15/12/2026 ([#315](https://github.com/celianunez/2026-ISO2-A1.04/pull/315), tags `v1.0.0` and `cfg-iter07`) |

## Where the content comes from

Everything in this wiki is derived from the team's own planning material, which lives in the
repository branches:

| Source | What it contributes |
|---|---|
| `historias_de_usuario_SESCAM_v2.xlsx` | 26 user stories, 112 tasks, 45 use cases of v1 (now flows of the 26 use cases, D-23), traceability and effort estimates |
| `docs/architecture/architecture-proposal.md` (v0.3) | Components, interfaces, component diagram and architecture decisions |
| `Project Structure.pdf` | Repository layout, module list, coding conventions, risks |
| `Development Workflow and Configuration Plan.pdf` | Git Flow, PR rules, agent rules, CI, configuration test |
| `quality-testing-strategy.md` | ISO 25010 priorities, test strategy and review gates |

> **Editing rule.** The wiki is the team's shared memory. Changes go through a pull request like
> any other file, and decisions are recorded in `DECISIONS.md` first.

## How this wiki is built

```bash
cd wiki
node build.mjs      # regenerates site/ and ghwiki/
node serve.mjs      # serves site/ at http://localhost:5173
```

- `content/` — the Markdown sources (edit these).
- `data/plan.mjs` — the iteration plan; the iteration pages and the cost tables are generated from it.
- `site/` — the generated static site (open `site/index.html`).
- `ghwiki/` — the same pages ready to upload to the GitHub wiki, with `_Sidebar.md` and `_Footer.md`.
