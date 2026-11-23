# 08) Quality Report

<div class="meta"><span class="pill">ISO/IEC 25010</span><span class="pill">5 characteristics</span><span class="pill">Gates per release</span><span class="pill">Draft, no measurements yet</span></div>

This page reports the quality of the product against **ISO/IEC 25010**. It states which
characteristics we prioritise, which sub-characteristics we measure, how we measure them and what
the evidence is. Today there are no measurements because no code exists: the report is a
**baseline**, and it is updated at the end of every iteration.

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
| Functional completeness | Stories implemented / stories planned (26) | Iteration index in [07) Iterations](07%29-Iterations) | 0 / 26 |
| Functional correctness | Acceptance tests passing / acceptance tests written | CI run, Surefire report | Not measured |
| Functional appropriateness | Each use case traces to a story and a component | [02) Use Cases](02%29-Use-Cases), [Architecture](Architecture) | 26 / 26 traced (1 FR : 1 CU, D-23) |

**How it is verified:** at least one acceptance test per use-case flow (main, alternative,
exception). The test name references the use case and the requirement, for example
`cu01_cancelAppointment_rejectsPastAppointment` (server part CU-01-S).

## 2. Security

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Confidentiality | Access denied when the role lacks permission | Permission tests per role | Not measured |
| Authenticity | Every request has a valid session | Fake SSO login tests | Not measured |
| Accountability | Every access to clinical data is audited | CU-19-S tests, audit log | Not measured |
| Integrity | No real data, credentials or secrets in the repository | Review checklist, secret scan | ✅ Policy defined |

**How it is verified:** permissions are tested per role on the server (not only in the UI); the
simulated SSO rejects missing or invalid sessions; the review checklist blocks any commit with
real patient data, passwords or secrets. This is a hard gate, not a metric.

## 3. Maintainability

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Modularity | Imports across module boundaries and cycles | `ArchitectureTest` (ArchUnit) in `mvn -B verify` | ✅ Configured (0 violations) |
| Testability | Line coverage on domain and service code | JaCoCo report | Not measured |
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
| Fault tolerance | The system keeps working when an external system fails | Simulator that crashes or times out | Not measured |
| Recoverability | The failed operation can be retried without corrupting data | Integration tests on the adapter | Not measured |
| Availability of the core path | The report can be written with the PACS down (HU-25) | Acceptance test | Not measured |

**How it is verified:** every adapter has a simulator that can be told to fail. The rule is that a
failure is recorded and **never blocks the rest of the system** (AD-04). An adjustable clock tests
the scheduler without waiting.

## 5. Compatibility

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Interoperability | Client–server contract tests pass after a change | Contract test suite | Not measured |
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
| Report agreed by the team | 🟡 Draft, pending review |
| CI pipeline | 🟡 Defined (`.github/workflows/ci.yml`, branch `development-workflow`), pending merge into `develop` |
| Architecture checks (ArchUnit, enforcer) | 🟡 In the build of `development-workflow`; negative test passed locally |
| First green test | 🟡 Configuration test green locally (6 tests + 2 architecture rules) |
| Coverage baseline | ❌ Not measured |
| Defects found / fixed | 0 / 0 |
| Characteristics with real evidence | 0 of 5 |

## Related pages

- [12) Testing](12%29-Testing) — test levels, cases and how to run them.
- [Configurations and Releases](Configurations-and-Releases) — the labels whose gates are defined here.
- [03) Budget and Estimation](03%29-Budget-and-Estimation) — the effort this quality level costs.
- [Risks and Open Questions](Risks-and-Open-Questions) — what can invalidate the plan.
