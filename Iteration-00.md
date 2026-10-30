# Iteration 00

<div class="meta"><span class="pill">Inception</span><span class="pill">Week W44</span><span class="pill">Iteration 0</span><span class="pill">Enabling work</span><span class="pill">40 h without AI</span></div>

Week W44 · 2026-10-26 → 2026-11-01

The inception iteration builds the skeleton, the CI pipeline and the workflow, and proves
them with the configuration test. It delivers **no business feature**.

## Requirements

Enabling work taken from the workflow plan and the project structure proposal.

- Parent POM, Java 17, UTF-8, JUnit 5, Surefire and the Maven Wrapper.
- `radio-api` plus one slice module that delivers one use case end to end with its test.
- `.github/workflows/ci.yml` running `mvn -B verify` on every pull request.
- `AGENTS.md`, `CONTEXT.md`, `PLAN.md`, `DECISIONS.md`, `README.md` and this wiki.
- Branch protection enabled and verified with a negative test.

## Analysis and design

- Choose the repository layout: central `radio-api` module or one `api` package per module.
- Agree the naming, formatting and dependency rules of [Module Structure](Module-Structure).
- Approve the architecture baseline in [Architecture](Architecture).

## Implementation

See [Configuration Test](Configuration-Test) for the step-by-step build, the parent POM, the
CI workflow and the release rehearsal.

### Definition of Done

- ☐ `mvn -B verify` is green on all six machines and in CI.
- ☐ Direct pushes to `main` and `develop` are rejected.
- ☐ A failing build blocks the merge button.
- ☐ Issue → branch → PR → review → merge → closed issue → board update works end to end.
- ☐ Tag `v0.1.0` exists on `main`.

## Effort and status

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| – | 40 | 24 | Not started |

**Created by:** the whole team · **Reviewed by:** repository coordinator
