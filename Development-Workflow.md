# Development Workflow

<div class="meta"><span class="pill">Git Flow</span><span class="pill">Conventional Commits</span><span class="pill">PR-only integration</span><span class="pill">SemVer</span></div>

> Source: `Development Workflow and Configuration Plan.pdf`. This page is the operational summary; the PDF is the reference for the configuration test.

## Guiding principles

- **Unified Process:** use-case driven, iterative and incremental, architecture-centric.
- **Human in the loop:** engineers design interfaces and architecture; the AI agent implements contracts and runs tests. Accountability stays with each human.
- **Traceability:** every decision in a meeting becomes a GitHub issue, tracked on a Kanban board and delivered through a pull request.
- **Git Flow:** no direct commits to `main`; all integration goes through peer-reviewed PRs.
- **Semantic Versioning 2.0.0** per component, mirrored in branches and tags.
- **GitHub as primary evidence:** wiki, commits, issues, board and Insights are what gets evaluated. Tooling outside GitHub is avoided unless justified in `DECISIONS.md`.
- **No overengineering:** every tool added must be justified in writing.

## Branching model

| Branch | Purpose | Created from | Merged into |
|---|---|---|---|
| `main` | Released, tagged versions only | – | – |
| `develop` | Integration of finished work | `main` | `release/*` |
| `feature/<issue-id>-<short-name>` | One task or use case | `develop` | `develop` (via PR) |
| `release/<x.y.z>` | Stabilisation of a release | `develop` | `main` and `develop` |
| `hotfix/<x.y.z>` | Urgent fix on a release | `main` | `main` and `develop` |

Rules:

- `main` and `develop` are protected: no direct pushes, at least one approving review, CI must pass before merge.
- Branch names are lowercase, in English, with hyphens (`feature/12-appointment-module`).
- Feature branches are short-lived and deleted after merge.

## From meeting to delivery

1. The team meets and writes minutes in the wiki (decisions and deliverables listed).
2. Each decision or deliverable becomes a GitHub issue with an owner, a label, an iteration and a milestone.
3. The issue goes on the Kanban board: **Backlog → Ready → In progress → In review → Done**.
4. The owner creates a `feature/*` branch from `develop`.
5. The owner opens a PR into `develop` that references the issue (`Closes #12`).
6. A teammate reviews. CI must be green. The PR is merged with the agreed strategy (squash merge recommended).
7. The issue closes automatically and the board updates.

## Pull request rules

- One PR covers one issue and stays small enough to review in about 30 minutes.
- **The author never merges their own PR.**
- The reviewer checks: the PR matches the issue, interfaces are respected, tests exist and pass, no unjustified dependencies, no secrets, documentation updated.
- AI-generated code is reviewed with the same rigour as human code. The PR description states whether an agent was used and for what.
- Review comments are resolved before merge.

## Commit conventions

- English, imperative mood.
- Format (Conventional Commits): `type(scope): summary`, for example `feat(appointments): add booking interface`.
- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `ci`, `chore`.
- Reference the issue number in the body or footer.

## Versioning and releases

- One SemVer version for the whole repository until `1.0.0` (D-15), planned in advance as milestones.
- Every iteration ends with a configuration `CFG-0N` (tag `cfg-iter0N` on `develop`); milestone
  configurations are cut from `release/<x.y.z[-label.n]>` and tagged on `main` as `v<x.y.z[-label.n]>`:
  alpha 1, alpha 2, beta, release candidate and final ([Configurations and Releases](Configurations-and-Releases)).
- One `CHANGELOG.md` at the root, with the entries grouped by module.
- The final transition iteration integrates all components into one tagged build.

## Humans and agents

| Activity | Engineers | AI agent (OpenCode) |
|---|---|---|
| Requirements elicitation, use-case prioritisation | Yes | No |
| Use-case analysis and design, architecture decisions | Yes | Can suggest alternatives only |
| Interface design (Java interfaces, module boundaries) | Yes | Can audit, not decide |
| Unit and integration test design | Yes | Can scaffold from the design |
| Boilerplate and contract-compliant implementation | Reviews | Yes |
| Test execution | Reviews results | Yes |
| Code review and quality audit | Yes | Can assist |
| Planning, estimates, schedule | Yes | Can produce a forecast to compare |

## AI agent rules (`AGENTS.md`)

Shared files in the repository root, versioned like code and changed only through PRs:

- `AGENTS.md` — persistent rules for the agent: architecture constraints, coding conventions, what it must not do, tooling allowed.
- `CONTEXT.md` — mapping of functional requirements to use cases and modules; domain glossary.
- `PLAN.md` — current iteration scope and task breakdown.
- `DECISIONS.md` — every assumption and design decision with its justification and date.

Minimum rules for `AGENTS.md`:

1. Do not add dependencies, frameworks or tools that are not listed in `DECISIONS.md`.
2. Implement only against the interfaces provided; do not change interfaces without a human decision.
3. Respect module boundaries: modules communicate only through interface packages.
4. Work only inside the current iteration scope described in `PLAN.md`.
5. Never commit to `main` or `develop`; work on a feature branch and open a PR.
6. Use only fictitious data, never real patient data or credentials.

## Definition of Done (per task)

- Code compiles and all tests pass in CI.
- At least one teammate approved the PR.
- The issue is linked and closed; the board is updated.
- Documentation, `CHANGELOG` and `DECISIONS.md` updated when relevant.
- No unresolved review comments.
