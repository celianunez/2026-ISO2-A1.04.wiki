# 09) Version Control

<div class="meta"><span class="pill">Git Flow</span><span class="pill">SemVer 2.0.0</span><span class="pill">One version per repository</span><span class="pill">CFG per iteration</span></div>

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

- **Semantic Versioning 2.0.0**: `MAJOR.MINOR.PATCH[-label.n]`. While the product is `0.y.z` the API
  is not considered stable; `1.0.0` is the delivered product.
- **One version for the whole repository until `1.0.0`** (D-15). The parent POM sets it once and every
  module inherits it. All modules are deployed together (one Spring Boot application, D-01), so 18
  versions and 18 changelogs would multiply the release work without adding information.
- What we keep from per-module versioning: **one `CHANGELOG.md`** with the entries grouped by module,
  and the matrix below, which records in which configuration each module appears and changes.
- `MINOR` grows with every iteration, `PATCH` for fixes of a released version, and the milestones carry
  a pre-release label: `0.3.0-alpha.1`, `0.4.0-alpha.2`, `0.7.0-beta.1`, `1.0.0-rc.1` (D-16).
- Every iteration ends with a **configuration** `CFG-0N`, released to `main` and tagged there
  `v<version>` and `cfg-iter0N` (D-40); the labels (alpha, beta…) only mark the milestones. Map, exit criteria, environments and rollback:
  [Configurations and Releases](Configurations-and-Releases).
- The intermediate versions are planned in advance as GitHub milestones, which is what the course asks for.

## Version matrix

Modules of D-13 (17 components + `radio-app`). A module is created by the iteration that needs it:
*empty folders are not progress.* `~` = changed in that configuration.

| Module | Component | Stories | Appears in | Changes in | Current | Tag |
|---|---|---|---|---|---|---|
| `sescam-parent` | Parent POM, dependency and plugin management | – | CFG-00 | every CFG | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `module-a`, `module-b` | Configuration test (replaced by the `radio-*` modules) | – | CFG-00 | removed in CFG-01 | `0.1.0` (last) | `v0.1.0`, `cfg-iter00` |
| `radio-common` | Shared kernel: `Role`, `UserRef`, `CurrentUser`, exceptions (D-27, not a component) | – | CFG-01 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-auth` | Identity and access | HU-18, HU-20 | CFG-01 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-sso-adapter` | SSO adapter + simulator | HU-20 | CFG-01 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-audit` | Audit (append-only) | HU-19 | CFG-01 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-configuration` | System parameters | HU-17 | CFG-01 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-catalogue` | Test catalogue and guides | HU-23, HU-05 | CFG-01 | ~ CFG-06 | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-app` | Composition root and UI (not a component) | – | CFG-01 | every CFG | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-hce-adapter` | HCE / admission adapter + simulator | HU-21 | CFG-02 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-patient` | Patients | HU-12, HU-21 | CFG-02 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-request` | Diagnostic requests (owns the status) | HU-06, HU-07, HU-08, HU-05, HU-15 | CFG-02 | ~ CFG-04, ~ CFG-05, ~ CFG-06 | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-scheduling` | Scheduling, worklists, waiting list | HU-13, HU-01, HU-26, HU-14, HU-15, HU-08 | CFG-02 (`api` only) · implemented in CFG-03 | ~ CFG-04, ~ CFG-05, ~ CFG-06 | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-notification` | Notifications (+ email/push channel) | HU-02 | CFG-02 (`api` only) · implemented in CFG-03 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-jobs` | Job scheduler (the timer) | HU-02, HU-07 | CFG-02 (packages only) · implemented in CFG-03 | ~ CFG-05 | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-execution` | Exam execution | HU-10 | CFG-04 | ~ CFG-05, ~ CFG-06 | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-report` | Diagnostic reports and history | HU-09, HU-03 | CFG-04 | ~ CFG-05, ~ CFG-06 | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-image` | Image access | HU-25, HU-24 | CFG-04 | ~ CFG-06 | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-pacs-adapter` | RIS/PACS adapter + simulator | HU-24 | CFG-04 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-feedback` | Incidents and surveys | HU-04 | CFG-06 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| `radio-metrics` | Metrics and statistics | HU-11, HU-16, HU-22 | CFG-06 | – | `0.7.0-beta.1` | [`cfg-iter06`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter06) |
| **Delivery** | Integrated build | 26 stories | – | – | **`1.0.0`** (planned) | `v1.0.0` |

The matrix is updated at every configuration by the configuration manager. Last update: CFG-06 (14/12/2026), the Beta baseline, released as [`v0.7.0-beta.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.7.0-beta.1) ([#291](https://github.com/celianunez/2026-ISO2-A1.04/pull/291)). `radio-feedback` (CU-04) and `radio-metrics` (CU-11, CU-16 and CU-22) appear. `radio-catalogue` (clinical guides, CU-05), `radio-request` (follow-up calendar and ownership lookup, D-67), `radio-scheduling` (appointment ownership lookup, D-69), `radio-execution`, `radio-report` and `radio-image` (ownership checks, D-67) and `radio-app` (pages of CU-04, CU-05, CU-11, CU-16 and CU-22) change. After the back-merge ([#292](https://github.com/celianunez/2026-ISO2-A1.04/pull/292)), `develop` moves to `0.8.0-SNAPSHOT` in a PR of its own ([#293](https://github.com/celianunez/2026-ISO2-A1.04/pull/293)) and milestone 6 is closed; the next configuration is CFG-07 `1.0.0`.

## Commit convention

- English, imperative mood: `type(scope): summary`.
- Types: `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `ci`, `chore`.
- Examples: `feat(scheduling): add free-slot search`, `test(cu03): cover cancellation of a past appointment`.
- The issue number goes in the body or footer (`Refs #12`, `Closes #12`).

## Release procedure

The same for every configuration, internal or milestone (D-40, `scm-plan.md` §4.3):

1. Create `release/x.y.z[-label.n]` from `develop`; freeze features.
2. Update the version, the `CHANGELOG.md` and the version matrix on this page; at a milestone configuration, also raise the coverage thresholds to the gate of the label.
3. Run the full build, the regression tests and the audits (only the physical one at an internal configuration).
4. Merge into `main`, tag `v<x.y.z[-label.n]>` and `cfg-iter0N` on the merge commit, and merge back into `develop`.
5. Set the next `SNAPSHOT` on `develop` from a branch of its own, publish the release notes and move the milestone to *closed*.

## Current state

| Item | State |
|---|---|
| Branches in the repository | `main`, `develop`, `release/*` and one `feature/<issue>-…` branch per issue |
| Tags | `v0.1.0` and `cfg-iter00` (CFG-00) · `cfg-iter01` (CFG-01, 30/11/2026, on `d6acd9c`) · [`v0.2.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.2.0) (CFG-01 on `main`, `feb294e`, 30/11/2026, D-40) · [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1) and `cfg-iter02` (CFG-02 · Alpha 1 on `main`, `70a3d64`, 02/12/2026) · [`v0.4.0-alpha.2`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.4.0-alpha.2) and `cfg-iter03` (CFG-03 · Alpha 2 on `main`, `157d896`, 04/12/2026) · [`v0.5.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.5.0) and `cfg-iter04` (CFG-04 · internal on `main`, `3aa36f4`, 07/12/2026) · [`v0.6.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.6.0) and `cfg-iter05` (CFG-05 · internal on `main`, `cdb8afe`, 12/12/2026) · [`v0.7.0-beta.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.7.0-beta.1) and `cfg-iter06` (CFG-06 · Beta on `main`, `bed5142`, 14/12/2026) |
| Protected branches | ✅ `main` and `develop` |
| Version matrix | ✅ Updated at CFG-02 (above) |
| Configuration map | ✅ [Configurations and Releases](Configurations-and-Releases) |
| Release rehearsal (`release/0.1.0`) | ✅ Done in Iteration 0 (`v0.1.0`) |

## Documentation

The reference wiki keeps the version matrix as an attached spreadsheet. We keep it as the table
above so it is readable in the wiki and reviewable in a pull request; the file
`Version.Control.xlsx` can be attached here later if the team wants the spreadsheet as well.

## Related pages

- [Development Workflow](Development-Workflow) — branch protection, review and merge rules.
- [07) Iterations](07%29-Iterations) — which iteration produces which version.
- [10) Project History](10%29-Project-History) — when each milestone happened.
- [Configurations and Releases](Configurations-and-Releases) — configuration map, labels, environments and rollback.
