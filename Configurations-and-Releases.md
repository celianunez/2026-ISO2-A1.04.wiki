# Configurations and Releases

<div class="meta"><span class="pill">CFG-00 … CFG-07</span><span class="pill">Alpha · Beta · RC · Final</span><span class="pill">Rollback by tag</span></div>

This page answers three questions: **what exactly does each iteration produce** (its minimum
configuration), **when is a version alpha, beta or final**, and **how is a configuration deployed and
recovered**. The full procedure is in `docs/plans/scm-plan.md` §3.1.4, §4.2–§4.5 of the repository;
the decisions are D-15, D-16 and D-18 in `DECISIONS.md`.

## What a configuration is

A **configuration** is the exact set of configuration items, with their version, that an iteration
builds. Every iteration ends with one, called **CFG-0N**, identified by the annotated tag
**`cfg-iter0N`** on its merge commit into `main`, whose version has no `SNAPSHOT` (D-40). It is the *minimum*
configuration because it contains only what that iteration needs to build, pass its gates and be
deployed.

The repository has **one version** for all modules until `1.0.0` (D-15), so a configuration is
described by that version **plus the list of modules that exist and that changed**.

## Map of configurations

| CFG | Iteration | Version | Modules added (+) or changed (~) | Resulting configuration | Label |
|---|---|---|---|---|---|
| **CFG-00** | [0](Iteration-00) | `0.1.0` | parent POM, `module-a`, `module-b`, CI, templates | configuration test only | internal · functional baseline · `v0.1.0` |
| **CFG-01** | [1](Iteration-01) | `0.2.0` | + `radio-common`, `radio-auth`, `radio-sso-adapter`, `radio-audit`, `radio-configuration`, `radio-catalogue`, `radio-app`; − `module-a`, `module-b` (configuration test) | 5 components + app | internal · ✅ [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) |
| **CFG-02** | [2](Iteration-02) | `0.3.0-alpha.1` | + `radio-hce-adapter`, `radio-patient`, `radio-request`; + `radio-notification`, `radio-scheduling`, `radio-jobs` with their `api` only (iteration 3 contracts #116, used by CU-06-S) | 8 components + app (+ 3 contracts without implementation) | 🅰 **Alpha 1** · ✅ [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1) |
| **CFG-03** | [3](Iteration-03) | `0.4.0-alpha.2` | ~ `radio-scheduling`, `radio-notification`, `radio-jobs` (implementation; their `api` comes in CFG-02) | 11 components + app | 🅰 **Alpha 2** · architecture baseline |
| **CFG-04** | [4](Iteration-04) | `0.5.0` | + `radio-execution`, `radio-report`, `radio-image`, `radio-pacs-adapter` | 15 components + app | internal (beta in progress) |
| **CFG-05** | [5](Iteration-05) | `0.6.0` | ~ `radio-request`, `radio-scheduling`, `radio-report`, `radio-jobs` | 15 components + app | internal ✅ [`cfg-iter05`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter05) |
| **CFG-06** | [6](Iteration-06) | `0.7.0-beta.1` | + `radio-feedback`, `radio-metrics`; ~ `radio-catalogue`, `radio-request`, `radio-scheduling`, `radio-execution`, `radio-report`, `radio-image` | **17 components + app** | 🅱 **Beta** · beta baseline · ✅ [`v0.7.0-beta.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.7.0-beta.1) |
| **CFG-07** | [7](Iteration-07) | `1.0.0-rc.1` → `1.0.0` | none added; fixes only (code freeze) | 17 components + app | 🏁 **Release candidate** ✅ [`v1.0.0-rc.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0-rc.1) → ✅ **Final** [`v1.0.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0) · product baseline |

How to read it: the first alpha exists at the end of W46 (CFG-02), the architecture is frozen at the
end of W47 (CFG-03), the beta at the end of W50 (CFG-06) and the final version on 15/12/2026 (CFG-07).
Between labels, every configuration is still built, tested, deployable to `test` and released to
`main` (D-40); the label only marks the milestone.

## Release labels and exit criteria

A label is given **when its exit criteria are met, not when its date arrives** (D-16). If a
configuration does not meet them, it stays internal, the label moves to the next configuration and
the reason is written in the minutes and in [10) Project History](10%29-Project-History). The
quality thresholds of each label (coverage, traceability, defects…) are the release gates of
[08) Quality Report](08%29-Quality-Report).

| Label | Configuration | Exit criteria (all of them) |
|---|---|---|
| **Alpha 1** | CFG-02 · `0.3.0-alpha.1` | Login with the simulated SSO and role; roles, audit, configuration and catalogue working; a patient registered from the simulated HCE and a test prescribed, **end to end through `radio-app`**; HCE simulator failure handled without blocking |
| **Alpha 2** | CFG-03 · `0.4.0-alpha.2` | + booking without overlaps, reschedule/cancel, patient self-service and notifications: *prescribe → book → notify* end to end; `api` contracts of the 11 modules frozen (architecture baseline) |
| **Beta** | CFG-06 · `0.7.0-beta.1` | All 26 stories with their acceptance tests; every adapter tested with its simulator failing; database restore rehearsed; walkthrough with the 4 roles. **From here, no new functionality**: only fixes (`0.7.x`) |
| **Release candidate** | CFG-07 · `1.0.0-rc.1` | Code freeze; full regression green from a clean clone; traceability HU → CU → test 26/26; `CHANGELOG.md` complete; deployment guide written |
| **Final** | CFG-07 · `1.0.0` | Release candidate without critical or major defects; final quality audit and configuration audits recorded; wiki and self-assessment complete |

## How a configuration is closed

Every configuration follows the same release procedure and ends in `main` (D-40); the label only
changes the audits, the coverage gate and the deployment guide.

| | Internal configuration (CFG-01, 04, 05) | Milestone configuration (CFG-00, 02, 03, 06, 07) |
|---|---|---|
| Branch | `release/x.y.z` from `develop` | `release/x.y.z[-label.n]` from `develop` |
| Version | Remove `SNAPSHOT`; coverage thresholds of the last release | Set the release version and raise the coverage thresholds to the gate of the label |
| Audit | Physical configuration audit | Functional **and** physical configuration audits |
| Tag | `vX.Y.Z` + `cfg-iter0N` on `main` | `vX.Y.Z[-label.n]` + `cfg-iter0N` on `main` |
| Publication | GitHub Release (*pre-release*), `CHANGELOG.md` and the version matrix of [09) Version Control](09%29-Version-Control) | GitHub Release (*pre-release* before `1.0.0`) + `DEPLOY-<version>.md` |
| Afterwards | Merge back into `develop`; next `SNAPSHOT` on `develop` | Merge back into `develop`; next `SNAPSHOT` on `develop` |

## Environments

| Environment | Database | What runs there | Who uses it |
|---|---|---|---|
| `dev` | H2 in memory + fictitious seed data | Current `SNAPSHOT` of a feature branch | The author |
| `ci` | H2 in memory | Every PR and every push to `develop` (`mvn -B verify`) | GitHub Actions |
| `test` | H2 file + seed data | The last `cfg-iter0N` tag | Reviewers; the team at the Friday review |
| `alpha` | H2 file + copy per configuration | `v0.3.0-alpha.1`, `v0.4.0-alpha.2` | Whole team: internal demo, partial acceptance tests |
| `beta` | H2 file + copy + restore rehearsed | `v0.7.0-beta.1` (and `0.7.x` fixes) | Simulated SESCAM scenario with the 4 roles |
| `demo` | Database chosen in P-04 + copy + verified restore | `v1.0.0-rc.1`, `v1.0.0` | Final delivery and presentation |

The database is still the open point P-04 (H2 for development, PostgreSQL or MySQL proposed for the
demo); the procedures below do not change with it.

## Deployment

1. `git checkout <tag>` (`cfg-iter0N` or `vX.Y.Z…`) on a clean clone.
2. `mvn -B clean verify` — the same gates as the CI.
3. `java -jar radio-app/target/radio-app-<version>.jar --spring.profiles.active=<environment>`; the
   profile chooses the simulators or the real adapters (D-08).
4. Smoke test: log in with each role and open the main screen of the iteration.

Every milestone release publishes **`DEPLOY-<version>.md`** with the tag, the commit, the exact list
of modules and dependencies (`mvn dependency:list`), the profile and the database copy used. It is
the checklist of the physical audit.

## Rollback

If a configuration fails in an environment, the previous one is deployed again:

```bash
git checkout cfg-iter0<N-1>
mvn -B clean verify
java -jar radio-app/target/radio-app-<version>.jar --spring.profiles.active=<environment>
# restore the database copy saved with that configuration
```

The failure becomes a `bug` issue. The fix comes as a new configuration, or as a `hotfix/*` branch for
a released version (`0.7.1`, `1.0.1`). **A tag is never moved.**

## Current state

| Item | State |
|---|---|
| CFG-00 · `v0.1.0` | ✅ Tagged `v0.1.0` and `cfg-iter00` on `main` |
| CFG-01 · `0.2.0` | ✅ Tagged `cfg-iter01` on `develop` (`d6acd9c`, 30/11/2026) after the physical audit ([#96](https://github.com/celianunez/2026-ISO2-A1.04/pull/96)) and the [quality gate](08%29-Quality-Report#gate-of-cfg-01--020--internal) · ✅ merged into `main` ([#104](https://github.com/celianunez/2026-ISO2-A1.04/pull/104)) and tagged [`v0.2.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.2.0) on `feb294e` (D-40) |
| CFG-02 · `0.3.0-alpha.1` | ✅ [Alpha 1 gate](08%29-Quality-Report#gate-of-cfg-02--030-alpha1--alpha-1) passed (02/12/2026) · FCA and PCA in [#128](https://github.com/celianunez/2026-ISO2-A1.04/pull/128), merged into `main` and tagged [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1) and `cfg-iter02` on `70a3d64` · back-merge into `develop` [#129](https://github.com/celianunez/2026-ISO2-A1.04/pull/129) |
| CFG-03 · `0.4.0-alpha.2` | ✅ [Alpha 2 gate](08%29-Quality-Report#gate-of-cfg-03--040-alpha2--alpha-2) passed (04/12/2026) · FCA and PCA in [#164](https://github.com/celianunez/2026-ISO2-A1.04/pull/164), merged into `main` and tagged [`v0.4.0-alpha.2`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.4.0-alpha.2) and `cfg-iter03` on `157d896` · back-merge into `develop` [#165](https://github.com/celianunez/2026-ISO2-A1.04/pull/165) |
| CFG-04 · `0.5.0` | ✅ Internal configuration: physical audit (PCA) in [#191](https://github.com/celianunez/2026-ISO2-A1.04/pull/191), merged into `main` and tagged [`v0.5.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.5.0) and `cfg-iter04` on `3aa36f4` (07/12/2026) · back-merge into `develop` [#192](https://github.com/celianunez/2026-ISO2-A1.04/pull/192) · `0.6.0-SNAPSHOT` on `develop` [#193](https://github.com/celianunez/2026-ISO2-A1.04/pull/193) |
| CFG-05 · `0.6.0` | ✅ Internal configuration: release [#245](https://github.com/celianunez/2026-ISO2-A1.04/pull/245), merged into `main` and tagged [`v0.6.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.6.0) and `cfg-iter05` on `cdb8afe` (12/12/2026) · back-merge into `develop` [#246](https://github.com/celianunez/2026-ISO2-A1.04/pull/246) · `0.7.0-SNAPSHOT` on `develop` [#247](https://github.com/celianunez/2026-ISO2-A1.04/pull/247) |
| CFG-06 · `0.7.0-beta.1` | ✅ [Beta gate](https://github.com/celianunez/2026-ISO2-A1.04/issues/267) passed (14/12/2026; FCA, PCA, adapters failing, 26 use cases with the 4 roles, restore rehearsal [#266](https://github.com/celianunez/2026-ISO2-A1.04/issues/266)) · release [#291](https://github.com/celianunez/2026-ISO2-A1.04/pull/291), merged into `main` and tagged [`v0.7.0-beta.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.7.0-beta.1) and `cfg-iter06` on `bed5142` (14/12/2026) · back-merge into `develop` [#292](https://github.com/celianunez/2026-ISO2-A1.04/pull/292) · `0.8.0-SNAPSHOT` on `develop` [#293](https://github.com/celianunez/2026-ISO2-A1.04/pull/293) |
| CFG-07 · `1.0.0-rc.1` | ✅ [RC gate](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7704355020) passed (14/12/2026; FCA, PCA, PACS failing in 3 modes and SSO/HCE unavailable, 26 use cases with the 4 roles [#295](https://github.com/celianunez/2026-ISO2-A1.04/issues/295), restore [#296](https://github.com/celianunez/2026-ISO2-A1.04/issues/296), architecture [#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299); open defect [#311](https://github.com/celianunez/2026-ISO2-A1.04/issues/311) accepted as minor) · release [#310](https://github.com/celianunez/2026-ISO2-A1.04/pull/310), merged into `main` and tagged [`v1.0.0-rc.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0-rc.1) on `ba6162b` (14/12/2026; `cfg-iter07` goes on the final `v1.0.0`, D-70) · back-merge into `develop` [#312](https://github.com/celianunez/2026-ISO2-A1.04/pull/312) · no SNAPSHOT step (D-70) |
| CFG-07 · `1.0.0` | ✅ [Final gate](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7717593680) passed (15/12/2026; FCA and PCA by Pablo on `21db8a0`, verdict by Carlos; wiki and self-assessment complete) · release [#315](https://github.com/celianunez/2026-ISO2-A1.04/pull/315), merged into `main` and tagged [`v1.0.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0) and `cfg-iter07` on `fbe46ff` (15/12/2026) · back-merge into `develop` [#316](https://github.com/celianunez/2026-ISO2-A1.04/pull/316) |
| Tags `cfg-iter0N` | `cfg-iter00`, `cfg-iter01`, `cfg-iter02`, `cfg-iter03`, `cfg-iter04`, `cfg-iter05`, `cfg-iter06`, `cfg-iter07` |
| Tags `vX.Y.Z` (D-40) | `v0.1.0`, `v0.2.0`, `v0.3.0-alpha.1`, `v0.4.0-alpha.2`, `v0.5.0`, `v0.6.0`, `v0.7.0-beta.1`, `v1.0.0-rc.1`, `v1.0.0` · GitHub Releases [`v0.2.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.2.0), [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1), [`v0.4.0-alpha.2`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.4.0-alpha.2), [`v0.5.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.5.0), [`v0.6.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.6.0), [`v0.7.0-beta.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.7.0-beta.1), [`v1.0.0-rc.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0-rc.1) (*pre-release*) and [`v1.0.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0) (*latest*) |
| `DEPLOY-<version>.md` | `DEPLOY-0.1.0.md`, [`DEPLOY-0.3.0-alpha.1.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.3.0-alpha.1/docs/releases/DEPLOY-0.3.0-alpha.1.md), [`DEPLOY-0.4.0-alpha.2.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.4.0-alpha.2/docs/releases/DEPLOY-0.4.0-alpha.2.md), [`DEPLOY-0.7.0-beta.1.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.7.0-beta.1/docs/releases/DEPLOY-0.7.0-beta.1.md), [`DEPLOY-1.0.0-rc.1.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v1.0.0-rc.1/docs/releases/DEPLOY-1.0.0-rc.1.md), [`DEPLOY-1.0.0.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v1.0.0/docs/releases/DEPLOY-1.0.0.md); internal configurations have none |

## Related pages

- [09) Version Control](09%29-Version-Control) — branches, SemVer and the version matrix.
- [07) Iterations](07%29-Iterations) — the stories of each iteration.
- [08) Quality Report](08%29-Quality-Report) — the quality gate of each label.
- [04) Agenda](04%29-Agenda) — the dates of each milestone.
