# 12) Testing

<div class="meta"><span class="pill">JUnit 5</span><span class="pill">Surefire + JaCoCo</span><span class="pill">Tests derived from use cases</span><span class="pill">0 tests written</span></div>

Testing is the discipline that closes each iteration: a use case is not delivered until its main
flow, its alternative flows and its exceptions have a test. This page holds the strategy, the test
cases and the current results. The quality characteristics they support are in
[08) Quality Report](08%29-Quality-Report).

## Strategy

- **One use case, one set of tests.** The test names reference the use case and the requirement.
- **Humans design the cases.** The AI agent may write the starting code, but a person decides what
  must be true and reviews the result.
- **Tests run automatically** with `mvn -B verify`, locally and in GitHub Actions on every PR.
- **No new testing dependency** without a line in `DECISIONS.md`.
- **Fictitious data only.** Never real patient data.

## Test levels

| Level | Scope | Tool | When |
|---|---|---|---|
| Unit | One class or one domain rule, with collaborators mocked | JUnit 5 | While implementing |
| Integration | Module + persistence or module + adapter | JUnit 5 + H2 / simulator | Before the PR |
| Contract | Client–server and module–module interfaces | JUnit 5 | When a signature changes |
| Acceptance | A full use-case flow, including alternatives and exceptions | JUnit 5 + simulator | Before closing the iteration |

## From use case to test case

For each use case:

1. Take the main flow: one happy-path acceptance test.
2. Take each alternative flow: one test per documented alternative.
3. Take each exception: one test per exception, including the failure of an external system.
4. Add the permission test: the role that must not do it, must not be able to.
5. Add the audit test when the flow touches clinical data (CU-38).

## Test case template

| Field | Content |
|---|---|
| ID | `TC-CU03-01` |
| Use case / requirement | CU-03 / FR-01 |
| Level | Acceptance |
| Preconditions | Authenticated patient with a future appointment |
| Input | Appointment id, confirm = true |
| Expected result | Appointment `cancelled`, slot freed, notification queued, audit record written |
| Type | Main flow / alternative / exception / permission |
| Status | ☐ Not written · ☐ Written · ☐ Passing · ☐ Failing |

## Test cases

The table is filled as each iteration starts. The two examples below show the expected level of
detail; the rest follow the same shape.

| ID | Use case | Type | Scenario | Expected result | Status |
|---|---|---|---|---|---|
| TC-CU03-01 | CU-03 Cancel appointment | Main | Patient cancels a future appointment | Status `cancelled`, slot free, notice sent, audit written | ☐ |
| TC-CU03-02 | CU-03 Cancel appointment | Alternative | Patient opens the confirmation and goes back | No change, back to the list | ☐ |
| TC-CU03-03 | CU-03 Cancel appointment | Exception | Appointment is in the past or belongs to another patient | Operation denied, nothing changes | ☐ |
| TC-CU03-04 | CU-03 Cancel appointment | Exception | Notification channel fails | Appointment stays cancelled, notice retried | ☐ |
| TC-CU28-01 | CU-28 Assign appointment | Main | Admissions books a compatible free slot | Status `scheduled`, notice sent, slot blocked | ☐ |
| TC-CU28-02 | CU-28 Assign appointment | Exception | Slot overlaps another appointment on the same resource | Booking rejected, no partial write | ☐ |
| TC-CU28-03 | CU-28 Assign appointment | Permission | Patient tries to book an appointment | Denied on the server, not only hidden in the UI | ☐ |
| TC-CU21-01 | CU-21 View images | Exception | PACS unavailable | Clear message, report can still be written | ☐ |
| TC-CU38-01 | CU-38 Audit access | Main | Any role opens clinical data | Audit record with user, date, action, resource | ☐ |

The full catalogue grows with the iterations. Each iteration page links its use cases, and its
Definition of Done requires the corresponding tests.

## How to run

```bash
mvn -B verify          # compile, unit + integration tests, coverage report
mvn -B test            # tests only
```

- **Surefire** produces the test report; **JaCoCo** produces the coverage report.
- Both are attached to the pull request.
- In CI, `.github/workflows/ci.yml` runs `mvn -B verify` on every PR into `develop` or `main`.

## Coverage

| Scope | Target | Current |
|---|---|---|
| Domain and service code | ≥ 70 % lines (proposed) | Not measured |
| Adapters and controllers | Report only | Not measured |
| Overall | Report only | Not measured |

Coverage is a signal, not a goal: a high number with no assertions is worse than a lower number
with meaningful tests.

## Defect log

| ID | Iteration | Description | Severity | Status | Fixed in |
|---|---|---|---|---|---|
| – | – | No defects recorded yet | – | – | – |

Every defect found in an iteration is fixed inside that iteration's feature branch with
`fix(CUxx): ... (#issue)`.

## Current status

| Item | State |
|---|---|
| Test strategy agreed | 🟡 Draft, pending review |
| CI pipeline | 🟡 Defined (`.github/workflows/ci.yml`, branch `development-workflow`), pending merge into `develop` |
| First test written | 🟡 Configuration test: 6 unit tests + 2 architecture rules (`ArchitectureTest`), green locally |
| Acceptance tests | 0 |
| Coverage baseline | ❌ Not measured |
| Regression suite | ❌ Not started |

## Related pages

- [08) Quality Report](08%29-Quality-Report) — the characteristics these tests support.
- [02) Use Cases](02%29-Use-Cases) — the flows the cases come from.
- [07) Iterations](07%29-Iterations) — which iteration delivers which use case.
- [Configuration Test](Configuration-Test) — the first green test of the pipeline.
