# Iteration 7 Page

**Transition** · **14/12/2026 → 15/12/2026** (re-planned by D-62 and [D-70](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md); delivery 15/12) · planned in v1.0: W51 · Integration and delivery, no new features

**Configuration:** CFG-07 · `1.0.0-rc.1` (release candidate, 14/12) → `1.0.0` · **Final** · product baseline (15/12) — see [Configurations and Releases](Configurations-and-Releases).

## Plan (D-70)

| When | Milestone |
|---|---|
| **14/12, 14:00** | Code freeze on `develop`: only the coverage tests ([#304](https://github.com/celianunez/2026-ISO2-A1.04/issues/304)), the CU-17 fix ([#294](https://github.com/celianunez/2026-ISO2-A1.04/issues/294)) and documentation before it |
| **14/12, 15:00** | `release/1.0.0-rc.1` cut from `develop`: POMs `1.0.0-rc.1`, coverage thresholds `0.75` / `0.60`, `CHANGELOG.md`, `DEPLOY-1.0.0-rc.1.md` |
| **14/12, 19:00** | RC gate: regression of the 26 use cases with the 4 roles from a clean clone, traceability 26/26, verified restore in `demo` |
| **14/12, 20:00** | `v1.0.0-rc.1` on `main` (pre-release), merged back into `develop` |
| **15/12, 10:00** | Documentation done: user guide, final quality audit with FCA and PCA, architecture check, final review of `DECISIONS.md` |
| **15/12, 11:00** | Wiki done, with the real hours of every member |
| **15/12, 12:00** | `release/1.0.0` → final gate → `v1.0.0` and `cfg-iter07` on `main` → GitHub Release → delivery |

After the freeze only fixes are merged (D-16). A defect found by the RC gate is a `bug` issue in milestone `1.0.0`, fixed on the release branch. The gates are not lowered to fit the date (D-17).

## Requirements

No new stories: the 26 stories are in CFG-06 `0.7.0-beta.1`. The exit criteria of CFG-07 (`scm-plan.md` §4.2, `sqa-plan.md` §5.2.1):

- **Release candidate:** code freeze; full regression green from a clean clone; traceability HU → CU → test 26/26; `CHANGELOG.md` complete; deployment guide; coverage of `domain` + `application` ≥ 75 % lines and ≥ 60 % branches.
- **Final:** no open critical or major defects; final quality audit, FCA and PCA recorded; wiki and self-assessment complete; restore documented; walkthrough with the 4 roles and the user guide.

## Tasks

| Issue | Task | Owner | Reviewer | Due |
|---|---|---|---|---|
| [#304](https://github.com/celianunez/2026-ISO2-A1.04/issues/304) | Tests for the RC coverage gate (75 % / 60 %): only `feedback.domain` is short (74.4 % lines) | Pablo | Carlos or David | 14/12, 14:00 |
| [#294](https://github.com/celianunez/2026-ISO2-A1.04/issues/294) | CU-17: reminder lead time in hours, format next to **Save** | Celia | Pablo or David | 14/12, 14:00 |
| [#295](https://github.com/celianunez/2026-ISO2-A1.04/issues/295) | Regression of the 26 use cases on the RC (4 roles) | Pablo, Alejandro, Celia | George | 14/12, 19:00 |
| [#296](https://github.com/celianunez/2026-ISO2-A1.04/issues/296) | Verified restore in `demo` on the RC | Carlos | David or Pablo | 14/12, 19:00 |
| [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298) | RC gate and final quality audit (FCA, PCA, Quality Report) | George | David | 14/12, 19:00 · 15/12, 10:00 |
| [#302](https://github.com/celianunez/2026-ISO2-A1.04/issues/302) | Release `1.0.0-rc.1` | David | Carlos or Pablo | 14/12, 20:00 |
| [#297](https://github.com/celianunez/2026-ISO2-A1.04/issues/297) | User guide for the four roles | Carlos, Orhan | David or Pablo | 15/12, 10:00 |
| [#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299) | Final architecture review | Alejandro | David or Carlos | 15/12, 10:00 |
| [#300](https://github.com/celianunez/2026-ISO2-A1.04/issues/300) | Final review of `DECISIONS.md` (28 decisions still *Proposed*) | David | Carlos or Pablo | 15/12, 10:00 |
| [#301](https://github.com/celianunez/2026-ISO2-A1.04/issues/301) | Final wiki: history, self-assessment, real hours, iteration pages | David, every member | Pablo or Carlos | 15/12, 11:00 |
| [#303](https://github.com/celianunez/2026-ISO2-A1.04/issues/303) | Release `1.0.0` and delivery | David | Carlos or Pablo | 15/12, 12:00 |

Milestone: [`1.0.0 · CFG-07 · Iteration 7`](https://github.com/celianunez/2026-ISO2-A1.04/milestone/7). Reviews follow D-36: Carlos, Pablo or David, never the author.

## Analysis

- Final review of `DECISIONS.md`: every decision has a status and a date ([#300](https://github.com/celianunez/2026-ISO2-A1.04/issues/300)).

**Created by:** David

## Design

- Final architecture review: implemented components against the architecture proposal v1.6 ([#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299)).

**Created by:** Alejandro

## Implementation

- Freeze features; only the coverage tests and the CU-17 fix before the freeze, and fixes of defects found by the RC gate after it.
- Release notes, final `CHANGELOG.md` and deployment guides of `1.0.0-rc.1` and `1.0.0`.

**Created by:** David (releases), Pablo, Alejandro and Celia (tests and regression), Carlos and Orhan (user guide), George (audit)

### Documentation of the iteration

Iteration 7 does not add a use case: it freezes the features, fixes the defects found in the Beta walkthrough, runs the full regression on the release candidate and packages the delivery `1.0.0`. The evidence of the RC gate lives in the issues of the iteration.

| Task | Issue | Evidence | Status |
|---|---|---|---|
| CU-17 fix: the reminder lead time accepts whole hours and explains the format next to **Save** | [#294](https://github.com/celianunez/2026-ISO2-A1.04/issues/294) | Client only (`static/cu-17/`, four new UI tests): PR [#308](https://github.com/celianunez/2026-ISO2-A1.04/pull/308), reviewed by Pablo and squash-merged into `develop` as [`f5639a9`](https://github.com/celianunez/2026-ISO2-A1.04/commit/f5639a917b9e566a1f6bed5b9bf230623469e463) on 14/12; the server, `IConfigurationService` and the stored format are unchanged (a fix, not new functionality, D-16). Verified live in the regression below | Done |
| Tests for the RC coverage gate (75 % lines, 60 % branches) | [#304](https://github.com/celianunez/2026-ISO2-A1.04/issues/304) | Tests only, no production code (D-70): PR [#307](https://github.com/celianunez/2026-ISO2-A1.04/pull/307), approved by Carlos and squash-merged into `develop` as [`2629aad`](https://github.com/celianunez/2026-ISO2-A1.04/commit/2629aad009f80b8bc3a227b8afa7b1b94e37e086) on 14/12; `mvn -B clean verify` green with the RC thresholds in 19/19 modules, and `mvn -B -pl radio-feedback -am verify` with the thresholds 0.75 / 0.60 green again on the merged `develop` | Done — issue #304 closed |
| Regression of the 26 use cases on the release candidate | [#295](https://github.com/celianunez/2026-ISO2-A1.04/issues/295) | Final pass of the administrator and admissions role (13 use cases, `admin01` and `admissions01`) on the published RC `5da63e2`: 101/101 API checks OK, plus the runs with the HCE and the SSO unavailable; the build of the clean clone is green with the RC gate (986 tests, 355/355 client) | Done — 26/26 use cases on the RC: patient (Celia, browser), physician (Carlos), administrator and admissions (Pablo); one minor defect, [#311](https://github.com/celianunez/2026-ISO2-A1.04/issues/311) |
| Verified database restore in `demo` | [#296](https://github.com/celianunez/2026-ISO2-A1.04/issues/296) | Four roles on the RC `5da63e2`: both SHA-256 match, all data and 23 audit entries recovered ([evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/296#issuecomment-7700661378)) | Done |
| Architecture check against proposal v1.6 | [#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299) | 19 modules, 29 REST routes, 17 interfaces and the dependency table match the RC ([evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/299#issuecomment-7700558200)) | Done, to be confirmed by Alejandro |
| RC gate | [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298) | PCA, FCA, PACS in `unavailable`/`timeout`/`error` with recovery, SSO and HCE unavailable, traceability 26/26 ([evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7703392283)); verdict by Carlos (D-36) | ✅ [PASS](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7704355020), 14/12; #311 minor |
| Release `1.0.0-rc.1` | [#302](https://github.com/celianunez/2026-ISO2-A1.04/issues/302) | `release/1.0.0-rc.1` from `develop` `54b75ef` (freeze), PR [#310](https://github.com/celianunez/2026-ISO2-A1.04/pull/310) into `main` (merge commit `ba6162b`), tag `v1.0.0-rc.1`, [pre-release](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0-rc.1) with `DEPLOY-1.0.0-rc.1.md`, back-merge [#312](https://github.com/celianunez/2026-ISO2-A1.04/pull/312) | ✅ Released 14/12; back-merge #312 merged (`fcfa84c`, merge commit) |
| CU-04 status stays at `Loading…` (minor defect of the RC regression) | [#311](https://github.com/celianunez/2026-ISO2-A1.04/issues/311) | One-line client fix with a regression test: PR [#313](https://github.com/celianunez/2026-ISO2-A1.04/pull/313) by Carlos, approved by David, squash-merged as `ade06ef` (14/12) | Done — issue #311 closed; in `1.0.0` |
| Final review of `DECISIONS.md` | [#300](https://github.com/celianunez/2026-ISO2-A1.04/issues/300) | The 28 decisions still *Proposed* (D-41 to D-61, D-63 to D-69) accepted with the PR that merged each one and its reviewer, checked against `1.0.0-rc.1`: PR [#314](https://github.com/celianunez/2026-ISO2-A1.04/pull/314) | Done — #314 merged (`0117fe8`), #300 closed |
| Final gate | [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298) | FCA and PCA by Pablo on `release/1.0.0` `21db8a0` ([evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7716592152)); first verdict [FAIL](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7716656341) (self-assessment and traceability matrix incomplete), fixed in the wiki | ✅ [PASS](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7717593680), 15/12, verdict by Carlos |
| Release `1.0.0` | [#303](https://github.com/celianunez/2026-ISO2-A1.04/issues/303) | `release/1.0.0` from `develop` `0117fe8`, PR [#315](https://github.com/celianunez/2026-ISO2-A1.04/pull/315) into `main` (merge commit `fbe46ff`), tags `v1.0.0` and `cfg-iter07`, [GitHub Release](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0) with `DEPLOY-1.0.0.md`, back-merge [#316](https://github.com/celianunez/2026-ISO2-A1.04/pull/316) | ✅ Released 15/12 |

**Regression evidence (Pablo, administrator and admissions).** Final pass on the published release candidate `release/1.0.0-rc.1`, commit [`5da63e2`](https://github.com/celianunez/2026-ISO2-A1.04/commit/5da63e28780421919f78cafb8d795869b8b9eed1) (`radio-app-1.0.0-rc.1.jar`), from a clean clone: `mvn -B clean verify` → BUILD SUCCESS, 986 tests, 0 failures, 0 errors, `ArchitectureTest` 2/2 (no ArchUnit violations), **RC coverage gate met in 19/19 modules** with the thresholds of the RC POM (line ≥ 0.75, branch ≥ 0.60); `node --test radio-app/src/test/js/*.test.mjs` → 355/355. The application runs with the `demo` profile, a fresh file H2 and the test-only clock fixture of the restore rehearsal; the flows are driven through the live REST API with the same session and CSRF handling as the web client. Every use case is walked through its main flow and at least one alternative or exception: CU-12 (HCE prefill, duplicate identifier, HCE unavailable), CU-13 (booking, slot already taken, patient refused), CU-14 (worklist, filter by room, professional assigned, patient refused), CU-15 (waiting list, justified priority, blank justification), CU-16 (report, CSV, period too long), CU-17 (48 h stored as `PT48H`, invalid value, role refused), CU-18 (role granted and revoked, unknown user), CU-19 (audit filters, reversed period), CU-20 (four roles, anonymous, user without a role, SSO unavailable), CU-21 (HCE status and recorded failure), CU-22 (statistics, CSV, period too long), CU-23 (type created, edited and deactivated, duplicate code, unknown code), CU-26 (change accepted and rejected). **13/13 use cases OK, no defect filed.** The RC changes against the preflight `56bc07a` are 0 files under `src/main` (the production code is the same), the POMs with the version and the RC coverage gate, the release notes and the user guide.

**Real hours.** 1 h with AI for the coverage tests (estimate 2 h without AI), logged in [#304](https://github.com/celianunez/2026-ISO2-A1.04/issues/304); 2 h with AI for the regression (estimate 2,5 h without AI), logged in [#295](https://github.com/celianunez/2026-ISO2-A1.04/issues/295). The fix of CU-17 is logged by its owner in [#294](https://github.com/celianunez/2026-ISO2-A1.04/issues/294).

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| – | 20 | 12 | ✅ Done (15/12) — RC `v1.0.0-rc.1` on 14/12 (#310); final gate PASS (#298); [`v1.0.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0) and `cfg-iter07` on `fbe46ff` (#315); milestone 7 closed with the delivery |
