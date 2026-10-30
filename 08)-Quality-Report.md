# 08) Quality Report

<div class="meta"><span class="pill">ISO/IEC 25010</span><span class="pill">5 characteristics</span><span class="pill">Draft, no measurements yet</span></div>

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
| Functional appropriateness | Each use case traces to a story and a component | [02) Use Cases](02%29-Use-Cases), [Architecture](Architecture) | 45 / 45 traced |

**How it is verified:** at least one acceptance test per use-case flow (main, alternative,
exception). The test name references the use case and the requirement, for example
`cu03_cancelAppointment_rejectsPastAppointment`.

## 2. Security

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Confidentiality | Access denied when the role lacks permission | Permission tests per role | Not measured |
| Authenticity | Every request has a valid session | Fake SSO login tests | Not measured |
| Accountability | Every access to clinical data is audited | CU-38 tests, audit log | Not measured |
| Integrity | No real data, credentials or secrets in the repository | Review checklist, secret scan | ✅ Policy defined |

**How it is verified:** permissions are tested per role on the server (not only in the UI); the
simulated SSO rejects missing or invalid sessions; the review checklist blocks any commit with
real patient data, passwords or secrets. This is a hard gate, not a metric.

## 3. Maintainability

| Sub-characteristic | What we measure | Evidence | Status |
|---|---|---|---|
| Modularity | Imports across module boundaries | `ArchUnit` test (proposed) | Not configured |
| Testability | Line coverage on domain and service code | JaCoCo report | Not measured |
| Modifiability | Time to change a contract without breaking others | Review notes, number of modules touched per PR | Not measured |
| Analysability | Every public API type has a Javadoc sentence | Review checklist | ✅ Rule defined |

**How it is verified:** modules communicate only through `api` packages; a build rule fails when a
module imports another module's `internal` package. Coverage is report-only in Iteration 0, then a
proposed minimum of **70 % on domain and service code**, to be confirmed by the team.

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

## Quality gates (every pull request into `develop`)

| # | Gate | Evidence |
|---|---|---|
| 1 | CI is green: `mvn -B verify` compiles and all tests pass | Actions run linked in the PR |
| 2 | Every use case of the iteration has acceptance tests for its main flow and its documented alternatives | Surefire report |
| 3 | Coverage is reported; the 70 % target is checked once the baseline exists | JaCoCo report |
| 4 | The reviewer (never the author) checks scope, interfaces, permissions, data and dependencies | Review comments resolved |
| 5 | The PR states whether an AI agent was used and for what | PR description |
| 6 | Documentation, `CHANGELOG.md` and `DECISIONS.md` are updated when affected | Diff of the PR |

A red build is never merged. AI-generated code is reviewed with the same rigour as human code.

## Quality across the phases

| Phase | Testing focus | Quality review focus |
|---|---|---|
| Inception (It 0) | No executable tests yet; CI runs a first trivial test | Agree this report and the Definition of Done; record decisions |
| Elaboration (It 1–12) | Contract, simulator and module-separation tests | Review the contracts and the security design; set the coverage baseline |
| Construction (It 13–26) | One scenario end to end per iteration, including alternatives and failures | Checklist of the gates; coverage trend and remaining defects |
| Transition (It 27) | Full regression: client, server and simulators | Final review against the criteria; results feed the self-assessment |

## Current status

| Item | State |
|---|---|
| Report agreed by the team | 🟡 Draft, pending review |
| CI pipeline | ❌ Not configured |
| First green test | ❌ Not started |
| Coverage baseline | ❌ Not measured |
| Defects found / fixed | 0 / 0 |
| Characteristics with real evidence | 0 of 5 |

## Related pages

- [12) Testing](12%29-Testing) — test levels, cases and how to run them.
- [03) Budget and Estimation](03%29-Budget-and-Estimation) — the effort this quality level costs.
- [Risks and Open Questions](Risks-and-Open-Questions) — what can invalidate the plan.
