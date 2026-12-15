# 08) Quality Report

<div class="meta"><span class="pill">ISO/IEC 25010</span><span class="pill">5 characteristics</span><span class="pill">Gates per release</span><span class="pill">Last gate: CFG-07 (final, 15/12/2026)</span></div>

This page reports the quality of the product against **ISO/IEC 25010**. It states which
characteristics we prioritise, which sub-characteristics we measure, how we measure them and what
the evidence is. It is updated at the end of every iteration; the last recorded measurement is the
[final gate of CFG-07](#gate-of-cfg-07--100--final-release) (Iteration 7, 15/12/2026, `release/1.0.0`), after the
[release candidate gate](#gate-of-cfg-07--100-rc1--release-candidate) (14/12/2026, `5da63e2`). The final gate on `release/1.0.0` (`21db8a0`) passed on 15/12/2026: FCA and PCA by Pablo ([evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7716592152)), verdict by Carlos ([PASS](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7717593680), after a first [FAIL](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7716656341) on the wiki).

The testing side (levels, test cases, how to run them) is in [12) Testing](12%29-Testing).

## Selected characteristics

| Characteristic | Priority | Why it matters in this project |
|---|---|---|
| Functional suitability | High | The system is only useful if it does what the 26 stories say. Missing or wrong behaviour is the most visible failure |
| Security | High | We handle health data and four roles. Confidentiality, authenticity and accountability are non-negotiable |
| Maintainability | High | An AI agent writes code from our contracts; modularity, testability and clear interfaces are what keep it correct |
| Reliability | Medium | The system depends on external systems (HCE, RIS/PACS) and a timer. Failures must degrade, not break |
| Compatibility | Medium | Client and server exchange data through agreed rules; the same rules must survive replacing a simulator with the real system |

**Not prioritised for now:** usability, performance efficiency, portability. They are not ignored,
but they are not the criteria for the first quality reviews.

## 1. Functional suitability

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Functional completeness | Stories implemented / stories planned (26) | Iteration index in [07) Iterations](07%29-Iterations) | 26 / 26 (all stories delivered through CFG-06; regression confirmed on the CFG-07 RC) |
| Functional correctness | Acceptance tests passing / acceptance tests written | CI run, Surefire report | ✅ 986 / 986 Java + 355 / 355 client on the RC `5da63e2` (clean clone, `mvn -B clean verify` + `node --test`) |
| Functional appropriateness | Each use case traces to a story and a component | [02) Use Cases](02%29-Use-Cases), [Architecture](Architecture) | 26 / 26 traced (1 FR : 1 CU, D-23) |

**How it is verified:** at least one acceptance test per use-case flow (main, alternative,
exception). The test name references the use case and the requirement, for example
`cu01_cancelAppointment_rejectsPastAppointment` (server part CU-01-S).

## 2. Security

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Confidentiality | Access denied when the role lacks permission | Permission tests per role | ✅ Forbidden-role tests on the role-restricted endpoints; O3 closed at CFG-02 (#99) and maintained since |
| Authenticity | Every request has a valid session | Fake SSO login tests | ✅ `AuthControllerTest.everyApiEndpointNeedsASession`, `LoginFlowIT` |
| Accountability | Every access to clinical data is audited | CU-19-S tests, audit log | ✅ CU-19; role changes, logins and catalogue and configuration changes audited (no clinical data until It 2) |
| Integrity | No real data, credentials or secrets in the repository | Review checklist, secret scan | ✅ Policy defined |

**How it is verified:** permissions are tested per role on the server (not only in the UI); the
simulated SSO rejects missing or invalid sessions; the review checklist blocks any commit with
real patient data, passwords or secrets. This is a hard gate, not a metric.

## 3. Maintainability

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Modularity | Imports across module boundaries and cycles | `ArchitectureTest` (ArchUnit) in `mvn -B verify` | ✅ Configured (0 violations) |
| Testability | Line coverage on domain and service code | JaCoCo report | 97.6 % lines / 85.8 % branches (`domain` + `application`, CFG-04, last measured); RC gate raised thresholds to 75 % / 60 % and `mvn -B clean verify` met them on `5da63e2` (19/19 modules) |
| Modifiability | Time to change a contract without breaking others | Review notes, number of modules touched per PR | Not measured |
| Analysability | Every public API type has a Javadoc sentence | Review checklist | ✅ Rule defined |

**How it is verified:** modules communicate only through `api` packages; `ArchitectureTest` fails the
build when a class uses another module outside its `api` package or when two modules depend on each
other (D-03, D-05, D-14). Coverage is report-only in Iteration 0 and then grows with each release, up
to **≥ 70 % of lines at the beta and ≥ 75 % at the final** on domain and application code (release
gates below, D-17); the JaCoCo `check` fails the build below the threshold.

## 4. Reliability

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Fault tolerance | The system keeps working when an external system fails | Simulator that crashes or times out | ✅ SSO, HCE and PACS verified in `unavailable`, `timeout` and `error` modes with recovery to `up` (CFG-06 gate, [#267](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7684623569); re-confirmed on the RC by the regression) |
| Recoverability | The failed operation can be retried without corrupting data | Integration tests on the adapter | Not measured |
| Availability of the core path | The report can be written with the PACS down (HU-25) | Acceptance test | Not measured |

**How it is verified:** every adapter has a simulator that can be told to fail. The rule is that a
failure is recorded and **never blocks the rest of the system** (AD-04). An adjustable clock tests
the scheduler without waiting.

## 5. Compatibility

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Interoperability | Client–server contract tests pass after a change | Contract test suite | 🟡 3 of 6 public interfaces (O4) |
| Co-existence | The simulator and the real adapter expose the same interface | Interface comparison in review | ✅ Design rule |
| Replaceability | Swapping SSO, HCE or PACS touches only the adapter | Module dependency check | ✅ Design rule |

**How it is verified:** contract tests fail as soon as a method signature or a data format changes,
so a broken client cannot reach `develop`.

## 6. Quality by component

Each component (Maven module, D-13) is where its quality requirements are guaranteed: inside the
module and at its `api` boundary. Abbreviations: **FS** functional suitability · **SEC** security ·
**REL** reliability · **COM** compatibility · **MAI** maintainability · **USA** usability.
Two rules apply to **every** module and are not repeated in the table: it is used by other modules
only through its `api` package and has no cycles (MAI, checked by `ArchitectureTest` in every build, D-14), and its
REST endpoints check permissions on the server (SEC, HU-18).

| Module (CFG where it appears) | Critical characteristics | Verifiable quality requirement | How it is verified |
|---|---|---|---|
| `radio-auth` (CFG-01) | SEC confidentiality, authenticity · FS correctness | Deny by default: an action not in the role matrix is rejected; the role comes from the corporate identity; the 4 roles of HU-18 and nothing else | Parameterised test of the role × action matrix; one forbidden-role test per endpoint; test with missing/expired session |
| `radio-sso-adapter` (CFG-01) | COM interoperability · REL fault tolerance | Same `ISsoGateway` for simulator and real adapter; SSO down ⇒ clear error, no partial session | Contract test of `ISsoGateway`; simulator failure test (timeout, invalid token) |
| `radio-audit` (CFG-01) | SEC accountability, integrity | Append-only: no update or delete operation exists; every record has user, date, action and resource | Test that the `api` has no update/delete; test that a record cannot be modified; query by user/resource/period |
| `radio-configuration` (CFG-01) | FS correctness · SEC accountability | A parameter change applies only to future appointments; every change is audited | Test with an existing appointment after a change; test that the change creates an audit record |
| `radio-catalogue` (CFG-01, ~06) | FS completeness · SEC integrity | Test types have all mandatory attributes; a type in use is deactivated, never deleted; changes audited (P-12) | Validation test per attribute; test "deactivate type in use"; audit test |
| `radio-app` (CFG-01 → 07) | REL availability · MAI modularity · USA error protection | Starts with each profile (simulators/real); no business logic; UI validates input and asks for confirmation on destructive actions | Smoke test of start-up in every configuration; ArchUnit (no domain code in the app); UI walkthrough per role (beta, final) |
| `radio-hce-adapter` (CFG-02) | COM interoperability (FHIR/HL7) · REL fault tolerance | Patient data mapped from the FHIR structure; HCE down ⇒ the failure is recorded and admissions continues manually (CU-21, integration-failure flow) | Round-trip mapping test; simulator failure test (timeout, error, unavailable) |
| `radio-patient` (CFG-02) | FS correctness · SEC confidentiality, accountability | No duplicate patients; deactivation is logical; every read of patient data is audited | Duplicate test; logical deactivation test; audit-on-read test |
| `radio-request` (CFG-02, ~05, ~06) | FS correctness · SEC integrity · MAI testability | **Only this module changes the request status** (D-07); illegal transitions rejected; priority kept; follow-up series generated once (idempotent) | State × action table test; test of each illegal transition; follow-up generation run twice with a fixed clock |
| `radio-scheduling` (CFG-03, ~05) | FS correctness · REL fault tolerance · USA error protection | **Never two appointments in the same slot**; reschedule follows the same rules; waiting list ordered by priority, deterministically | Concurrency test (two bookings, same slot ⇒ one wins); overlap/compatibility tests; waiting-list ordering table |
| `radio-notification` (CFG-03) | REL fault tolerance · SEC confidentiality | A failing channel never blocks the business action; notices contain no clinical data; no duplicate reminders | Channel-down test (action succeeds, failure recorded); content test without clinical data; duplicate-reminder test |
| `radio-jobs` (CFG-03, ~05) | REL recoverability · MAI testability | Running a job twice produces no duplicates; jobs use an adjustable clock | Job run twice with a fixed clock; test after an interrupted run |
| `radio-execution` (CFG-04) | FS completeness · SEC accountability | Execution data complete; marks the request as performed only through `IRequestService` | Validation test; test that the status changes through `radio-request` |
| `radio-report` (CFG-04, ~05) | SEC integrity (Law 41/2002), accountability · FS correctness | A **signed report is never overwritten**: a change creates a new version; every access to a report is audited | Test "update of a signed report ⇒ new version"; version history test; audit test |
| `radio-image` (CFG-04) | REL fault tolerance · SEC confidentiality | PACS down ⇒ clear message and the report can still be written (HU-25); image access policy applied | PACS-down test; forbidden-role test on images |
| `radio-pacs-adapter` (CFG-04) | COM interoperability (DICOM) · REL fault tolerance | Images are never copied (HU-24); same `IPacsGateway` for simulator and real adapter | Contract test; test that no image is stored; simulator failure test |
| `radio-feedback` (CFG-06) | FS correctness · SEC confidentiality | One survey per completed test; a patient sees only their own incidents | Second-survey test ⇒ rejected; cross-patient access test |
| `radio-metrics` (CFG-06) | FS correctness · SEC confidentiality | Figures match the seed data; read-only (D-06); no identifiable patient data in reports | Tests with a known dataset (oracle); test that it has no write repositories; content test without personal data |

## 7. Quality by user story

The column *quality requirement* goes into the issue of the story as acceptance criteria. Every
story also inherits the two cross-cutting rules of the previous section (permissions on the server and audit of
clinical data), which are not repeated.

| Story · iteration · module | Critical characteristics | Verifiable quality requirement | Verification |
|---|---|---|---|
| **HU-18** roles and permissions · It1 · auth | SEC confidentiality · FS correctness | Deny by default; role matrix as data, not scattered `if`s | Role × action parameterised test; forbidden-role test per endpoint |
| **HU-20** SSO login · It1 · auth + sso-adapter | SEC authenticity · REL fault tolerance | No access without a valid session; SSO down ⇒ clear error | Missing/expired session tests; SSO simulator failure |
| **HU-19** audit · It1 · audit | SEC accountability, integrity | Every clinical access recorded; records immutable; query only for administrators | Audit-on-access tests; no update/delete test; forbidden-role test on the query |
| **HU-17** system parameters · It1 · configuration | FS correctness · SEC accountability | Changes apply to future appointments only; audited | Test with an existing appointment; audit test |
| **HU-23** test catalogue · It1 · catalogue | FS completeness · SEC integrity | All attributes validated; a type in use is only deactivated | Validation tests; deactivate-in-use test |
| **HU-21** HCE / admission · It2 · hce-adapter + patient | COM interoperability · REL fault tolerance | FHIR mapping correct; HCE down never blocks admissions (CU-21, integration-failure flow) | Round-trip mapping; simulator timeout/error tests |
| **HU-12** patient data · It2 · patient | FS correctness · SEC confidentiality | No duplicates; logical deactivation; reads audited | Duplicate test; deactivation test; audit test |
| **HU-06** prescribe a test · It2 · request | FS correctness, completeness · SEC accountability | Mandatory fields and priority validated; requestable test types only; author recorded | Validation test per field; non-requestable type test; author test |
| **HU-13** assign appointments · It3 · scheduling | FS correctness · REL fault tolerance | Never two appointments in the same slot; only compatible slots | Concurrency test; compatibility test |
| **HU-01** manage my appointments · It3 · scheduling | SEC confidentiality · USA error protection | A patient acts only on their own appointments and in valid states; cancel asks for confirmation | Other patient's appointment ⇒ forbidden; state × action table |
| **HU-26** reschedule / cancel / change requests · It3 · scheduling | FS correctness · SEC accountability | Same rules as HU-13; cancellation frees the slot; every change attributed | Overlap test on reschedule; freed-slot test; audit test |
| **HU-02** notifications · It3 · notification + jobs | REL fault tolerance · SEC confidentiality | Channel failure never blocks the action; no clinical data in the notice; no duplicates | Channel-down test; content test; duplicate test |
| **HU-10** exam execution · It4 · execution | FS completeness · SEC accountability | Execution data complete; request marked as performed through `radio-request` | Validation test; status-change test |
| **HU-09** reports · It4 · report | SEC integrity, accountability · FS correctness | Signed report never overwritten; signing notifies the patient | New-version test; notification test |
| **HU-24** RIS/PACS · It4 · pacs-adapter | COM interoperability · REL fault tolerance | DICOM contract respected; images never copied; PACS down handled | Contract test; no-copy test; simulator failure |
| **HU-25** DICOM images · It4 · image | REL fault tolerance · SEC confidentiality | Report available with the PACS down; access policy applied; access audited | PACS-down test; forbidden-role test; audit test |
| **HU-07** follow-up tests · It5 · request + jobs | FS correctness · REL recoverability | Follow-up series generated on the right dates and only once | Fixed-clock test; run-twice test; suspended-series test |
| **HU-08** request status and agendas · It5 · request + scheduling | FS completeness · SEC confidentiality | Real lifecycle states; a physician sees only their own requests | Lifecycle test; cross-physician access test |
| **HU-14** daily worklists · It5 · scheduling | FS correctness · USA operability | Worklist matches the booked appointments of the day/room | Test with seed data |
| **HU-15** waiting lists and priorities · It5 · scheduling + request | FS correctness · SEC accountability | Deterministic order by priority and date; priority changes justified and audited | Ordering table test; justification + audit test |
| **HU-03** test history · It5 · report | FS completeness · SEC confidentiality | Complete history, read-only; only the patient (and authorised staff) sees it; access audited | Seed-data test; cross-patient test; audit test |
| **HU-04** incidents and surveys · It6 · feedback | FS correctness · SEC confidentiality | One survey per completed test; own incidents only | Second-survey test; cross-patient test |
| **HU-05** clinical guides and follow-ups · It6 · catalogue + request | FS correctness | The follow-up calendar matches the series of HU-07 | Shared fixed-clock tests with HU-07 |
| **HU-11** physician metrics · It6 · metrics | FS correctness · SEC confidentiality | Figures match the data; only the physician's own requests | Oracle dataset test; cross-physician test |
| **HU-16** operational reports · It6 · metrics | FS correctness · USA operability | Documented formulas (occupancy, waiting, cancellations); export | Oracle dataset test; export test |
| **HU-22** global statistics · It6 · metrics | FS correctness · SEC confidentiality | Totals match; no identifiable personal data | Oracle dataset test; content test |

## Quality gates

### Every pull request into `develop`

| # | Gate | Evidence |
|---|---|---|
| 1 | CI is green: `mvn -B verify` compiles, all tests pass, `ArchitectureTest` has 0 violations, the enforcer passes | Actions run linked in the PR |
| 2 | Every use case of the iteration has acceptance tests for its main flow and its documented alternatives | Surefire report |
| 3 | Coverage is at or above the threshold of the current release gate (JaCoCo `check`) | JaCoCo report |
| 4 | The reviewer (never the author) checks scope, interfaces, permissions, data and dependencies | Review comments resolved |
| 5 | The PR states whether an AI agent was used and for what | PR description |
| 6 | Documentation, `CHANGELOG.md` and `DECISIONS.md` are updated when affected | Diff of the PR |

A red build is never merged. AI-generated code is reviewed with the same rigour as human code.

### Every release (D-17)

The thresholds grow with the product. The coverage values are the properties
`coverage.line.minimum` / `coverage.branch.minimum` of the parent POM, raised on each `release/*`
branch. A configuration that does not pass its gate does not get its label
([Configurations and Releases](Configurations-and-Releases)): the gate is never lowered to fit the
date; the scope is cut instead.

| Gate | CFG-00 `v0.1.0` | CFG-02 Alpha 1 | CFG-03 Alpha 2 | CFG-06 Beta | CFG-07 RC | CFG-07 Final |
|---|---|---|---|---|---|---|
| Line coverage, `domain` + `application` | report only | ≥ 50 % | ≥ 60 % | ≥ 70 % | ≥ 75 % | ≥ 75 % |
| Branch coverage, `domain` + `application` | report only | ≥ 40 % | ≥ 45 % | ≥ 55 % | ≥ 60 % | ≥ 60 % |
| Failing tests · ArchUnit violations · enforcer failures | 0 | 0 | 0 | 0 | 0 | 0 |
| Use-case flows of the delivered stories with an acceptance test | – | 100 % | 100 % | 100 % | 100 % | 100 % |
| Traceability HU → CU → test (stories) | 0 / 26 | 8 / 26 | 12 / 26 | 26 / 26 | 26 / 26 | 26 / 26 |
| Endpoints with a forbidden-role test · clinical accesses audited | – | 100 % | 100 % | 100 % | 100 % | 100 % |
| Contract tests (≥ 1 per public `api` and adapter) | – | 100 % | 100 % | 100 % | 100 % | 100 % |
| Adapter failure tests (simulator failing) | – | SSO, HCE | SSO, HCE | all (SSO, HCE, PACS) | all | all |
| Open defects | – | 0 critical | 0 critical | 0 critical, 0 major | 0 critical, 0 major | 0 critical, 0 major |
| Database restore rehearsal | – | – | – | 1 rehearsal | 1 rehearsal | documented |
| Walkthrough with the roles (usability, error protection) | – | 1 role | 2 roles | 4 roles | 4 roles | 4 roles + user guide |



## Gate of CFG-01 · `0.2.0` · internal

**Date:** 30/11/2026 · **Configuration:** `develop` at `d6acd9c` (merge of [#96](https://github.com/celianunez/2026-ISO2-A1.04/pull/96), version `0.2.0`), CI run [46325276368](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/46325276368) green.
**Gate applied:** an internal configuration keeps the release gate of the last release, CFG-00 (`sqa-plan.md` §5.2.1), plus the gates on every change G1–G5.

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 · Build and tests | `mvn -B verify` and the client tests pass | ✅ | Clean clone of `d6acd9c`: BUILD SUCCESS, 8 reactor modules, **231 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 2 rules, 0 violations; enforcer passes in every module; `node --test radio-app/src/test/js/`: **101 / 101** |
| G2 · Review | 1 approval by someone other than the author | ✅ | The 37 pull requests merged into `develop` since 24/11 (#43–#96) are all approved by a non-author; none was merged by its author |
| G3 · Coverage | At or above the threshold of the gate | ✅ | Thresholds `0.00` / `0.00` (gate of CFG-00, report only); JaCoCo `check` passes. Measured values below |
| G4 · Definition of Done | Every item of the DoD met for every issue of the iteration | ⚠️ Passed with observations | The 20 issues of the milestone are closed; the 5 use cases (CU-17, CU-18, CU-19, CU-20, CU-23) have every item checked except one criterion of CU-17 (**O1**); the checklists of the sub-issues and the foundation issues were not kept (**O2**) |
| G5 · Release audit | Physical audit of an internal configuration (`scm-plan.md` §3.4) | ✅ | Recorded in [#96](https://github.com/celianunez/2026-ISO2-A1.04/pull/96): no `SNAPSHOT`, reactor = row CFG-01, thresholds = gate, `CHANGELOG.md` `[0.2.0]`, clean clone builds, no secrets or generated files, smoke test with the 5 roles |
| R0 · Failing tests · ArchUnit · enforcer | 0 | ✅ | As G1 |
| Open defects | (no limit at CFG-00) | 1 minor | [#97](https://github.com/celianunez/2026-ISO2-A1.04/issues/97) login answered `no_role` right after start-up (**O5**); 0 critical, 0 major |

**Coverage of `domain` + `application`** (JaCoCo, clean clone of `d6acd9c`):

| Module | Lines | Branches | Whole module (lines · branches) |
|---|---:|---:|---|
| `radio-audit` | 96.2 % (76 / 79) | 91.1 % (51 / 56) | 96.9 % · 91.1 % |
| `radio-auth` | 100.0 % (102 / 102) | 80.8 % (21 / 26) | 92.9 % · 82.5 % |
| `radio-catalogue` | 87.2 % (95 / 109) | 82.4 % (28 / 34) | 89.7 % · 83.3 % |
| `radio-configuration` | 62.8 % (71 / 113) | 47.2 % (34 / 72) | 47.5 % · 40.5 % |
| `radio-common`, `radio-sso-adapter`, `radio-app` | – (no `domain` / `application` code) | – | 77.5 % · 85.7 % · 100 % · 100 % · 89.5 % · 50.0 % |
| **Total** | **85.4 % (344 / 403)** | **71.3 % (134 / 188)** | 81.7 % · 70.2 % |

**Forward look: the Alpha 1 gate (CFG-02, 01/12) on what exists today**

| Gate of Alpha 1 | Target | Today | |
|---|---|---|---|
| Line · branch coverage | ≥ 50 % · ≥ 40 % | 85.4 % · 71.3 % | ✅ (raise the thresholds on `release/0.3.0-alpha.1`) |
| Use-case flows with an acceptance test | 100 % | 100 % of the 5 stories of It 1 | ✅ |
| Traceability HU → CU → test | 8 / 26 | 5 / 26 | On track: It 2 adds HU-06, HU-12, HU-21 |
| Endpoints with a forbidden-role test | 100 % | 100 % (O3 closed at CFG-02 by #99; maintained since) | ✅ |
| Contract tests (>= 1 per public `api` and adapter) | 100 % | 15 / 15 implemented interfaces at CFG-06 (O12 closed by #286/#287/#290) | ✅ |
| Adapter failure tests | SSO, HCE | SSO ✅ | HCE comes with CU-21 |
| Open defects | 0 critical | 0 critical | ✅ |
| Walkthrough with the roles | 1 role | – | To do before the Alpha 1 gate |

**Observations and corrective actions**

| # | Observation | Corrective action | Owner | By |
|---|---|---|---|---|
| O1 | CU-17 (#23, #24, #25): the criterion *"applies only to appointments booked on or after `validFrom`"* is unchecked. The configuration side is met and tested (`SystemParameterRepositoryTest.returnsRoomScheduleEffectiveOnRequestedDate`: the value before and from `validFrom`); the appointment side can only be checked when appointments exist (CU-13, It 3) | Check it in #23 with this note, and add *"appointments booked before a schedule change keep the previous schedule"* to the acceptance criteria of CU-13 | Celia | 01/12 |
| O2 | The sub-issues (#27, #28, #31, #33, #36, #37) and the foundation issues (#38–#42) were closed without ticking their checklists; the work is merged and evidenced in the parent use cases | From Iteration 2, whoever closes a sub-issue ticks its RADIT disciplines and criteria, and the reviewer (D-36) checks it before approving the last PR | All · reviewers | It 2 |
| O3 | `radio-configuration` has the lowest coverage (62.8 % · 47.2 %) and no controller test: the 4 `PUT` endpoints have no HTTP 403 test (only `deniesAWriteByANonAdministrator` at service level) | `ConfigurationControllerTest` with one forbidden-role test per write endpoint and the audit of a change ([#99](https://github.com/celianunez/2026-ISO2-A1.04/issues/99)) | Celia | Alpha 1 gate |
| O4 | Contract tests for 3 of 6 public interfaces (`IAuditService`, `IAuthorizationService`, `ICatalogueService`) | Add `IConfigurationService` ([#100](https://github.com/celianunez/2026-ISO2-A1.04/issues/100)), `IAuthenticationService` and `ISsoGateway` ([#101](https://github.com/celianunez/2026-ISO2-A1.04/issues/101)) contract tests | Celia, Alejandro | Alpha 1 gate |
| O5 | [#97](https://github.com/celianunez/2026-ISO2-A1.04/issues/97) (minor): a login in the first seconds after start-up is answered `no_role` | Fix with a regression test (§5.2.3) | Carlos | It 2 |
| O6 | #90 and #94 were merged with a merge commit instead of a squash merge (`CONTRIBUTING.md`); no effect on the content | Reviewers check the merge method | Reviewers | It 2 |

**Result: CFG-01 passes its gate.** The tag `cfg-iter01` can be created. O3 and O4 do not block CFG-01 but **block the Alpha 1 gate** if they are still open on 01/12.

Quality lead: George Hulubina · Configuration manager: David Villanueva

## Gate of CFG-02 · `0.3.0-alpha.1` · Alpha 1

**Date:** 02/12/2026 · **Configuration:** `develop` at `6bd92e6` (merge of [#124](https://github.com/celianunez/2026-ISO2-A1.04/pull/124), the last PR of the iteration; version `0.3.0-SNAPSHOT`), clean clone.
**Scope:** CU-21, CU-12 and CU-06 (CU-06 stays in Iteration 2, [#72](https://github.com/celianunez/2026-ISO2-A1.04/issues/72)), on top of the block 1 of CFG-01. `develop` also contains the iteration 3 contracts ([#116](https://github.com/celianunez/2026-ISO2-A1.04/pull/116)) that CU-06-S uses: interfaces only, without implementation.
**Gate applied:** release gate of Alpha 1 (`sqa-plan.md` §5.2.1) plus the gates on every change G1–G5.

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 · Build and tests | `mvn -B verify` and the client tests pass | ✅ | Clean clone of `6bd92e6`: BUILD SUCCESS, 14 reactor modules, **446 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 2 rules, 0 violations; enforcer passes in every module; `node --test radio-app/src/test/js/`: **137 / 137** |
| G2 · Review | 1 approval by someone other than the author | ✅ | The 18 PRs merged into `develop` since CFG-01 (#98–#124) are all approved by a non-author; [#107](https://github.com/celianunez/2026-ISO2-A1.04/pull/107) was approved by a member who is not a reviewer of D-36 (**O8**) |
| G3 · Coverage | ≥ 50 % lines · ≥ 40 % branches | ✅ | 94.9 % · 84.3 % (table below). The thresholds of the POM are still `0.00`; they are raised to `0.50` / `0.40` on `release/0.3.0-alpha.1` |
| G4 · Definition of Done | Every item of the DoD met for every issue of the iteration | ❌ | CU-21 ([#66](https://github.com/celianunez/2026-ISO2-A1.04/issues/66)) and CU-12 ([#69](https://github.com/celianunez/2026-ISO2-A1.04/issues/69)) complete. CU-06: no design diagrams (sequence, design classes) in the wiki, [#72](https://github.com/celianunez/2026-ISO2-A1.04/issues/72) has no item checked, #72 and [#73](https://github.com/celianunez/2026-ISO2-A1.04/issues/73) still open (**B3**) |
| G5 · Release audit | FCA and PCA (`scm-plan.md` §3.4) | ⏳ | On `release/0.3.0-alpha.1`, after this gate passes |
| Failing tests · ArchUnit · enforcer | 0 | ✅ | As G1 |
| Use-case flows with an acceptance test | 100 % | ✅ | CU-21 and CU-12: every flow, criterion checked in #66 and #69. CU-06: main (`createsAValidRequest`, `aPrescriptionForARegisteredHcePatientReachesAdmissions`, C-05), A1 (C-07), E1 (`rejectsAMissingField`, C-04), E2 (`rejectsAPatientThatIsMissingOrInactive`, `rejectsATestTypeThatCannotBeRequested`, C-06), E3 (`forbids…`, C-01, C-10) |
| Traceability HU → CU → test | 8 / 26 | ✅ | HU-17, 18, 19, 20, 23, 21, 12, 06 in the [Requirements Traceability Matrix](Requirements-Traceability-Matrix) |
| Endpoints with a forbidden-role test · clinical accesses audited | 100 % | ✅ | Every role-restricted endpoint of the 8 controllers has a 403 test (patients: 6 endpoints × 3 roles; requests: 3; HCE status: 1; the 4 `PUT` of configuration, O3 closed by #99). Every read of patient data (`findById`, `search`, `lookUp`) and of requests (both lists, `findById`) writes a `READ` entry (D-10), tested in `RequestReadAuditTest` |
| Contract tests (≥ 1 per public `api` and adapter) | 100 % | ❌ | **8 / 9** implemented interfaces: `IAuditService`, `IAuthenticationService`, `IAuthorizationService`, `ICatalogueService`, `IConfigurationService`, `IRequestService`, `IHceGateway`, `ISsoGateway`. **`IPatientService` has none** (`PatientServiceTest` is a Mockito unit test on the internals) (**B1**). `ISchedulingService` and `INotificationService` have no implementation yet: they count at Alpha 2 |
| Adapter failure tests | SSO, HCE | ✅ | `up`, `unavailable`, `timeout`, `error` modes of both simulators ([#118](https://github.com/celianunez/2026-ISO2-A1.04/issues/118), [#119](https://github.com/celianunez/2026-ISO2-A1.04/issues/119)); `PatientHceUnavailableTest`, `PatientHceTimeoutTest`, `PatientHceErrorTest` |
| Open defects | 0 critical | ✅ | No open defect ([#97](https://github.com/celianunez/2026-ISO2-A1.04/issues/97) fixed by #113) |
| Walkthrough with the roles | 1 role | ✅ (after the gate, see B2) | 02/12, David Villanueva, role **admissions** (CU-12), plus the main flow of the physician (CU-06); no findings (**B2**) |

**Coverage of `domain` + `application`** (JaCoCo, clean clone of `6bd92e6`):

| Module | Lines | Branches | Whole module (lines · branches) |
|---|---:|---:|---|
| `radio-audit` | 96.2 % (76 / 79) | 91.1 % (51 / 56) | 96.9 % · 91.1 % |
| `radio-auth` | 100.0 % (102 / 102) | 80.8 % (21 / 26) | 100.0 % · 85.0 % |
| `radio-catalogue` | 87.2 % (95 / 109) | 82.4 % (28 / 34) | 89.9 % · 83.3 % |
| `radio-configuration` | 90.8 % (99 / 109) | 72.2 % (52 / 72) | 76.7 % · 66.7 % |
| `radio-patient` | 99.1 % (113 / 114) | 95.8 % (46 / 48) | 99.3 % · 95.8 % |
| `radio-request` | 96.4 % (106 / 110) | 87.5 % (28 / 32) | 97.0 % · 87.5 % |
| `radio-common`, `radio-hce-adapter`, `radio-sso-adapter`, `radio-app` | – (no `domain` / `application` code) | – | 77.5 % · 85.7 % · 98.2 % · 88.9 % · 100 % · 93.8 % · 89.5 % · 50.0 % |
| **Total** | **94.9 % (591 / 623)** | **84.3 % (226 / 268)** | |

`radio-configuration` goes from 62.8 % · 47.2 % to 90.8 % · 72.2 % (O3).

**Blocking items** (the label waits for them, D-16)

| # | Item | Action | Owner |
|---|---|---|---|
| B1 | No contract test of `IPatientService` | ✅ **Closed**: [#127](https://github.com/celianunez/2026-ISO2-A1.04/pull/127) merged (13 contract cases), [#125](https://github.com/celianunez/2026-ISO2-A1.04/issues/125) closed | David |
| B2 | No walkthrough with a role | ✅ **Done 02/12, 22:49–22:54**, by David Villanueva on `radio-app` at `6bd92e6`, profile `dev` (record below) | David |
| B3 | DoD of CU-06 incomplete | ✅ **Closed**: diagrams [#126](https://github.com/celianunez/2026-ISO2-A1.04/pull/126); #73 and #74 closed; specification of #72 reviewed by Carlos and #72 closed | Carlos (review) · David (closing) |

**B2 · Walkthrough with the roles** (02/12/2026, 22:49–22:54, `develop` `6bd92e6`, `dev` profile, http://localhost:8080; done by David Villanueva)

| Role | What was done | Evidence on the server (audit log of CU-19) | Result |
|---|---|---|---|
| Admissions (CU-12) | Manual registration of a patient that is not in HCE; lookup of `DEMO-PATIENT-001` and `DEMO-PATIENT-002` in HCE with the form prefilled, registration of both; deactivation of `DEMO-PATIENT-002`; logout | `CREATE` ×3, `READ` of each patient, `DEACTIVATE patient/DEMO-PATIENT-002`, `LOGOUT` | ✅ No findings |
| Physician (CU-06) | Warnings of the test types; prescription for `DEMO-PATIENT-001`, *Chest X-ray*, *Urgent*: shown as *Pending appointment*; missing field and cancel (client side, nothing sent) | `CREATE patient/DEMO-PATIENT-001/request/1`; the request is in `GET /api/requests/pending` | ✅ Main flow, no findings. E2 (inactive patient) did not reach the server; it is covered by `rejectsAPatientThatIsMissingOrInactive` and C-06 |

The `dev` catalogue has no test type that needs contrast, so that warning was not seen (it is covered by C-03). The pending list of admissions has no page yet (it comes with CU-13): it was read as JSON.

**Follow-up of CFG-01 and new observations**

| # | Observation | Corrective action | Owner |
|---|---|---|---|
| O1 | Closed: the criterion of CU-17 is checked in #23 | – | – |
| O2 | Repeated: #74, #118 and #119 were closed without ticking their checklists (#74 is closed but CU-06 has no design yet, so its *Design* item cannot be ticked) | Tick them when B3 is done; the reviewer checks the checklist before approving the last PR | Alejandro, Pablo · reviewers |
| O3, O4 | Closed by #99, #100 and #101 | – | – |
| O5 | Closed: #97 fixed by #113 | – | – |
| O6 | Repeated: #107 was merged with a merge commit instead of a squash merge | Reviewers check the merge method | Reviewers |
| O7 | `develop` contains the iteration 3 contracts (#116), which CU-06-S needs; CFG-02 is therefore cut with them. The new modules `radio-scheduling`, `radio-notification` and `radio-jobs` have no code to cover | Record it in `CHANGELOG.md` `[0.3.0-alpha.1]` as *contracts only* | David |
| O8 | #107 was approved by a member who is not a reviewer of D-36 (Carlos, Pablo or David) | Reviewers of D-36 only | All |

**Result: CFG-02 does not pass the Alpha 1 gate yet.** The automatic gates pass (build, tests, coverage, permissions, audit, failure tests); B1, B2 and B3 are missing. The label `0.3.0-alpha.1` is not given and `release/0.3.0-alpha.1` is not created until they are done; then this gate is run again on the new `develop` (D-16).

**Second pass · 02/12/2026** · `develop` at `a5fcbd7` (merges of [#127](https://github.com/celianunez/2026-ISO2-A1.04/pull/127) and [#126](https://github.com/celianunez/2026-ISO2-A1.04/pull/126)), clean clone from GitHub

| Gate | Result | Evidence |
|---|---|---|
| G1 · Build and tests | ✅ | BUILD SUCCESS, 14 reactor modules, **459 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 0 violations; enforcer passes; client **137 / 137** |
| G2 · Review | ✅ | #126 and #127 approved by Carlos (D-36), squash merge |
| G3 · Coverage | ✅ | 94.9 % (591 / 623) · 84.3 % (226 / 268), unchanged |
| Contract tests | ✅ | **9 / 9** implemented interfaces: `PatientServiceContractTest` (12) and `PatientServiceHceDownContractTest` (1) added (**B1** closed, [#125](https://github.com/celianunez/2026-ISO2-A1.04/issues/125)) |
| Walkthrough with the roles | ✅ | Admissions, 02/12 (**B2** closed) |
| G4 · Definition of Done | ❌ → ✅ at closure | CU-06: design diagrams in the wiki (#126), #73 and #74 checked and closed, #72 checked except **R** — no review of the specification is recorded in #72 (D-35), and step 1 of its main flow still says that the physician *selects* the patient instead of entering the identifier (**B3**, one item left) |
| Everything else | ✅ | As in the first pass: flows with acceptance tests, traceability 8 / 26, 403 tests and `READ` audit, SSO and HCE failure tests, 0 open defects |

**Result of the second pass: CFG-02 still does not pass the Alpha 1 gate**, for one item: the review of the CU-06 specification in #72 (B3).

**Closure · 02/12/2026.** Carlos reviewed the specification of CU-06 in [#72](https://github.com/celianunez/2026-ISO2-A1.04/issues/72#issuecomment-7360636191) (D-35, D-36), with steps 1 and 6 corrected to the agreed flow; *R* is checked and #72 is closed. B1, B2 and B3 are closed and the milestone has no open issue. No code changed since the second pass, so its build (`a5fcbd7`) stands.

**Result: ✅ CFG-02 passes the Alpha 1 gate.** The label `0.3.0-alpha.1` can be given: next, `release/0.3.0-alpha.1` from `develop` `a5fcbd7`, with the coverage thresholds raised to `0.50` / `0.40` and the FCA/PCA audits (G5, `scm-plan.md` §3.4).

**Release · 02/12/2026 (G5).** `release/0.3.0-alpha.1` (version `0.3.0-alpha.1` in the 14 POMs, thresholds `0.50` / `0.40`, `scm-plan.md` v1.4 for O7): clean clone 459 tests and 137 client tests, 0 failures, JaCoCo `check` passes in every package (lowest: `configuration.application`, branches 0.64), CI green. FCA and PCA recorded in [#128](https://github.com/celianunez/2026-ISO2-A1.04/pull/128), approved and merged by Carlos; tags [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1) and `cfg-iter02` on `70a3d64`. **G5 ✅**

Quality lead: George Hulubina (gate run by David Villanueva) · Configuration manager: David Villanueva

## Gate of CFG-03 · `0.4.0-alpha.2` · Alpha 2

**Date:** 04/12/2026 · **Configuration:** `develop` at `f6566e7` (merge of [#155](https://github.com/celianunez/2026-ISO2-A1.04/pull/155), the last PR of the iteration; version `0.4.0-SNAPSHOT`), clean clone from GitHub; CI green on that commit.
**Scope:** CU-13 ([#131](https://github.com/celianunez/2026-ISO2-A1.04/issues/131)), CU-01 ([#134](https://github.com/celianunez/2026-ISO2-A1.04/issues/134)), CU-26 ([#137](https://github.com/celianunez/2026-ISO2-A1.04/issues/137)) and CU-02 ([#140](https://github.com/celianunez/2026-ISO2-A1.04/issues/140)), on top of CFG-02. [#160](https://github.com/celianunez/2026-ISO2-A1.04/pull/160) (fix of [#157](https://github.com/celianunez/2026-ISO2-A1.04/issues/157), milestone 0.5.0) is not in this configuration.
**Gate applied:** release gate of Alpha 2 (`sqa-plan.md` §5.2.1, column CFG-03) plus the gates on every change G1–G5, as listed in [#144](https://github.com/celianunez/2026-ISO2-A1.04/issues/144).

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 · Build and tests | `mvn -B verify` and the client tests pass | ✅ | Clean clone of `f6566e7`: BUILD SUCCESS, 14 reactor modules, **587 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 2 rules, 0 violations; enforcer passes in every module; `node --test radio-app/src/test/js/`: **192 / 192** |
| G2 · Review | 1 approval by someone other than the author | ✅ (O9) | The 16 PRs merged into `develop` since CFG-02 ([#129](https://github.com/celianunez/2026-ISO2-A1.04/pull/129)–[#158](https://github.com/celianunez/2026-ISO2-A1.04/pull/158)) are approved by a non-author; feature PRs squash-merged, [#129](https://github.com/celianunez/2026-ISO2-A1.04/pull/129) and [#130](https://github.com/celianunez/2026-ISO2-A1.04/pull/130) (merge back of the release) with a merge commit. [#155](https://github.com/celianunez/2026-ISO2-A1.04/pull/155): the approval covers `8927052`, not the review adjustments that followed (`739a70b`, diagrams only), and it was merged by its author (**O9**). [#130](https://github.com/celianunez/2026-ISO2-A1.04/pull/130) was approved by a member who is not a reviewer of D-36 (**O8**) |
| G3 · Coverage | ≥ 60 % lines · ≥ 45 % branches, per package | ✅ | 97.0 % · 85.5 % (table below). The check of the release was run on the clean clone with the thresholds of Alpha 2 given as properties (`-Dcoverage.line.minimum=0.60 -Dcoverage.branch.minimum=0.45`, POM unchanged): *All coverage checks have been met* in the 13 modules, 17 packages; lowest `configuration.application`, branches 0.64. The POM still has `0.50` / `0.40`; they are raised on `release/0.4.0-alpha.2` |
| G4 · Definition of Done | Every item of the DoD met for every issue of the iteration | ❌ | No specification review recorded in #131, #134, #137 or #140 (**B1**); the checklists of the closed issues are not ticked (**B4**). Diagrams of the four use cases are in `docs/diagrams/iter03/` and on [Iteration 03](Iteration-03) |
| G5 · Release audit | FCA and PCA (`scm-plan.md` §3.4) | ✅ (after the gate) | On `release/0.4.0-alpha.2`, recorded in [#164](https://github.com/celianunez/2026-ISO2-A1.04/pull/164) (see the release below) |
| Failing tests · ArchUnit · enforcer | 0 | ✅ | As G1 |
| Use-case flows with an acceptance test | 100 % | ✅ (after the gate, see B5) | Every flow of CU-13, CU-26 and CU-02 has a test (table below). CU-01: E1 *unknown appointment → 404* and E4 *no session → 401* on `/api/appointments/mine` and its actions were missing (**B5**), added by [#163](https://github.com/celianunez/2026-ISO2-A1.04/pull/163) |
| Traceability HU → CU → test | 12 / 26 | ✅ | The 8 of CFG-02 plus FR-13, FR-01, FR-26 and FR-02 in the [Requirements Traceability Matrix](Requirements-Traceability-Matrix), with their issues, PRs and tests (🔄 until `cfg-iter03`) |
| Endpoints with a forbidden-role test · clinical accesses audited | 100 % | ✅ | The **13** new role-restricted endpoints have a 403 test: booking 2 (`bothEndpointsRejectAuthenticatedUsersOutsideAdmissions`), admissions agenda 6 (`AdmissionsAppointmentsTest` W2, 3 roles), patient appointments 4 (`deniedPatientsAndRolesCannotMutateAppointments`), inbox 1 (`NotificationControllerTest` W4). Reads of patient data are audited as `READ` (patient appointments, admissions agenda and change requests, inbox S18); bookings as `BOOK` |
| Contract tests (≥ 1 per public `api` and adapter) | 100 % | ✅ | **11 / 11** implemented interfaces; new: `SchedulingFacadeContractTest` (`ISchedulingService`) and `NotificationServiceContractTest` (`INotificationService`) |
| Adapter failure tests | SSO, HCE | ✅ | SSO: `LoginFlowUnavailableIT`, `LoginFlowTimeoutIT`, `LoginFlowErrorIT`; HCE: `PatientHceUnavailableTest`, `PatientHceTimeoutTest`, `PatientHceErrorTest`, `PatientServiceHceDownContractTest` |
| Open defects | 0 critical | ✅ | [#157](https://github.com/celianunez/2026-ISO2-A1.04/issues/157) Minor (CU-01 drops the cancellation reason of the patient; fix in [#160](https://github.com/celianunez/2026-ISO2-A1.04/pull/160), milestone 0.5.0) and [#159](https://github.com/celianunez/2026-ISO2-A1.04/issues/159) Trivial (wording of the architecture baseline) |
| Walkthrough with the roles | 2 roles | ✅ (after the gate, see B2) | 04/12, David Villanueva, roles **admissions** (CU-12, CU-13, CU-26) and **patient** (CU-01, CU-02), plus the prescription of the physician (CU-06); no findings (**B2**) |
| Architecture baseline (exit criterion of the label, `scm-plan.md` §4.2) | `api` contracts frozen | ❌ | `architecture-proposal.md` v1.0 merged ([#149](https://github.com/celianunez/2026-ISO2-A1.04/pull/149)), but [#143](https://github.com/celianunez/2026-ISO2-A1.04/issues/143) is open: D-06, D-07 and D-08 not checked on `develop` and the frozen contracts not listed (**B3**) |

**Coverage of `domain` + `application`** (JaCoCo, clean clone of `f6566e7`):

| Module | Lines | Branches | Whole module (lines · branches) |
|---|---:|---:|---|
| `radio-audit` | 96.2 % (76 / 79) | 91.1 % (51 / 56) | 96.9 % · 91.1 % |
| `radio-auth` | 100.0 % (102 / 102) | 80.8 % (21 / 26) | 100.0 % · 85.0 % |
| `radio-catalogue` | 87.2 % (95 / 109) | 82.4 % (28 / 34) | 89.9 % · 83.3 % |
| `radio-configuration` | 90.8 % (99 / 109) | 72.2 % (52 / 72) | 76.7 % · 66.7 % |
| `radio-jobs` | 100.0 % (11 / 11) | 100.0 % (2 / 2) | 100.0 % · 100.0 % |
| `radio-notification` | 100.0 % (164 / 164) | 96.0 % (48 / 50) | 100.0 % · 96.4 % |
| `radio-patient` | 99.1 % (113 / 114) | 95.8 % (46 / 48) | 99.3 % · 95.8 % |
| `radio-request` | 96.4 % (106 / 110) | 87.5 % (28 / 32) | 97.0 % · 87.5 % |
| `radio-scheduling` | 98.8 % (424 / 429) | 83.8 % (124 / 148) | 98.8 % · 84.8 % |
| `radio-common`, `radio-hce-adapter`, `radio-sso-adapter`, `radio-app` | – (no `domain` / `application` code) | – | 77.5 % · 85.7 % · 98.2 % · 88.9 % · 100 % · 93.8 % · 89.5 % · 50.0 % |
| **Total** | **97.0 % (1190 / 1227)** | **85.5 % (400 / 468)** | |

**Flows and their tests** (server · client):

| CU | Flow | Tests |
|---|---|---|
| CU-13 | Main | `bookingRemovesOnlyTheOccupiedSlotAndRecordsItsSideEffects` · *booking sends the selected request and slot…* |
| | A1 no free slot · A2 cancel | `searchRejectsInvalidInputAndReturnsEmptyOutsideTheWindow` · *no free slots offers another period*; *cancelling the selection sends no booking* |
| | E1 · E2 · E3 · E4 | `searchRejectsInvalidInput…` · *a reversed period is rejected…*; `simultaneousBookingsForTheSameRoomAndSlotCreateOnlyOneAppointment`, `SLOT_TAKEN`, `REQUEST_NOT_PENDING` · *an occupied slot displays the rejection…*; `bookingRejectsIncompatibleRoomInactivePatientAndExpiredSlots`, `OUTSIDE_OPENING_HOURS`, `OUTSIDE_BOOKING_WINDOW`; `nonAdmissionsUserCannotSearchOrBook` · *a forbidden user does not fetch the queue…* |
| CU-01 | Main · A1 · A2 · A3 · A4 | `listsOnlyOwnFutureNonCancelledAppointmentsInStartOrderAndAuditsTheReads`, `confirmationIsIdempotent`, `cancellationAtTheDeadlineReleasesTheSlotClosesTheChangeAndUpdatesSideEffects`, `changeRequestIsVisibleAndCannotBeDuplicated` · *loads only upcoming appointments…*, *confirmation requires consent…*, *going back sends no mutation; confirming cancellation…*, *shows a pending change request…* |
| | E1 · E2 · E3 · E4 | another patient 403 and past/cancelled (`deniedPatientsAndRolesCannotMutateAppointments`, `pastAppointmentsAndLateCancellationsHaveNoSideEffects`, `blankChangeReasonIsOptionalAndCancelledAppointmentsCannotBeChanged`), unknown → 404 (`unknownAppointmentActionsReturnNotFoundWithoutSideEffects`, #163); deadline and duplicate change (`pastAppointments…`, `changeRequestIsVisible…`, `auditFailureRollsBackCancellationAndThePendingChange`); E3 by the CU-02 delivery tests S13–S15 (same mechanism, D-43); 403 of other roles, 401 without a session (`everyPatientAppointmentEndpointRequiresASession`, #163; client: `api.test.mjs`) |
| CU-26 | Main · A1 · A2 · A3 · A4 | R1, R2, R6 · K10; S6–S8 · K5; R7 · K11; S2 · K2, K17; K6, K14 |
| | E1 · E2 · E3 · E4 | S9, R5; R3, R4, R8, R11 · K15; S3, S4, R8 · K3; W2, W3, S11 · K7 — races R10, R13–R17 |
| CU-02 | Main · A1 · A2 · A3 | S1, S3, S7, S18, J1 · C1, C2, C6; S4, S5, S10; S8, D6 · C5; S9 |
| | E1 · E2 · E3 | S13–S15, J2; S19, W3 · C4; S19, W4 · C3 |

**Blocking items** (the label waits for them, D-16)

| # | Item | Action | Owner |
|---|---|---|---|
| B1 | No specification review in #131, #134, #137, #140 (D-35) | ✅ **Closed 04/12**: Carlos (#131, #140) and Pablo (#134, #137) | Carlos, Pablo |
| B2 | No walkthrough with 2 roles | ✅ **Done 04/12, 18:48–18:57**, by David Villanueva on `radio-app` at `f6566e7`, profile `dev` (record below); [#161](https://github.com/celianunez/2026-ISO2-A1.04/issues/161) closed | David |
| B3 | Architecture baseline open ([#143](https://github.com/celianunez/2026-ISO2-A1.04/issues/143)) | ✅ **Closed 04/12** by Alejandro, reviewed by David | Alejandro |
| B4 | DoD checklists of the closed issues not ticked (#115, #131–#141) | ✅ **Done 04/12**: every item evidenced by the merged PRs is ticked; still open only the *Requirements* items (B1), the confirmation of Orhan in #115 (O11); the CU-01 testing items of #134 and #136 were ticked when B5 closed | David |
| B5 | CU-01 E1 (404) and E4 (server 401) without a test | ✅ **Closed**: [#163](https://github.com/celianunez/2026-ISO2-A1.04/pull/163) merged as `90d65a3` (CI green), approved by David (D-36); [#162](https://github.com/celianunez/2026-ISO2-A1.04/issues/162) closed | Carlos |

**B2 · Walkthrough with the roles** (04/12/2026, 18:48–18:57, `develop` `f6566e7`, `dev` profile, clean start, http://localhost:8080; done by David Villanueva)

| Role | What was done | Evidence on the server (audit log of CU-19, entries) | Result |
|---|---|---|---|
| Admissions (CU-12) | Lookup of `DEMO-PATIENT-001` in HCE with the form prefilled and registration | `READ patient/DEMO-PATIENT-001`, `CREATE patient/DEMO-PATIENT-001` (14–15) | ✅ No findings |
| Physician (CU-06) | Prescription for `DEMO-PATIENT-001` | `CREATE patient/DEMO-PATIENT-001/request/1` (19) | ✅ No findings |
| Admissions (CU-13) | Pending request selected, free slots of a period searched, a selection cancelled before confirming (A2, client side, so not in the audit log), slot booked; the request left the queue | `READ …/request/1`, `SCHEDULE …/request/1`, `BOOK …/appointment/1` (30–34) | ✅ No findings |
| Patient (CU-01, CU-02) | *My appointments*: the booked appointment; change requested with a reason. *My notifications*: the notice of the booking | `READ …/appointment/1`, `REQUEST_CHANGE …/appointment/1`, `READ patient/DEMO-PATIENT-001/notifications` (37–39) | ✅ No findings |
| Admissions (CU-26) | Pending change request accepted with a new slot | `READ …/appointment/1`, `ACCEPT_CHANGE …/appointment/1` (42–43) | ✅ No findings |
| Patient (CU-01, CU-02) | The moved appointment, confirmed; the notice of the accepted change in the inbox | `READ …/appointment/1`, `CONFIRM …/appointment/1`, `READ …/notifications` (46–48) | ✅ No findings |

Every action of the walkthrough is in the audit log with its user, role and `SUCCESS`, and every login and logout too. The booking was first skipped by mistake (admissions logged in and out at 18:53 without booking, so the inbox was rightly empty) and done at 18:55. The reminder was not seen: it is due 24 h before the appointment (covered by S7, S8). Entries 27–28 and 49 are reads of the audit log by `admin01` to collect this evidence.

**Follow-up of CFG-02 and new observations**

| # | Observation | Corrective action | Owner |
|---|---|---|---|
| O2 | Repeated: the use-case issues and sub-issues were closed without ticking their checklists | Ticked on 04/12 (B4); from Iteration 4 the closer ticks the checklist before closing | Closers |
| O6 | Closed: every feature PR of the iteration was squash-merged | – | – |
| O8 | Repeated: [#130](https://github.com/celianunez/2026-ISO2-A1.04/pull/130) was approved by a member who is not a reviewer of D-36 (a version change, no code) | Reviewers of D-36 only | All |
| O9 | [#155](https://github.com/celianunez/2026-ISO2-A1.04/pull/155) was merged by its author, with the approval on an earlier commit than the merged one | The author never merges; ask for a new approval after new commits | David |
| O10 | A rejected booking or change answers 400 with the message only: the `reason` field waits for the `BookingRejectedException` handler in `radio-app` (follow-up of [#151](https://github.com/celianunez/2026-ISO2-A1.04/pull/151)); the CU-15 freed-slot flow is planned for Iteration 5 | Recorded in the diagrams of CU-26 ([#155](https://github.com/celianunez/2026-ISO2-A1.04/pull/155)) | Celia |
| O11 | [#115](https://github.com/celianunez/2026-ISO2-A1.04/issues/115): the contracts PR [#116](https://github.com/celianunez/2026-ISO2-A1.04/pull/116) left draft and was merged with the sign-off of Carlos for CU-01, but not of Orhan for CU-26; the CU-26 operations were then implemented and tested as contracted (#153, #154) | An item that asks for a confirmation before merging is checked by the reviewer before approving | Reviewers |

**Result: CFG-03 does not pass the Alpha 2 gate yet.** The automatic gates pass (build, tests, coverage with the thresholds of Alpha 2, permissions, audit, contracts, failure tests, defects); B1 and B3 are missing (B2, B4 and B5 done on 04/12). The label `0.4.0-alpha.2` is not given and `release/0.4.0-alpha.2` is not created until they are done; then this gate is run again on the new `develop` (D-16).

**B1 · Specification reviews** (D-35, D-36): CU-13 [#131](https://github.com/celianunez/2026-ISO2-A1.04/issues/131) and CU-02 [#140](https://github.com/celianunez/2026-ISO2-A1.04/issues/140) reviewed by Carlos (CU-02 after two wording changes of A3 and the failure postcondition, made by David); CU-01 [#134](https://github.com/celianunez/2026-ISO2-A1.04/issues/134) and CU-26 [#137](https://github.com/celianunez/2026-ISO2-A1.04/issues/137) reviewed by Pablo (CU-26 after the body was aligned with #153 and #154). *Requirements* ticked in the four issues, which now have every DoD item ticked. **B1 closed.**

**B3 · Architecture baseline:** [#143](https://github.com/celianunez/2026-ISO2-A1.04/issues/143) closed by Alejandro with D-06, D-07 and D-08 checked on `90d65a3` and the frozen contracts listed (no production `api` code changed in iteration 3); the checks were repeated and the review recorded by David (D-36). **B3 closed.**

**Second pass · 04/12/2026** · `develop` at `90d65a3` (merge of [#163](https://github.com/celianunez/2026-ISO2-A1.04/pull/163)), clean clone from GitHub

| Gate | Result | Evidence |
|---|---|---|
| G1 · Build and tests | ✅ | BUILD SUCCESS, 14 reactor modules, **589 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 0 violations; enforcer passes; client **192 / 192** |
| G2 · Review | ✅ | [#163](https://github.com/celianunez/2026-ISO2-A1.04/pull/163) approved by David (D-36), squash merge |
| G3 · Coverage | ✅ | 97.0 % (1190 / 1227) · 85.5 % (400 / 468); check with `0.60` / `0.45` passes in the 13 modules, 17 packages (lowest `configuration.application`, branches 0.64) |
| Use-case flows with an acceptance test | ✅ | 100 %: CU-01 E1 and E4 added by #163 (**B5**) |
| Walkthrough with the roles | ✅ | Admissions and patient, 04/12 (**B2**) |
| G4 · Definition of Done | ✅ | Every item of #115 and #131–#142 ticked except the confirmation of Orhan in #115 (O11); specifications reviewed (**B1**) |
| Architecture baseline | ✅ | #143 closed and reviewed (**B3**) |
| Everything else | ✅ | As in the first pass: traceability 12 / 26, 403 tests and `READ` audit, 11 / 11 contract tests, SSO and HCE failure tests, 0 critical defects (#157 minor and #159 trivial, milestone 0.5.0) |

The milestone has no open issue but this one ([#144](https://github.com/celianunez/2026-ISO2-A1.04/issues/144)).

**Result: ✅ CFG-03 passes the Alpha 2 gate.** The label `0.4.0-alpha.2` can be given: next, `release/0.4.0-alpha.2` from `develop` `90d65a3`, with the coverage thresholds raised to `0.60` / `0.45` and the FCA/PCA audits (G5, `scm-plan.md` §3.4).

**Release · 04/12/2026 (G5).** `release/0.4.0-alpha.2` (version `0.4.0-alpha.2` in the 14 POMs, thresholds `0.60` / `0.45`): clean clone 589 tests and 192 client tests, 0 failures, JaCoCo `check` passes in every package (lowest: `configuration.application`, branches 0.64), CI green. FCA and PCA recorded in [#164](https://github.com/celianunez/2026-ISO2-A1.04/pull/164), approved and merged by Carlos; tags [`v0.4.0-alpha.2`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.4.0-alpha.2) and `cfg-iter03` on `157d896`. **G5 ✅**

Quality lead: George Hulubina (gate run by David Villanueva) · Configuration manager: David Villanueva

## Gate of CFG-04 · `0.5.0` · internal

**Date:** 07/12/2026 · **Configuration:** `release/0.5.0` at `59b32ae` (version `0.5.0`; the same tree as its merge into `main`, `3aa36f4`, tagged `v0.5.0` and `cfg-iter04`), clean clone from GitHub; CI run [47878779387](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/47878779387) green on [#191](https://github.com/celianunez/2026-ISO2-A1.04/pull/191). Recorded after the release, from the evidence of the release and of the merged pull requests.
**Scope:** CU-10 ([#171](https://github.com/celianunez/2026-ISO2-A1.04/issues/171)), CU-09 ([#177](https://github.com/celianunez/2026-ISO2-A1.04/issues/177)), CU-24 ([#168](https://github.com/celianunez/2026-ISO2-A1.04/issues/168)) and CU-25 ([#174](https://github.com/celianunez/2026-ISO2-A1.04/issues/174)), the iteration 4 contracts ([#167](https://github.com/celianunez/2026-ISO2-A1.04/issues/167)) and the defects of CFG-03 [#157](https://github.com/celianunez/2026-ISO2-A1.04/issues/157) and [#159](https://github.com/celianunez/2026-ISO2-A1.04/issues/159), on top of CFG-03.
**Gate applied:** an internal configuration keeps the release gate of the last release, CFG-03 Alpha 2 (`sqa-plan.md` §5.2.1), plus the gates on every change G1–G5.

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 · Build and tests | `mvn -B verify` and the client tests pass | ✅ | Clean clone of `59b32ae`: BUILD SUCCESS, 17 modules + parent, **709 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 2 rules, 0 violations; enforcer passes in every module; `node --test radio-app/src/test/js/`: **236 / 236** |
| G2 · Review | 1 approval by someone other than the author | ✅ | The 13 PRs merged into `develop` in the iteration ([#160](https://github.com/celianunez/2026-ISO2-A1.04/pull/160), [#166](https://github.com/celianunez/2026-ISO2-A1.04/pull/166), [#180](https://github.com/celianunez/2026-ISO2-A1.04/pull/180)–[#190](https://github.com/celianunez/2026-ISO2-A1.04/pull/190)) are approved by a non-author and none was merged by its author; feature PRs squash-merged, [#166](https://github.com/celianunez/2026-ISO2-A1.04/pull/166) (`0.5.0-SNAPSHOT`) with a merge commit |
| G3 · Coverage | ≥ 60 % lines · ≥ 45 % branches, per package | ✅ | 97.6 % · 85.8 % (table below); JaCoCo `check` with `0.60` / `0.45`: *All coverage checks have been met* in the 17 modules. New modules: `radio-execution` 100.0 % · 96.2 %, `radio-image` 100.0 % · 83.3 %, `radio-report` 98.9 % · 78.9 % |
| G4 · Definition of Done | Every item of the DoD met for every issue of the iteration | ⚠️ Passed with observations | The 15 issues of the milestone are closed and the 4 specifications reviewed (D-35, D-36: #168 and #174 by David, #171 and #177 by Pablo). Analysis and design diagrams of CU-24 and CU-25 are missing (**O13**); the checklists are ticked only in #171 (**O14**) |
| G5 · Release audit | Physical audit of an internal configuration (`scm-plan.md` §3.4) | ✅ | Recorded in [#191](https://github.com/celianunez/2026-ISO2-A1.04/pull/191): no `SNAPSHOT` in the 18 POMs, reactor = row CFG-04, thresholds `0.60` / `0.45` unchanged, `CHANGELOG.md` `[0.5.0]`, clean clone builds, no secrets or generated files |
| Failing tests · ArchUnit · enforcer | 0 | ✅ | As G1 |
| Use-case flows with an acceptance test | 100 % | ✅ (O16) | Every flow of the four specifications has a server or client test (table below), as listed in the test cases of the server PRs |
| Traceability HU → CU → test | 12 / 26 (Alpha 2) | ✅ | 16 / 26: the 12 of CFG-03 plus FR-09, FR-10, FR-24 and FR-25 in the [Requirements Traceability Matrix](Requirements-Traceability-Matrix), ✅ since `cfg-iter04` |
| Endpoints with a forbidden-role test · clinical accesses audited | 100 % | ✅ | The **11** new role-restricted endpoints have a 403 test: executions 4 (`ExecutionsTest` case 13, every endpoint), reports 5 (`allReportEndpointsRequireAPhysicianSession`), images 1 (`otherRolesAreForbidden`), PACS status 1 (`nonAdministratorGetsForbidden`). Reads of executions, reports and images are audited as `READ`, a denied access as a failure (D-10, D-47) |
| Contract tests (≥ 1 per public `api` and adapter) | 100 % | ❌ | **12 / 15** implemented interfaces: new `PacsGatewayContractTest` and `SimulatedPacsGatewayContractTest` (`IPacsGateway`); no contract test for `IExecutionService`, `IReportService` and `IImageService` (**O12**) |
| Adapter failure tests | SSO, HCE | ✅ | As CFG-03, plus the PACS ahead of the Beta gate: `SimulatedPacsGatewayTest` (modes `unavailable`, `timeout`, `error`), `PacsGatewayContractTest` E1, `ImageServiceTest` (`PACS_UNAVAILABLE`) and the report page usable without the PACS (`cu-09.test.mjs`) |
| Open defects | 0 critical | ✅ | No open defect; [#157](https://github.com/celianunez/2026-ISO2-A1.04/issues/157) fixed by [#160](https://github.com/celianunez/2026-ISO2-A1.04/pull/160) and [#159](https://github.com/celianunez/2026-ISO2-A1.04/issues/159) fixed in this configuration |
| Walkthrough with the roles | 2 roles | ❌ | Not done on CFG-04 (**O15**); planned in the regression of [#210](https://github.com/celianunez/2026-ISO2-A1.04/issues/210) with the 4 roles |

**Coverage of `domain` + `application`** (JaCoCo, clean clone of `59b32ae`):

| Module | Lines | Branches | Whole module (lines · branches) |
|---|---:|---:|---|
| `radio-audit` | 96.2 % (76 / 79) | 91.1 % (51 / 56) | 96.9 % · 91.1 % |
| `radio-auth` | 100.0 % (102 / 102) | 80.8 % (21 / 26) | 100.0 % · 85.0 % |
| `radio-catalogue` | 87.2 % (95 / 109) | 82.4 % (28 / 34) | 89.9 % · 83.3 % |
| `radio-configuration` | 90.8 % (99 / 109) | 72.2 % (52 / 72) | 76.7 % · 66.7 % |
| `radio-execution` | 100.0 % (160 / 160) | 96.2 % (50 / 52) | 100.0 % · 96.2 % |
| `radio-image` | 100.0 % (36 / 36) | 83.3 % (10 / 12) | 100.0 % · 83.3 % |
| `radio-jobs` | 100.0 % (11 / 11) | 100.0 % (2 / 2) | 100.0 % · 100.0 % |
| `radio-notification` | 100.0 % (164 / 164) | 96.0 % (48 / 50) | 100.0 % · 96.4 % |
| `radio-patient` | 99.1 % (113 / 114) | 95.8 % (46 / 48) | 99.3 % · 95.8 % |
| `radio-report` | 98.9 % (86 / 87) | 78.9 % (30 / 38) | 88.7 % · 78.9 % |
| `radio-request` | 96.7 % (118 / 122) | 87.5 % (28 / 32) | 97.2 % · 87.5 % |
| `radio-scheduling` | 98.9 % (454 / 459) | 83.3 % (125 / 150) | 98.9 % · 84.3 % |
| `radio-common`, `radio-hce-adapter`, `radio-pacs-adapter`, `radio-sso-adapter`, `radio-app` | – (no `domain` / `application` code) | – | 77.5 % · 85.7 % · 98.2 % · 88.9 % · 100.0 % · 95.0 % · 100.0 % · 93.8 % · 89.5 % · 50.0 % |
| **Total** | **97.6 % (1514 / 1552)** | **85.8 % (491 / 572)** | |

**Flows and their tests** (server · client):

| CU | Flows | Tests |
|---|---|---|
| CU-10 | Main, A1–A3, E1–E4 | `ExecutionsTest` (cases 1–13 of [#186](https://github.com/celianunez/2026-ISO2-A1.04/pull/186)), `ExecutionRescheduleIT` (crossing with the moves of CU-26, D-50) · `cu-10.test.mjs` |
| CU-09 | Main, A1–A4, E1–E5 | `ReportServiceTest` (versioning, stale and repeated signatures, rollback, permissions, E2 on both write endpoints), `ReportWorkflowIT` · `cu-09.test.mjs` (versions, images from the report, editor kept when the PACS is down) |
| CU-24 | A1, E1–E3 | `SimulatedPacsGatewayTest`, `PacsGatewayContractTest`, `SimulatedPacsGatewayContractTest`, `SimulatedPacsGatewayPropertyTest`, `PacsStatusControllerTest` · `cu-24.test.mjs` |
| CU-25 | Main, A1–A2, E1–E4 | `ImageServiceTest` (cases 1–10 of [#183](https://github.com/celianunez/2026-ISO2-A1.04/pull/183)), `ImageServiceSecurityTest`, `ImageControllerTest` · `cu-25.test.mjs` (C-01–C-11), `cu-09.test.mjs` (C-12, C-13) |

**Forward look: the Beta gate (CFG-06, 12/12) on what exists today**

| Gate of Beta | Target | Today | |
|---|---|---|---|
| Line · branch coverage | ≥ 70 % · ≥ 55 % | 97.6 % · 85.8 % | ✅ (raise the thresholds on `release/0.7.0-beta.1`) |
| Use-case flows with an acceptance test | 100 % | 100 % of the 16 stories of It 1–4 | ✅ |
| Traceability HU → CU → test | 26 / 26 | 16 / 26 | On track: It 5 adds 5 stories (#194–#209), It 6 the last 5 |
| Endpoints with a forbidden-role test | 100 % | 100 % | ✅ |
| Contract tests (≥ 1 per public `api` and adapter) | 100 % | 12 / 15 | ❌ **O12** |
| Adapter failure tests | all (SSO, HCE, PACS) | SSO, HCE, PACS | ✅ |
| Open defects | 0 critical, 0 major | 0 | ✅ (the regression of #210 may find some) |
| Database restore rehearsal | 1 rehearsal | – | Planned in It 6 (Carlos) |
| Walkthrough with the roles | 4 roles | – | [#210](https://github.com/celianunez/2026-ISO2-A1.04/issues/210) (George), by 09/12 (**O15**) |

**Observations and corrective actions**

| # | Observation | Corrective action | Owner | By |
|---|---|---|---|---|
| O12 | No contract test for the three new interfaces `IExecutionService`, `IReportService` and `IImageService` (12 / 15); the gate applied asks for 100 % | `ExecutionServiceContractTest` ([#211](https://github.com/celianunez/2026-ISO2-A1.04/issues/211)), `ReportServiceContractTest` ([#212](https://github.com/celianunez/2026-ISO2-A1.04/issues/212)) and `ImageServiceContractTest` ([#213](https://github.com/celianunez/2026-ISO2-A1.04/issues/213)), as `SchedulingFacadeContractTest` | George, Carlos, Alejandro | It 5 (blocks the Beta gate) |
| O13 | CU-24 and CU-25 have no analysis and design diagrams (D-33, DoD); only CU-09 and CU-10 are in `docs/diagrams/iter04/` and on [Iteration 04](Iteration-04) | `cu-24.puml` ([#214](https://github.com/celianunez/2026-ISO2-A1.04/issues/214)) and `cu-25.puml` ([#215](https://github.com/celianunez/2026-ISO2-A1.04/issues/215)) with their PNG, linked from Iteration 04 | Pablo, Alejandro | It 5 |
| O14 | The checklists of 12 of the 13 issues of the iteration are not ticked (only #171); the parent issues were closed by hand after their PRs, because a PR into `develop` does not close them | Tick the RADIT disciplines and criteria of #167–#179 that are done; from It 5, whoever closes an issue ticks it first and the reviewer (D-36) checks it (as O2 of CFG-01) | Owners · David | ✅ 07/12: the checklists of #167–#179 ticked from the evidence (comment with the tests in each issue); HU-24-T3 checked because the simulator counts as the PACS adapter, as the HCE one (decided by David); 18 items left open, with their reason: the diagrams of CU-24 and CU-25 (#214, #215) and George's confirmation of `IExecutionService` in #167; the simulator modes of #176 checked because the mock of `IPacsGateway` covers every result (decided by David) |
| O15 | No walkthrough with 2 roles on CFG-04 | The regression of [#210](https://github.com/celianunez/2026-ISO2-A1.04/issues/210) on `v0.5.0` with the 4 roles counts as the walkthrough of CFG-04 and as a rehearsal of the Beta one | George | 09/12 |
| O16 | The flow → test table above lists test classes per use case, from the test cases of the PRs; it was not rebuilt flow by flow as for CFG-03 | The gate of CFG-05 lists each flow with its test, as CFG-03 | Quality lead | CFG-05 gate |

**Result: CFG-04 passes its gate with observations.** Build, tests, coverage, permissions, audit, traceability, failure tests and defects pass; it was released as `v0.5.0` and `cfg-iter04`. Contract tests (O12) and the walkthrough (O15) are below the gate applied: as an internal configuration it gives no label (D-16), but **both block the Beta gate** if they are still open on 12/12.

Quality lead: George Hulubina (gate drafted by David Villanueva) · Configuration manager: David Villanueva


## Gate of CFG-05 — `0.6.0` — internal

**Date:** 12/12/2026 · **Configuration:** `release/0.6.0` at `cdb8afe` (merge commit, [#245](https://github.com/celianunez/2026-ISO2-A1.04/pull/245)), tagged [`v0.6.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.6.0) and `cfg-iter05`. CI green on the release PR.
**Scope:** CU-07 (follow-up series, daily timer), CU-08 (physician's requests, read-only agenda), CU-03 (patient test history and signed reports), CU-14 (daily worklists with reassignment) and CU-15 (waiting lists, justified priority changes and freed-slot proposals), on top of CFG-04. No new modules; `radio-request`, `radio-scheduling`, `radio-report`, `radio-execution`, `radio-jobs` and `radio-app` changed. Contracts of iteration 5 (#194) and decisions D-51 to D-61.
**Gate applied:** internal configuration (D-16): it keeps the coverage thresholds of the last release, CFG-03/CFG-04 Alpha 2 (`0.60` lines / `0.45` branches, `sqa-plan.md` §5.2.1) and only the **physical audit** applies (`scm-plan.md` §3.4). No walkthrough / no label gate beyond the internal PCA.

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 — Build and tests | `mvn -B verify` and the client tests pass | ✅ | Clean clone of the release: `mvn -B clean verify` (Maven 3.8.7, OpenJDK 21, target Java 17), **BUILD SUCCESS, 862 tests, 0 failures, 0 errors, 0 skipped**; JavaScript client tests run in CI with Node 22 (`node --test radio-app/src/test/js/*.test.mjs`) |
| G2 — Review | 1 approval by someone other than the author | ✅ | Release PR [#245](https://github.com/celianunez/2026-ISO2-A1.04/pull/245) merged by the configuration manager; feature PRs of the iteration reviewed by a non-author (D-36) |
| G3 — Coverage | >= 60 % lines / >= 45 % branches (last release gate) | ✅ | Thresholds kept at `0.60` / `0.45` in the POM (`coverage.line.minimum` / `coverage.branch.minimum`); JaCoCo `check` passes in the clean-clone build |
| G4 — Definition of Done | Every item of the DoD met for every issue of the iteration | ⚠️ | The 5 use cases of the milestone `0.6.0 · CFG-05 · Iteration 5` are closed and the release was published; CU-14 wiki publication was done later (Iteration-06/RTM updates recorded in the team memory; see also #238) |
| G5 — Release audit | Physical audit of an internal configuration (`scm-plan.md` §3.4) | ✅ | [#245](https://github.com/celianunez/2026-ISO2-A1.04/pull/245): no `SNAPSHOT` in the 18 POMs, reactor = row CFG-05 (17 modules + parent), thresholds `0.60` / `0.45` unchanged, `CHANGELOG.md` `[0.6.0]`, clean clone builds, no secrets or generated files; tags `v0.6.0` and `cfg-iter05` on `cdb8afe` |
| Failing tests / ArchUnit / enforcer | 0 | ✅ | As G1 (ArchitectureTest + enforcer pass in the reactor build) |
| Traceability HU → CU → test | 21 / 26 delivered by end of iteration 5 | ✅ | The 16 of CFG-04 plus FR-07, FR-08, FR-03, FR-14 and FR-15 in the [Requirements Traceability Matrix](Requirements-Traceability-Matrix) |
| Open defects | 0 critical | ✅ | 0 critical/major. Known open defect [#241](https://github.com/celianunez/2026-ISO2-A1.04/issues/241) (minor, a denied read of a request is also audited as a successful `READ`), planned for CFG-06 (fixed by #277) |
| Walkthrough with the roles | not required (internal) | N/A | Not a release gate for an internal configuration; the full 4-role walkthrough is required at the Beta gate (CFG-06) |

**Result: CFG-05 passes its gate (internal).** Build, tests, coverage (kept at the last release gate), review and the physical audit pass. The known minor defect #241 is recorded and was fixed in CFG-06 (#277). No label is given (internal configuration, D-16); the configuration is identified by tags `v0.6.0` / `cfg-iter05`.

Quality lead: George Hulubina (gate recorded from the release evidence by David Villanueva / Pablo Caballero) · Configuration manager: David Villanueva

## Gate of CFG-06 — `0.7.0-beta.1` — Beta

**Date:** 14/12/2026 · **Configuration:** `release/0.7.0-beta.1` at `7bbef314947b5c6a6c2d37f96395373e44338988` (release branch; `14b94e4` + `docs/releases/DEPLOY-0.7.0-beta.1.md`, doc-only delta). Release PR [#291](https://github.com/celianunez/2026-ISO2-A1.04/pull/291) merged to `main` (`8c79e1c`), tags `v0.7.0-beta.1` and `cfg-iter06`.
**Scope:** CU-05 (clinical guides and follow-ups), CU-16 (operational reports), CU-11 (physician metrics), CU-22 (global statistics) and CU-04 (incidents and satisfaction surveys), on top of CFG-05, plus the defects fixed during the gate (#277, #286/#287/#290, #289). Modules changed: `radio-catalogue`, `radio-request`, `radio-scheduling`, `radio-report`, `radio-image`, `radio-metrics`, `radio-feedback` and `radio-app` (contracts in #246 / architecture v1.5).
**Gate applied:** Beta gate (`sqa-plan.md` §5.2.1, D-17): all 26 stories implemented with their acceptance tests, every adapter (SSO, HCE, PACS) tested with its simulator failing, the database restore rehearsed, a walkthrough with the four roles; from Beta on no new functionality, only fixes (`0.7.x`). FCA and PCA (`scm-plan.md` §3.4) recorded in [#267](https://github.com/celianunez/2026-ISO2-A1.04/issues/267).

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 — Build and tests | `mvn -B verify` and the client tests pass | ✅ | Clean clone of `7bbef31` (`mvn -B clean verify`, Maven 3.8.7, OpenJDK 21, target Java 17): **BUILD SUCCESS, 983 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 2/2, no violations; JaCoCo "All coverage checks have been met" in all 19 checked modules; `node --test radio-app/src/test/js/*.test.mjs`: **351 / 351** pass |
| G2 — Review | 1 approval by someone other than the author | ✅ | Feature/fix PRs of the iteration reviewed by a non-author (D-36); release PR [#291](https://github.com/celianunez/2026-ISO2-A1.04/pull/291) reviewed |
| G3 — Coverage | >= 70 % lines / >= 55 % branches (Beta) | ✅ | POM thresholds `0.70` / `0.55`; JaCoCo check passed in all 19 modules. Candidate `fdd2541` was blocked by `radio-feedback` and `radio-execution` domain at 50 % branches; fixed by [#289](https://github.com/celianunez/2026-ISO2-A1.04/pull/289) (2 test files only, no production code), verified on `14b94e4`/`7bbef31` |
| G4 — Definition of Done | Every item of the DoD met for every issue of the iteration | ✅ | The 5 use cases of the milestone are closed; the 26 use-case issues are closed (81 issues total, 0 open). Contract-test gap O12 closed by [#286](https://github.com/celianunez/2026-ISO2-A1.04/pull/286), [#287](https://github.com/celianunez/2026-ISO2-A1.04/pull/287), [#290](https://github.com/celianunez/2026-ISO2-A1.04/pull/290) |
| G5 — Release audit | FCA and PCA (`scm-plan.md` §3.4) | ✅ | [#267](https://github.com/celianunez/2026-ISO2-A1.04/issues/267): PCA (version/modules/thresholds/changelog/deploy guide/clean clone/no secrets) and FCA (26/26 use cases, 0 open bugs) recorded by David; reviewed by Carlos |
| Failing tests / ArchUnit / enforcer | 0 | ✅ | As G1 |
| Use-case flows with an acceptance test | 100 % | ✅ | All 26 stories implemented with acceptance tests; API regression **79/79 checks PASS** over the 26 use cases on `7bbef31` (fresh H2, demo, test clock) — [evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7685475562) |
| Traceability HU → CU → test | 26 / 26 | ✅ | FR-01..FR-26 all mapped in the [Requirements Traceability Matrix](Requirements-Traceability-Matrix) (FR-04 verified on `7ed3f8f` / CFG-06) |
| Endpoints with a forbidden-role test / clinical accesses audited | 100 % | ✅ | Maintained; regression includes forbidden-role and cross-patient/cross-physician checks (403/denied cases in the 79 checks) |
| Contract tests (>= 1 per public `api` and adapter) | 100 % | ✅ | 15 / 15 implemented interfaces (O12 closed: `ExecutionServiceContractTest`, `ReportServiceContractTest`, `ImageServiceContractTest`) |
| Adapter failure tests | SSO, HCE, PACS | ✅ | `unavailable`, `timeout`, `error` and recovery to `up` for SSO, HCE and PACS on `7bbef31` — [evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7684623569) |
| Open defects | 0 critical, 0 major | ✅ | 0 open `bug` issues at the gate; #241 fixed by [#277](https://github.com/celianunez/2026-ISO2-A1.04/pull/277); CU-04 stale status banner tracked as [#311](https://github.com/celianunez/2026-ISO2-A1.04/issues/311) (non-blocking, fixed post-RC) |
| Database restore rehearsal | 1 rehearsal (independent) | ✅ | [#266](https://github.com/celianunez/2026-ISO2-A1.04/issues/266): PASS on the candidate (owner run) and second independent run PASS on `7bbef31` — request, appointment, execution, signed report, patient history and all 23 pre-backup audit entries recovered, SHA-256 matched ([comment](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7685618191)) |
| Walkthrough with the roles | 4 roles | ✅ | Browser walkthrough with `admin01`, `admissions01`, `physician01`, `DEMO-PATIENT-001` on `7bbef31` — [evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7685475562); non-blocking CU-17 reminder-input usability observation noted |

**Result: CFG-06 passes the Beta gate. PASS (14/12/2026).** Verdict recorded by Carlos (ZacKr0on), the reviewer designated by the configuration manager (D-36), after reviewing the evidence produced by David/Claude and the restore rehearsal run by Carlos and accepted by David — [verdict](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7685909600). The gate was blocked once on coverage (50 % branches in `radio-feedback`/`radio-execution` domain on `fdd2541`) and unblocked by #289 (tests only). From Beta on no new functionality, only fixes (`0.7.x`).

Quality lead: George Hulubina (gate run/recorded by David Villanueva) · Reviewer/verdict: Carlos Ruiz Velasco (D-36) · Configuration manager: David Villanueva

## Gate of CFG-07 — `1.0.0-rc.1` — release candidate

**Date:** 14/12/2026 · **Configuration:** `release/1.0.0-rc.1` at [`5da63e28780421919f78cafb8d795869b8b9eed1`](https://github.com/celianunez/2026-ISO2-A1.04/commit/5da63e28780421919f78cafb8d795869b8b9eed1) (tree identical to `ba6162b` on `main`, [#310](https://github.com/celianunez/2026-ISO2-A1.04/pull/310); diff `56bc07a..5da63e2` = 29 files, **0 under `src/main`**). Announced in [#302](https://github.com/celianunez/2026-ISO2-A1.04/issues/302#issuecomment-7700458480). Tag `v1.0.0-rc.1` published with the verdict.
**Scope:** release candidate of CFG-07 (Iteration 7, D-70). Code freeze; no new functionality. Changes vs the preflight candidate are POM versions/thresholds, changelog, deploy guide, user guide, diagrams and two feedback tests (#307) only. Baseline includes the CU-17 fix (#294, merged `f5639a9`).
**Gate applied:** RC gate (`sqa-plan.md` §5.2.1, D-17): code freeze; full regression green from a clean clone; traceability HU → CU → test 26/26; `CHANGELOG.md` complete; deployment guide written; coverage >= 75 % / 60 %; restore run; no open critical/major defects. FCA/PCA recorded in [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298).

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 — Build and tests | `mvn -B verify` and the client tests pass (clean clone) | ✅ | Clean clone of `5da63e2`: `mvn -B clean verify` (JDK 21, target Java 17) **BUILD SUCCESS, 3:28, 986 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 2/2, no violations. Client: `node --test radio-app/src/test/js/*.test.mjs` **355 / 355 pass**. (Preflight on `56bc07a`: 983 tests, 355/355 client — [#295](https://github.com/celianunez/2026-ISO2-A1.04/issues/295#issuecomment-7695423311).) |
| G2 — Review | 1 approval by someone other than the author | ✅ | PRs merged with non-author review (D-36); RC evidence reviewed by Carlos (verdict) and David (PCA consolidation) |
| G3 — Coverage | >= 75 % lines / >= 60 % branches (RC) | ✅ | POM thresholds `0.75` / `0.60`; JaCoCo check passed in **19/19 modules** on the clean-clone RC build. #304 raised/confirmed the gate (coverage work merged as `2629aad`, [#307](https://github.com/celianunez/2026-ISO2-A1.04/pull/307)) |
| G4 — Definition of Done | Every item of the DoD met for every issue of the iteration | ✅ (RC scope) | Regression, restore, architecture review and traceability recorded; final-gate items (wiki 08, final FCA/PCA on `release/1.0.0`) tracked in #298 / this page |
| G5 — Release audit | FCA and PCA (`scm-plan.md` §3.4) | ✅ | [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7703392283): PCA — all 20 POMs `1.0.0-rc.1` with no `SNAPSHOT`, 19 modules = CFG-07 row, thresholds 0.75/0.60, `CHANGELOG.md` `[1.0.0-rc.1] - 2026-12-14`, `DEPLOY-1.0.0-rc.1.md` present, clean build, no secrets/generated files. FCA — 26/26 use cases regressed across 4 roles (below) |
| Failing tests / ArchUnit / enforcer | 0 | ✅ | 0 failures/errors/skipped; 0 ArchUnit violations; enforcer passes |
| Use-case flows with an acceptance test | 100 % | ✅ | 26/26 use cases regressed on the RC by the four roles (see table below); 101/101 admin/admissions API checks + 6/6 HCE-down + 2/2 SSO-down = 109 automated API assertions, all OK |
| Traceability HU → CU → test | 26 / 26 | ✅ | Rechecked on `5da63e2` (RTM revision `3875c002`): every FR maps to its CU with a client and a server test file present — [#298 comment](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7700560844) (Carlos) |
| Endpoints with a forbidden-role test / clinical accesses audited | 100 % | ✅ | Maintained (no `src/main` changes since preflight/CFG-06); regression exercises forbidden/denied paths per role |
| Contract tests (>= 1 per public `api` and adapter) | 100 % | ✅ | 15 / 15 implemented interfaces (unchanged since CFG-06) |
| Adapter failure tests | SSO, HCE, PACS | ✅ | SSO/HCE/PACS failure modes verified at CFG-06 and re-confirmed on the RC: HCE-down 6/6 and SSO-down 2/2 (Pablo, `5da63e2`); PACS simulator covered by contract/status tests and CFG-06 evidence |
| Open defects | 0 critical, 0 major | ✅ | 0 open critical/major. [#311](https://github.com/celianunez/2026-ISO2-A1.04/issues/311) (CU-04 stale status banner, minor) tracked separately, does not block the RC |
| Database restore rehearsal | 1 rehearsal | ✅ | [#296](https://github.com/celianunez/2026-ISO2-A1.04/issues/296#issuecomment-7700661378): restore on `1.0.0-rc.1` PASS, 4 roles, hashes matched, 23 audit entries recovered, backup archived as `cfg-iter07` (Carlos) |
| Walkthrough with the roles | 4 roles | ✅ | All four roles regressed on `5da63e2` (below) |
| Architecture review | matches RC | ✅ | [#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299#issuecomment-7700558200): architecture v1.6 matches the RC module/dependency inventory and documented REST/service/gateway interfaces |

**Regression by role (RC `5da63e2`, fresh H2 demo, test clock, fictitious accounts):**

| Who | Role(s) | Use cases | Result | Evidence |
|---|---|---|---|---|
| Celia | `DEMO-PATIENT-001` | CU-01, CU-02, CU-03, CU-04, CU-05 | 4 OK, 1 with known non-blocking display defect (#311); all 5 functional flows completed | [#295 comment](https://github.com/celianunez/2026-ISO2-A1.04/issues/295#issuecomment-7701678636) |
| Alejandro | `physician01` | CU-05 (guides), CU-06, CU-07, CU-08, CU-09, CU-10, CU-11, CU-24, CU-25 | 9/9 groups PASS (API) | [#295 comment](https://github.com/celianunez/2026-ISO2-A1.04/issues/295#issuecomment-7700618976) |
| Pablo | `admin01`, `admissions01` | CU-12, CU-13, CU-14, CU-15, CU-16, CU-17, CU-18, CU-19, CU-20, CU-21, CU-22, CU-23, CU-26 | **13/13 CU OK**; 101/101 + HCE-down 6/6 + SSO-down 2/2 = 109 automated assertions | [#295 comment](https://github.com/celianunez/2026-ISO2-A1.04/issues/295#issuecomment-7702639321) |
| Carlos | (restore / traceability / arch) | CU-01..CU-04 (restore path) + cross-cutting | restore PASS, traceability 26/26, architecture matches | [#296](https://github.com/celianunez/2026-ISO2-A1.04/issues/296#issuecomment-7700661378), [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7700560844), [#299](https://github.com/celianunez/2026-ISO2-A1.04/issues/299#issuecomment-7700558200) |

**Result: CFG-07 (RC) passes the release-candidate gate. PASS (14/12/2026).** Verdict recorded by Carlos Ruiz Velasco (ZacKr0on), reviewer designated by the configuration manager (D-36), who did not produce the PCA/patient/admin-admissions regression evidence — [verdict](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7704355020). Evidence consolidated by David ([#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7703392283)); David reviewed and accepted the restore/traceability/architecture/physician evidence produced by Carlos. #311 is a known non-blocking minor defect.

Quality lead: George Hulubina · PCA/consolidation: David Villanueva · Reviewer/verdict: Carlos Ruiz Velasco (D-36) · Configuration manager: David Villanueva

## Gate of CFG-07 — `1.0.0` — final release

**Date:** 15/12/2026 · **Configuration:** `release/1.0.0` at [`21db8a0ae3fae1e9d8e74ea7f770e98b81dd0c27`](https://github.com/celianunez/2026-ISO2-A1.04/commit/21db8a0ae3fae1e9d8e74ea7f770e98b81dd0c27), cut from `develop` at `0117fe8`; release PR [#315](https://github.com/celianunez/2026-ISO2-A1.04/pull/315) into `main` and the deployment guide [`DEPLOY-1.0.0.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/release/1.0.0/docs/releases/DEPLOY-1.0.0.md).
**Scope:** product baseline of the project (D-70). No new functionality since the release candidate: the only code change is the CU-04 fix (#311, #313); the rest is documentation (`DECISIONS.md` #300/#314, `CHANGELOG.md`, the new deployment guide) and the 20 `<version>` lines of the POMs. `git diff 5da63e2..21db8a0` = 26 files and nothing else.
**Gate applied:** Final column of `sqa-plan.md` §5.2.1 and the *Final* label of `scm-plan.md` §4.2: no open critical or major defects; final quality audit, FCA and PCA recorded; wiki and self-assessment complete; restore documented; walkthrough with the four roles and the user guide.

| Gate | Rule | Result | Evidence |
|---|---|---|---|
| G1 — Build and tests | `mvn -B verify` and the client tests pass (clean clone) | ✅ | Clean clone of `21db8a0`: `mvn -B clean verify` **BUILD SUCCESS, 6:39 min, 20 reactor modules** (parent + 19), **986 tests, 0 failures, 0 errors, 0 skipped**; `ArchitectureTest` 2 rules, 0 violations; enforcer passes in every module; `node --test radio-app/src/test/js/*.test.mjs`: **355 / 355** pass |
| G2 — Review | 1 approval by someone other than the author | ✅ | The release PR and the fixes of the iteration approved by a non-author (D-36); the audit evidence reviewed by the designated reviewer, who did not produce it |
| G3 — Coverage | >= 75 % lines / >= 60 % branches, checked per package | ✅ | POM thresholds `0.75` / `0.60`; JaCoCo `check`: *All coverage checks have been met* in **19/19 modules**; **26 packages** of `domain`/`application`/`internal` checked and **0 below** the two gates. Total `domain` + `application`: **97.6 % lines (2405 / 2464) / 86.8 % branches (825 / 951)**; lowest `catalogue.domain` lines 79.4 % and `configuration.application` branches 64.3 %, the same figures as the deployment guide |
| G4 — Definition of Done | Every item of the DoD met for every issue of the iteration | ✅ | #297 (user guide), #299 (architecture review) and #300 (final review of the decisions) closed; at the moment of the gate the only open issues of the repository were #303 (delivery) and #301 (final wiki) |
| G5 — Release audit | FCA and PCA (`scm-plan.md` §3.4) | ✅ | [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7716592152): **PCA** — 20 POMs in `1.0.0` with no `SNAPSHOT`, 19 modules = row CFG-07, thresholds `0.75`/`0.60`, `CHANGELOG.md` with its `[1.0.0]` section, `DEPLOY-1.0.0.md` checked against the branch (61/61 external libraries of the jar declared; the 9 absent are the Spring Boot starters with no payload), clean clone builds, no secrets or generated files; **FCA** — traceability 26/26, 26/26 use cases delivered, 986 Java + 355 client tests, 0 open bugs, smoke of the final jar 9/9 |
| Failing tests / ArchUnit / enforcer | 0 | ✅ | As G1 |
| Use-case flows with an acceptance test | 100 % | ✅ | The 26 use cases were regressed on the release candidate (#295); the only flow changed in this release, CU-04, was verified on the final jar (smoke 9/9, including the new client assertion) |
| Traceability HU → CU → test | 26 / 26 | ✅ | Every server test class and every client test file named in the [Requirements Traceability Matrix](Requirements-Traceability-Matrix) exists in the branch (**0 missing of 26/26**); no row of the matrix is left as *planned* |
| Endpoints with a forbidden-role test / clinical accesses audited | 100 % | ✅ | Maintained (no `src/main` change since the release candidate); the smoke test answers 403 to `admin01` and 401 without a session on the CU-04 endpoints |
| Contract tests (>= 1 per public `api` and adapter) | 100 % | ✅ | 15 / 15 implemented interfaces (unchanged since CFG-06) |
| Adapter failure tests | SSO, HCE, PACS | ✅ | Verified at CFG-06 and confirmed again on the release candidate (#295: HCE down 6/6 and SSO down 2/2) |
| Open defects | 0 critical, 0 major | ✅ | **0 issues with the label `bug`**; #311 (minor, CU-04) was closed by #313 and its fix was verified on the final candidate |
| Database restore rehearsal | documented | ✅ | Runbook `docs/testing/restore-rehearsal.md` + the verified rehearsal of [#296](https://github.com/celianunez/2026-ISO2-A1.04/issues/296#issuecomment-7700661378) (four roles, matching SHA-256, 23 audit entries recovered, backup archived as `cfg-iter07`) |
| Walkthrough with the roles | 4 roles + user guide | ✅ | Regression of #295 with the four roles on the release candidate + `docs/user-guide.md` (the four demo roles and the main workflow of the 26 use cases) |
| Wiki and self-assessment complete | final | ✅ | *11) Self-Assessment* marked Final, with the real hours, the measured AI factor and a row for every member (George's non-submission documented); this page updated with the gates of CFG-05 to CFG-07 |

**Result: CFG-07 passes the final gate. PASS (15/12/2026).** Verdict recorded by Carlos Ruiz Velasco (ZacKr0on), the reviewer designated by the configuration manager (D-36), who did not run the FCA/PCA — [verdict](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7717593680). The first verdict of 14/12 was **FAIL** because the self-assessment was still a draft and the traceability matrix still marked five requirements as *planned*; after #301 completed the self-assessment and corrected those rows, the reviewer rechecked both items and recorded the PASS. The *Quality gate* row of `DEPLOY-1.0.0.md` records the result, and the release PR #315 waits only for the merge with a merge commit and the tags `v1.0.0` and `cfg-iter07`.

Quality lead: George Hulubina · FCA/PCA: Pablo Caballero · Verdict: Carlos Ruiz Velasco (D-36) · Configuration manager: David Villanueva

## Quality across the phases

| Phase | Testing focus | Quality review focus |
|---|---|---|
| Inception (It 0) | No executable tests yet; CI runs a first trivial test | Agree this report and the Definition of Done; record decisions |
| Elaboration (It 1–3) | Contract, simulator and module-separation tests | Review the contracts and the security design; Alpha 1 and Alpha 2 gates |
| Construction (It 4–6) | One scenario end to end per iteration, including alternatives and failures | Checklist of the gates; coverage trend and remaining defects; Beta gate |
| Transition (It 7) | Full regression: client, server and simulators | Release candidate and final gates; final review against the criteria; results feed the self-assessment |

## Current status

| Item | State |
|---|---|
| Report agreed by the team | ✅ Plans v1.0 (D-22); this report updated through the RC gate (CFG-07) |
| CI pipeline | ✅ `.github/workflows/ci.yml` on every PR and push to `develop`: Maven build and client tests (#76) |
| Architecture checks (ArchUnit, enforcer) | ✅ In every build; 0 violations at CFG-07 RC `5da63e2` (14/12) |
| Tests | ✅ **986 Java + 355 client**, all green on a clean clone of the final candidate `21db8a0` (15/12, `mvn -B clean verify` + `node --test`); the same figures on the RC `5da63e2` (14/12) |
| Coverage (last measured, `domain` + `application`) | ✅ 97.6 % lines / 85.8 % branches (CFG-04, JaCoCo). RC gate thresholds raised to 75 % / 60 % and met on `5da63e2` (19/19 modules); Beta met 70 % / 55 % on `7bbef31` |
| Defects found / fixed | #97 (minor, #113), #157 (minor, #160), #159 (trivial, CFG-04), #241 (minor, #277, fixed in CFG-06). Open: **0 critical / 0 major**; #311 minor (CU-04 stale status banner) tracked, non-blocking |
| Characteristics with real evidence | 5 of 5 measured (functional suitability, security, maintainability, reliability, compatibility) |
| Last gate | ✅ [CFG-07 — `1.0.0` — final release](#gate-of-cfg-07--100--final-release), 15/12/2026, **PASS** (FCA/PCA Pablo, verdict Carlos D-36; [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7717593680)). Before: ✅ [CFG-07 — `1.0.0-rc.1` — release candidate](#gate-of-cfg-07--100-rc1--release-candidate), 14/12/2026, **PASS** (verdict Carlos, D-36; [#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7704355020)). Before: ✅ [CFG-06 — `0.7.0-beta.1` — Beta](#gate-of-cfg-06--070-beta1--beta), 14/12/2026, PASS ([#267](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7685909600)); ✅ [CFG-05 — `0.6.0` — internal](#gate-of-cfg-05--060--internal), 12/12/2026; ✅ [CFG-04 — `0.5.0` — internal](#gate-of-cfg-04--050--internal), 07/12/2026; ✅ CFG-03 Alpha 2, 04/12/2026; ✅ CFG-02 Alpha 1, 02/12/2026; ✅ CFG-01, 30/11/2026 |
| Final gate (`1.0.0`) | ✅ **PASS**, 15/12/2026 — FCA and PCA by Pablo on `release/1.0.0` `21db8a0` ([evidence](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7716592152)), verdict by Carlos ([#298](https://github.com/celianunez/2026-ISO2-A1.04/issues/298#issuecomment-7717593680)); released as [`v1.0.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v1.0.0) |

## Related pages

- [12) Testing](12%29-Testing) — test levels, cases and how to run them.
- [Configurations and Releases](Configurations-and-Releases) — the labels whose gates are defined here.
- [03) Budget and Estimation](03%29-Budget-and-Estimation) — the effort this quality level costs.
- [Risks and Open Questions](Risks-and-Open-Questions) — what can invalidate the plan.
