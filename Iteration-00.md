# Iteration 0 Page

**Inception** · Week W44 (26/10/2026 → 01/11/2026) · closed 10/11/2026 (`0.1.0`) · Enabling work, no business feature

**Configuration:** CFG-00 · `0.1.0` · functional baseline `v0.1.0` — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

The inception iteration builds the skeleton, the CI pipeline and the workflow, and proves them
with the configuration test.

- Parent POM, Java 17, UTF-8, JUnit 5, Surefire, JaCoCo and the enforcer.
- `module-a` (interface in `api`) and `module-b` (uses only that interface) with their tests and `ArchitectureTest` (D-14): the configuration test.
- `.github/workflows/ci.yml` running `mvn -B verify` on every pull request.
- `DECISIONS.md`, `CHANGELOG.md`, `README.md` and this wiki (`AGENTS.md`, `CONTEXT.md`, `PLAN.md` when the agent is first used, Iteration 1).
- Branch protection enabled and verified with a negative test.

## Analysis

- Map the 26 user stories to their 26 use cases, one per FR (D-23) ([01) Requirements](01%29-Requirements), [02) Use Cases](02%29-Use-Cases)).
- Group the stories into blocks and iterations ([07) Iterations](07%29-Iterations)).

**Created by:** the whole team

## Design

- Choose the repository layout and agree the conventions of [Module Structure](Module-Structure).
- Approve the architecture baseline in [Architecture](Architecture).

**Created by:** the whole team

## Implementation

See [Configuration Test](Configuration-Test) for the build steps, the parent POM, the CI workflow
and the release rehearsal.

**Created by:** the whole team

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| – | 40 | 24 | Not started |
