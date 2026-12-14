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

*In progress.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| – | 20 | 12 | In progress (D-70) |
