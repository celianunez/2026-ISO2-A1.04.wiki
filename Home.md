# SESCAM Radiodiagnostics · Project Wiki

<div class="meta"><span class="pill">Software Engineering II</span><span class="pill">2026/2027</span><span class="pill">Group 3A1.04</span><span class="pill">Team of 6</span><span class="pill">Unified Process</span></div>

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

| Name | Role |
|---|---|
| Carlos | Coordinator |
| David | Secretary |
| Celia | Developer |
| Pablo | Developer |
| Alejandro | Developer |
| George | Developer |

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
| – | [Configurations and Releases](Configurations-and-Releases) | Configuration per iteration, alpha/beta/final, environments, rollback |
| 10 | [Project History](10%29-Project-History) | What happened, when, and what went wrong |
| 11 | [Self-Assessment](11%29-Self-Assessment) | Team reflection, evidence-based |
| 12 | [Testing](12%29-Testing) | Strategy, test cases and current status |

## Additional documentation

<div class="cards">
<a class="card" href="Project-Overview"><b>Project Overview</b><span>Scope, actors, constraints and deadlines</span></a>
<a class="card" href="Architecture"><b>Architecture</b><span>17 components (= Maven modules), interfaces and decisions</span></a>
<a class="card" href="Module-Structure"><b>Module Structure</b><span>Maven layout and coding conventions</span></a>
<a class="card" href="Development-Workflow"><b>Development Workflow</b><span>Git Flow, PR rules and agent rules</span></a>
<a class="card" href="Configuration-Test"><b>Configuration Test</b><span>End-to-end proof of the toolchain</span></a>
<a class="card" href="Risks-and-Open-Questions"><b>Risks and Open Questions</b><span>What can go wrong and what is undecided</span></a>
<a class="card" href="Glossary"><b>Glossary</b><span>Domain and course vocabulary</span></a>
</div>

## Status at a glance

| Area | State |
|---|---|
| Requirements and use cases | ✅ Elicited (26 HU / 26 CU, 1 FR : 1 CU) |
| Architecture | 🟡 Proposal v0.3, pending team agreement |
| Repository structure | 🟡 Configuration test (`module-a`, `module-b`) in branch `development-workflow` |
| CI and branch protection | 🟡 CI and architecture checks defined (branch `development-workflow`); protection not configured |
| Code and tests | ❌ Not started |
| Quality strategy | ✅ Draft agreed for review |
| Iterations delivered | 0 of 8 |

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
