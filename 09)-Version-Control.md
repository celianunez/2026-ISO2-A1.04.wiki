# 09) Version Control

<div class="meta"><span class="pill">Git Flow</span><span class="pill">SemVer 2.0.0</span><span class="pill">One version per module</span></div>

Version control is part of the evidence for the delivery: branches, pull requests, tags and the
version matrix show how the system was built. The operational rules (who reviews, how a PR is
merged, what blocks a merge) are in [Development Workflow](Development-Workflow).

## Branching model

| Branch | Purpose | Created from | Merged into |
|---|---|---|---|
| `main` | Released, tagged versions only | – | – |
| `develop` | Integration of finished work | `main` | `release/*` |
| `feature/<issue-id>-<short-name>` | One iteration or one task | `develop` | `develop` (via PR) |
| `release/<x.y.z>` | Stabilisation of a release | `develop` | `main` and `develop` |
| `hotfix/<x.y.z>` | Urgent fix on a release | `main` | `main` and `develop` |

`main` and `develop` are protected: no direct pushes, at least one approving review and a green
CI before merge. Feature branches are short-lived and deleted after merge.

## Versioning

- **Semantic Versioning 2.0.0** per Maven module: `MAJOR.MINOR.PATCH`.
- `MAJOR` changes when the public interface breaks, `MINOR` when a use case is added, `PATCH` for
  fixes that do not change the contract.
- Each module has its own version and its own `CHANGELOG.md`; the parent POM pins the version of
  every module so they cannot drift.
- Releases are cut from `release/x.y.z`, merged into `main` and tagged as `v<x.y.z>`.
- The intermediate versions are planned in advance as milestones (for example
  *Scheduling module v1.3.0*), which is what the course asks for.

## Version matrix

| Module | Scope | Planned first version | Current | Tag |
|---|---|---|---|---|
| `sescam-parent` | Parent POM, dependency and plugin management | 0.1.0 | – | – |
| `radio-api` | Interfaces and shared data classes | 0.1.0 | – | – |
| `radio-patients` | Patients, users and roles | 0.1.0 | – | – |
| `radio-catalogue` | Test types, orders and follow-up protocols | 0.1.0 | – | – |
| `radio-scheduling` | Slots, bookings, waiting lists, worklists | 0.1.0 | – | – |
| `radio-reports` | Reports, incidents and surveys | 0.1.0 | – | – |
| `radio-integration` | SSO, HCE and RIS/PACS adapters plus notifications | 0.1.0 | – | – |
| `radio-app` | Composition root and user interface | 0.1.0 | – | – |
| **Delivery** | Integrated build | **1.0.0** | – | – |

The matrix is updated at every release. A module that does not exist yet is planned, not created:
*empty folders are not progress.*

## Commit convention

- English, imperative mood: `type(scope): summary`.
- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `ci`, `chore`.
- Examples: `feat(scheduling): add free-slot search`, `test(cu03): cover cancellation of a past appointment`.
- The issue number goes in the body or footer (`Refs #12`, `Closes #12`).

## Release procedure

1. Create `release/x.y.z` from `develop`; freeze features.
2. Update the version, the `CHANGELOG.md` and the version matrix on this page.
3. Run the full build and the regression tests.
4. Merge into `main`, tag `v<x.y.z>`, and merge back into `develop`.
5. Publish the release notes and move the milestone to *closed*.

## Current state

| Item | State |
|---|---|
| Branches in the repository | `main`, `develop` and feature branches from the first weeks |
| Tags | None yet |
| Protected branches | ❌ Not configured |
| Version matrix | 🟡 Planned only |
| Release rehearsal (`release/0.1.0`) | ❌ Pending Iteration 0 |

## Documentation

The reference wiki keeps the version matrix as an attached spreadsheet. We keep it as the table
above so it is readable in the wiki and reviewable in a pull request; the file
`Version.Control.xlsx` can be attached here later if the team wants the spreadsheet as well.

## Related pages

- [Development Workflow](Development-Workflow) — branch protection, review and merge rules.
- [07) Iterations](07%29-Iterations) — which iteration produces which version.
- [10) Project History](10%29-Project-History) — when each milestone happened.
