# Iteration 6 Page

**Construction** · **13/12/2026** (re-planned by D-62; was 10–12/12 in D-25) · planned in v1.0: W50 · Block 4 — Exploitation

**Configuration:** CFG-06 · `0.7.0-beta.1` · **Beta** — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

Block 4: incidents and surveys, clinical guides, operational metrics, operational reports and global statistics.

- **HU-04: Submit incidents and satisfaction surveys**  
  **As a** patient, **I want** to report incidents and rate the care received, **so that** I contribute to improving the service.

- **HU-05: Consult clinical guides and periodic follow-ups**  
  **As a** patient, **I want** to access clinical guides and my calendar of periodic reviews, **so that** I know which follow-up tests apply to me and when.

- **HU-11: Consult operational metrics of my requests**  
  **As a** physician, **I want** to see waiting times, resource use and follow-up compliance, **so that** I can evaluate how my requests are served.

- **HU-16: Generate operational reports**  
  **As** admissions staff, **I want** to generate reports on occupancy, waits and cancellations, **so that** I can evaluate how the service works.

- **HU-22: Global statistics and usage reports**  
  **As an** administrator, **I want** to see global statistics of the system, **so that** I know its use and performance.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

### Iteration 6 use cases

**Celia** · [PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/45e932cafb7c79ab459884836ec330c08d09fdc3/docs/diagrams/iter06/iter06-use-cases.puml) · [XMI 2.1 for Visual Paradigm](https://github.com/celianunez/2026-ISO2-A1.04/blob/45e932cafb7c79ab459884836ec330c08d09fdc3/docs/diagrams/iter06/iter06-use-cases.xmi) · [PR #290](https://github.com/celianunez/2026-ISO2-A1.04/pull/290)

[![CFG-06 client and server use cases for patients, physicians, admissions staff and administrators](https://github.com/celianunez/2026-ISO2-A1.04/blob/45e932cafb7c79ab459884836ec330c08d09fdc3/docs/diagrams/iter06/iter06-use-cases.png?raw=true)](https://github.com/celianunez/2026-ISO2-A1.04/blob/45e932cafb7c79ab459884836ec330c08d09fdc3/docs/diagrams/iter06/iter06-use-cases.png)

Each row pairs the client and server parts of one use case (D-23, D-24). Patients report incidents, answer surveys and consult guides and follow-ups. Physicians see metrics for their own requests, admissions staff generate operational reports and administrators consult global statistics.

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-04 | Pat·4 | CU-04 ([#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250)) Submit incidents and satisfaction surveys | CU-04-C [#251](https://github.com/celianunez/2026-ISO2-A1.04/issues/251) | CU-04-S [#252](https://github.com/celianunez/2026-ISO2-A1.04/issues/252) | 4 | 6 |
| FR-05 | Pat·5 | CU-05 ([#253](https://github.com/celianunez/2026-ISO2-A1.04/issues/253)) Consult clinical guides and follow-up calendar | CU-05-C [#254](https://github.com/celianunez/2026-ISO2-A1.04/issues/254) | CU-05-S [#255](https://github.com/celianunez/2026-ISO2-A1.04/issues/255) | 4 | 6 |
| FR-11 | Ph·6 | CU-11 ([#256](https://github.com/celianunez/2026-ISO2-A1.04/issues/256)) Consult operational metrics of my requests | CU-11-C [#257](https://github.com/celianunez/2026-ISO2-A1.04/issues/257) | CU-11-S [#258](https://github.com/celianunez/2026-ISO2-A1.04/issues/258) | 4 | 6 |
| FR-16 | Adm·5 | CU-16 ([#259](https://github.com/celianunez/2026-ISO2-A1.04/issues/259)) Generate operational reports | CU-16-C [#260](https://github.com/celianunez/2026-ISO2-A1.04/issues/260) | CU-16-S [#261](https://github.com/celianunez/2026-ISO2-A1.04/issues/261) | 4 | 6 |
| FR-22 | Sys·5 | CU-22 ([#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262)) Consult global statistics and usage reports | CU-22-C [#263](https://github.com/celianunez/2026-ISO2-A1.04/issues/263) | CU-22-S [#264](https://github.com/celianunez/2026-ISO2-A1.04/issues/264) | 4 | 6 |

One use case per functional requirement, with a client part and a server part (D-23, D-24). Issues: milestone [0.7.0-beta.1 · CFG-06 · Iteration 6](https://github.com/celianunez/2026-ISO2-A1.04/milestone/6) (created on 12/12/2026); the specifications in the issues are drafts, reviewed in each issue before the analysis starts (D-35). The flows of each use case and the template are in [02) Use Cases](02%29-Use-Cases).

**Plan of 13/12 (D-62)**

| Time | Deliverable | Owner | Issue |
|---|---|---|---|
| 10:00 | Iteration 6 contracts: modules `radio-feedback` and `radio-metrics`, `IFeedbackService`, `IMetricsService`, `getFollowUpCalendar` | David, co-author Alejandro (review: Carlos or Pablo) | [#249](https://github.com/celianunez/2026-ISO2-A1.04/issues/249), PR [#269](https://github.com/celianunez/2026-ISO2-A1.04/pull/269) |
| 13:00 | Metrics engine of `radio-metrics` (D-11), first part of CU-11-S; CU-16-S and CU-22-S build on it | David | [#258](https://github.com/celianunez/2026-ISO2-A1.04/issues/258) |
| 16:00 | Server parts CU-04-S, CU-05-S, CU-11-S, CU-16-S, CU-22-S, with the JSON examples of their endpoints | George, Pablo, David, Celia, Orhan | [#252](https://github.com/celianunez/2026-ISO2-A1.04/issues/252), [#255](https://github.com/celianunez/2026-ISO2-A1.04/issues/255), [#258](https://github.com/celianunez/2026-ISO2-A1.04/issues/258), [#261](https://github.com/celianunez/2026-ISO2-A1.04/issues/261), [#264](https://github.com/celianunez/2026-ISO2-A1.04/issues/264) |
| 20:00 | Client parts CU-04-C, CU-05-C, CU-11-C, CU-16-C, CU-22-C; code freeze | George, Pablo, David, Celia, Orhan | [#251](https://github.com/celianunez/2026-ISO2-A1.04/issues/251), [#254](https://github.com/celianunez/2026-ISO2-A1.04/issues/254), [#257](https://github.com/celianunez/2026-ISO2-A1.04/issues/257), [#260](https://github.com/celianunez/2026-ISO2-A1.04/issues/260), [#263](https://github.com/celianunez/2026-ISO2-A1.04/issues/263) |
| 20:00 | Architecture review (proposal v1.3) · database restore rehearsal (D-18) | Alejandro · Carlos | [#265](https://github.com/celianunez/2026-ISO2-A1.04/issues/265) · [#266](https://github.com/celianunez/2026-ISO2-A1.04/issues/266) |
| After the freeze | Beta gate (FCA, PCA, adapters failing, walkthrough with the four roles), then release `0.7.0-beta.1` | George (review: David) | [#267](https://github.com/celianunez/2026-ISO2-A1.04/issues/267) |

If a use case is not merged by the code freeze, block 4 is cut use case by use case (project plan), never the gate (D-16, D-17). Open defect carried over from CFG-05: [#241](https://github.com/celianunez/2026-ISO2-A1.04/issues/241) (Alejandro). D-67 and [#271](https://github.com/celianunez/2026-ISO2-A1.04/pull/271) fixed `radio-request` and `radio-image`; the follow-up for `radio-report` ([#273](https://github.com/celianunez/2026-ISO2-A1.04/pull/273), approved by Pablo) is merged, and the one for `radio-execution` ([#272](https://github.com/celianunez/2026-ISO2-A1.04/pull/272)) is waiting for David's review.

**Created by:** David (planning); analysis of each use case by its owner

### CU-04 analysis

**Pablo**, for George · Specification [#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250) · Client [#251](https://github.com/celianunez/2026-ISO2-A1.04/issues/251) · Server [#252](https://github.com/celianunez/2026-ISO2-A1.04/issues/252)

**Robustness analysis (D-33)** · [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-04.puml)

[![CU-04 robustness analysis](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-04-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-04-analysis.png)

**Client and server use cases (D-24)**

```mermaid
flowchart LR
  P[Patient] --> C([CU-04-C Incidents and surveys page])
  C -->|Report an incident about an optional appointment| S([CU-04-S Incidents and satisfaction surveys])
  C -->|Rate the completed tests without a survey| S
  S -->|Read the completed tests of the patient| R([CU-08 Requests, appointments and executions])
  S -->|Read the appointment of an incident| R
  S -->|Audit every read, write and denied access| A([CU-19 Audit])
```

- **Main flow.** The patient writes an incident with a description and, optionally, one of their appointments; the server stores it *open*, audits it and shows the list of their incidents, newest first, with their status.
- **A1-A2.** After a completed test (*performed* or *reported*) the patient answers the survey of that test (three ratings from 1 to 5 and an optional comment), which is not offered again; a patient without incidents sees the empty state.
- **E1-E3.** A blank or too long description, and an appointment that does not exist or is of another patient, are rejected with 400 naming the field (the same answer for both, so the existence of another patient's appointment is not revealed); an unknown test is 404, a test of another patient 403 (the denied access is audited as a failure, as in CU-03, D-56), a test not completed 400 and a survey already answered 409; without a session the server answers 401 and another role receives 403.
- **Rules.** The patient is the one of the session (health card number, D-44), never a parameter; the description has at most 1,000 characters and the ratings go from 1 to 5; there is one survey per completed test; the incident is created *open* and no screen of the staff changes its status in 1.0.0 (D-64).
- **Access to the appointments.** The ownership of the appointment of an incident is checked with the unaudited lookup of `radio-scheduling` (`findAppointmentOwnership`, D-69, as D-67 for the requests), so the appointment of another patient is never read and a denied access leaves no successful read of it in the log (D-10); the patient chooses the appointment from the complete list of their own appointments, past, future and cancelled (D-69), the same ones the server accepts (D-64).

### CU-05 analysis

**Pablo** · Specification [#253](https://github.com/celianunez/2026-ISO2-A1.04/issues/253) · Client [#254](https://github.com/celianunez/2026-ISO2-A1.04/issues/254) · Server [#255](https://github.com/celianunez/2026-ISO2-A1.04/issues/255)

**Robustness analysis (D-33)** · [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05.puml)

[![CU-05 robustness analysis](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-05-analysis.png)

**Client and server use cases (D-24)**

```mermaid
flowchart LR
  P[Patient] --> C([CU-05-C Guides and follow-ups page])
  C -->|Read own calendar and guides| S([CU-05-S Follow-up calendar and clinical guides])
  S -->|Read own active series| F([CU-07 Follow-up series])
  S -->|Read demo guides| T([CU-23 Test catalogue])
  S -->|Audit calendar reads| A([CU-19 Audit])
```

- **Main flow.** The page loads the patient's active follow-up series with their planned dates to come, and shows the guides of the test type selected from the catalogue or from the calendar.
- **A1-A2.** An empty calendar and a test type without guides have their own empty states.
- **E1-E3.** An unknown or malformed test type returns an empty guide list; without a session the server answers 401 and another role receives 403. Dates already gone are omitted, while the date of today keeps the request already generated for it (D-51).

### CU-11 analysis

**David** · Specification [#256](https://github.com/celianunez/2026-ISO2-A1.04/issues/256) · Client [#257](https://github.com/celianunez/2026-ISO2-A1.04/issues/257) · Server [#258](https://github.com/celianunez/2026-ISO2-A1.04/issues/258)

**Robustness analysis (D-33)** · [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-11.puml)

[![CU-11 robustness analysis](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-11-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-11-analysis.png)

**Client and server use cases (D-24)**

```mermaid
flowchart LR
  P[Physician] --> C([CU-11-C My metrics page])
  C -->|Read the metrics of a period| S([CU-11-S Physician metrics])
  S -->|Read own performed requests| R([CU-06 / CU-10 Requests and executions])
  S -->|Read own follow-up dates| F([CU-07 Follow-up series])
  S -->|Read the priority levels| L([CU-17 System parameters])
  S -->|Audit every read| A([CU-19 Audit])
```

- **Main flow.** The physician chooses a period (the last 30 days by default) and the page shows, only for the requests they prescribed (D-47): the average wait from prescription to the first execution by priority level, the tests performed by room or equipment and modality, and the follow-up dates performed on time.
- **A1.** A period without requests gives one empty row per priority level, no resources and nothing due.
- **E1-E2.** An invalid period (end before start, more than 366 days) is rejected by the server (400 on `to`); without a session the server answers 401 and another role receives 403.
- **Rules.** A follow-up date is on time if performed at most 7 days after it, and due if on time or its 7 days are over; a date of an active series that the timer has not generated counts as late once its 7 days are over (D-60), and the dates a suspended series never generated do not count.

### CU-16 analysis

**Celia** · [Specification reviewed by David](https://github.com/celianunez/2026-ISO2-A1.04/issues/259#issuecomment-7678557755) · Client [#260](https://github.com/celianunez/2026-ISO2-A1.04/issues/260) · Server [#261](https://github.com/celianunez/2026-ISO2-A1.04/issues/261) · [PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/69da5e95cf9e76aa0195101824e92608052af5ac/docs/diagrams/iter06/cu-16.puml)

[![CU-16 robustness analysis](https://github.com/celianunez/2026-ISO2-A1.04/blob/69da5e95cf9e76aa0195101824e92608052af5ac/docs/diagrams/iter06/cu-16-analysis.png?raw=true)](https://github.com/celianunez/2026-ISO2-A1.04/blob/69da5e95cf9e76aa0195101824e92608052af5ac/docs/diagrams/iter06/cu-16-analysis.png)

```mermaid
flowchart TD
  A[Admissions staff] --> B([CU-16-C Generate report])
  B --> C([CU-16-S Validate and aggregate])
  A --> D([CU-16-C Download CSV])
  D --> E([CU-16-S Export report])
  E --> C
```

### CU-22 analysis

**Pablo**, for Orhan · Specification [#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262) · Client [#263](https://github.com/celianunez/2026-ISO2-A1.04/issues/263) · Server [#264](https://github.com/celianunez/2026-ISO2-A1.04/issues/264)

**Robustness analysis (D-33)** · [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-22.puml)

[![CU-22 robustness analysis](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-22-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-22-analysis.png)

**Client and server use cases (D-24)**

```mermaid
flowchart LR
  A[Administrator] --> C([CU-22-C Global statistics page])
  C -->|Read the global statistics of a period| S([CU-22-S Global statistics and CSV export])
  S -->|Read the counts by test type| R([CU-08 Requests, appointments and executions])
  S -->|Read the active users| A2([CU-19 Audit])
  S -->|Audit every read| A2
```

- **Main flow.** The administrator chooses a period (the last 30 days by default) and the page shows the totals of active users, prescribed requests, booked appointments and performed tests, with the breakdown by test type and by role.
- **A1.** A period without activity returns zeros and no rows.
- **E1-E2.** An invalid period is rejected by the server (400); without a session the server answers 401 and another role receives 403.
- **Rules.** The totals are the sums of the breakdown, so the screen and the CSV cannot disagree; an active user is a user id with an audit entry recorded with a role, and `anonymous` and the `system` timer never count (D-66); the statistics hold counts only, never personal data.

## Design

Modular monolith (see [Architecture](Architecture), proposal v1.4 after the contracts; v1.5 for the Beta baseline in [#265](https://github.com/celianunez/2026-ISO2-A1.04/issues/265)). Modules created (+) or changed (~) in this iteration (contracts in [#249](https://github.com/celianunez/2026-ISO2-A1.04/issues/249)):

- **+ `radio-feedback`** (C10): patient incidents and the satisfaction survey.
- **+ `radio-metrics`** (C11): one shared metrics engine: physician, operational and global.
- **~ `radio-catalogue`** (C3): clinical guides.
- **~ `radio-request`** (C5): follow-up calendar; `findOwnership`, an ownership check that is not audited (D-67, [#271](https://github.com/celianunez/2026-ISO2-A1.04/pull/271)).
- **~ `radio-scheduling`** (C6): `findAppointmentOwnership`, `getPatientAppointmentsInAnyStatus` and `AppointmentOwnershipDto` for CU-04 (D-69, [#282](https://github.com/celianunez/2026-ISO2-A1.04/pull/282)).
- **~ `radio-execution`** (C7), **~ `radio-report`** (C8) and **~ `radio-image`** (C9): they check who owns the request with `findOwnership` instead of `findById`, so the check no longer leaves an extra read of the request in the audit log (D-67, [#272](https://github.com/celianunez/2026-ISO2-A1.04/pull/272), [#273](https://github.com/celianunez/2026-ISO2-A1.04/pull/273), [#271](https://github.com/celianunez/2026-ISO2-A1.04/pull/271)).
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

### CU-04 design

Drawn from the server code of [PR #282](https://github.com/celianunez/2026-ISO2-A1.04/pull/282) and the client code of [PR #283](https://github.com/celianunez/2026-ISO2-A1.04/pull/283); [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-04.puml).

**Report an incident and answer the survey of a completed test**

[![CU-04-S Report an incident and answer the survey of a completed test](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-04-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-04-server-sequence.png)

**Design classes**

[![CU-04-S Design classes](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-04-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-04-server-classes.png)

### CU-05 design

Drawn from the merged server and client code in [PR #274](https://github.com/celianunez/2026-ISO2-A1.04/pull/274) and [PR #275](https://github.com/celianunez/2026-ISO2-A1.04/pull/275); [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05.puml).

**Consult the calendar and the guides**

[![CU-05-S Consult the clinical guides and the follow-up calendar](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-05-server-sequence.png)

**Design classes**

[![CU-05-S Design classes](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-05-server-classes.png)

*Other iteration diagrams: pending (Visual Paradigm project).*

### CU-11 design

Drawn from the merged server code in [PR #276](https://github.com/celianunez/2026-ISO2-A1.04/pull/276) and the client code in [PR #280](https://github.com/celianunez/2026-ISO2-A1.04/pull/280); [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-11.puml).

**Consult the metrics of my requests**

[![CU-11-S Consult the operational metrics of my requests](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-11-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-11-server-sequence.png)

**Design classes**

[![CU-11-S Design classes](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-11-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-11-server-classes.png)

### CU-16 design

[#281](https://github.com/celianunez/2026-ISO2-A1.04/pull/281) documents the design. The admissions page calls GET `/api/metrics/operational` or its `/export` route with the same dates, test type and priority. Both use the shared metrics engine and record separate READ entries. The period covers at most 366 days in Europe/Madrid.

[![CU-16 consultation and export](https://github.com/celianunez/2026-ISO2-A1.04/blob/69da5e95cf9e76aa0195101824e92608052af5ac/docs/diagrams/iter06/cu-16-server-sequence.png?raw=true)](https://github.com/celianunez/2026-ISO2-A1.04/blob/69da5e95cf9e76aa0195101824e92608052af5ac/docs/diagrams/iter06/cu-16-server-sequence.png)

[![CU-16 design classes](https://github.com/celianunez/2026-ISO2-A1.04/blob/69da5e95cf9e76aa0195101824e92608052af5ac/docs/diagrams/iter06/cu-16-server-classes.png?raw=true)](https://github.com/celianunez/2026-ISO2-A1.04/blob/69da5e95cf9e76aa0195101824e92608052af5ac/docs/diagrams/iter06/cu-16-server-classes.png)

### CU-22 design

Drawn from the merged server code in [PR #278](https://github.com/celianunez/2026-ISO2-A1.04/pull/278) and the client code in [PR #279](https://github.com/celianunez/2026-ISO2-A1.04/pull/279); [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-22.puml).

**Consult the global statistics**

[![CU-22-S Consult the global statistics and usage reports](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-22-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-22-server-sequence.png)

**Design classes**

[![CU-22-S Design classes](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-22-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-22-server-classes.png)

**Created by:** to be assigned

## Implementation

### CU-04 implementation and tests

**Pablo**, with George as co-author · Client [#283](https://github.com/celianunez/2026-ISO2-A1.04/pull/283) merged at [`7ed3f8f`](https://github.com/celianunez/2026-ISO2-A1.04/commit/7ed3f8f900a715e01d130f7f152923330aaab476) · Server [#282](https://github.com/celianunez/2026-ISO2-A1.04/pull/282) merged at [`d9feb17`](https://github.com/celianunez/2026-ISO2-A1.04/commit/d9feb176cb3f5b2801e53380fb830ca02f0e7844) · [FR-04 traceability](Requirements-Traceability-Matrix)

| Part | Implementation and evidence |
|---|---|
| Client | `radio-app/src/main/resources/static/cu-04/`; patient-only menu entry and `?demo=patient`; `cu-04.test.mjs` (19), including the checks of the form, the survey that is not offered again, the messages of the server (400 and 409), the permissions (403 and 401), the selector with the past, the future and the cancelled appointments, the form hidden until the role of the session is verified and the write confirmed even when the list cannot be refreshed. |
| Server | `FeedbackService`, `FeedbackController`, `FeedbackIncident` and `FeedbackSurvey`; `FeedbackServiceTest` (18 cases: main flow, A1, A2, E1, E2, the permissions and the audit) and `FeedbackWebTest` (11 HTTP cases: 201, 400, 403, 404 and 409), plus `FeedbackOwnershipIT` (2 cases in `radio-app`) with the real lookup of the ownership and the real audit. |
| Read | `GET /api/feedback/incidents` returns the incidents of the patient, newest first; `GET /api/feedback/tests-awaiting-survey` returns the completed tests whose survey is not answered yet; `GET /api/feedback/appointments` returns every appointment of the patient, past, future and cancelled (D-69), the same ones the server accepts (D-64). |
| Write | `POST /api/feedback/incidents` stores the incident, *open*, and audits it in the transaction; `POST /api/feedback/surveys/{requestId}` stores the answers of a completed test, with one survey per test (unique constraint on `request_id`). |
| Permissions | All the endpoints require the `PATIENT` role and the patient of the session is the only patient read or written (D-44/D-59); the ownership of the appointment of an incident is checked with the unaudited lookup of `radio-scheduling` (`findAppointmentOwnership`, D-69), so a denied access leaves no successful read of another patient's appointment; every read and every write is audited (D-10) and the denied accesses are audited as failures. |

Both PRs passed CI, were reviewed by DavidVillanueva2 and ZacKr0on and were squash-merged into `develop` (`d9feb17` server, `7ed3f8f` client). The specification in [#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250) passed the D-35 review (ZacKr0on, 13/12) and the decision D-69 was confirmed by the owner of `radio-scheduling` (Celia, 13/12). The issues [#250](https://github.com/celianunez/2026-ISO2-A1.04/issues/250), [#251](https://github.com/celianunez/2026-ISO2-A1.04/issues/251) and [#252](https://github.com/celianunez/2026-ISO2-A1.04/issues/252) are closed. Release CFG-06 `0.7.0-beta.1` remains pending.

**Created by:** Pablo (George, co-author)

### CU-05 implementation and tests

**Pablo** · Client [#275](https://github.com/celianunez/2026-ISO2-A1.04/pull/275) merged at [`5cca472`](https://github.com/celianunez/2026-ISO2-A1.04/commit/5cca4724b23564817fcdd05e8095d4c30572962f) · Server [#274](https://github.com/celianunez/2026-ISO2-A1.04/pull/274) merged at [`edd633e`](https://github.com/celianunez/2026-ISO2-A1.04/commit/edd633eae9040921053101f398a3d6d62cdf727f) · [FR-05 traceability](Requirements-Traceability-Matrix)

| Part | Implementation and evidence |
|---|---|
| Client | `radio-app/src/main/resources/static/cu-05/`; patient-only menu entry and `?demo=patient`; `cu-05.test.mjs` (9), including the stale-response race and clearing the previous guide while loading another. |
| Server | `FollowUpCalendarController`, `FollowUpService` and `CatalogueService`; `FollowUpCalendarTest` (7 cases: 4 service/REST methods plus 3 forbidden roles), `CatalogueServiceTest` (guide cases) and `CatalogueServiceContractTest` (guide cases). |
| Read | `GET /api/requests/follow-up/calendar` returns only the patient's active series and planned dates to come; every returned series is audited. `GET /api/catalogue/test-types/{code}/guides` returns demo guides or an empty list. |
| Permissions | The calendar requires the `PATIENT` role and takes the patient from the session, never from a parameter (D-44/D-59). |

Both PRs passed CI, were reviewed by ZacKr0on and were squash-merged into `develop`. The implementation issues [#253](https://github.com/celianunez/2026-ISO2-A1.04/issues/253), [#254](https://github.com/celianunez/2026-ISO2-A1.04/issues/254) and [#255](https://github.com/celianunez/2026-ISO2-A1.04/issues/255) are closed. Release CFG-06 `0.7.0-beta.1` remains pending.

**Created by:** Pablo

### CU-11 implementation and tests

**David** · Client [#280](https://github.com/celianunez/2026-ISO2-A1.04/pull/280) merged at [`bfc43aa`](https://github.com/celianunez/2026-ISO2-A1.04/commit/bfc43aa) · Server [#276](https://github.com/celianunez/2026-ISO2-A1.04/pull/276) merged at [`1bdd74c`](https://github.com/celianunez/2026-ISO2-A1.04/commit/1bdd74c) · [FR-11 traceability](Requirements-Traceability-Matrix)

| Part | Implementation and evidence |
|---|---|
| Client | `radio-app/src/main/resources/static/cu-11/`; physician-only menu entry *My metrics* and `?demo=physician`; `cu-11.test.mjs` (13): the hand calculation, only the period sent (never the physician), the empty period, invalid periods on the client and on the server, 401/403, the demo, the period chosen by the server around midnight in Madrid with a browser in another time zone, and the retry after a failed first load. |
| Server | `MetricsService`, `PhysicianMetricsCalculator`, `MetricsQueries`, `ActiveSeries` and `PeriodBounds`; `PhysicianMetricsControllerTest` (11 HTTP cases: two physicians, hand calculation, empty period, edge days, 366/367 days, 401/403, audit, overdue dates not generated and suspended series), `PhysicianMetricsCalculatorTest` (7), `ActiveSeriesTest` (5), `PeriodBoundsTest` (5) and `MetricsIT` on the real schema. |
| Read | `GET /api/metrics/physician?from=&to=` (the last 30 days without dates) returns the wait by priority, the use of resources and the follow-up compliance; read-only queries on the tables of the other modules (D-63). |
| Permissions | The endpoint and the service require the `PHYSICIAN` role and take the physician from the session (D-47); every read is audited with `metrics/physician/{from}/{to}` (D-10). |

The server PR [#276](https://github.com/celianunez/2026-ISO2-A1.04/pull/276) was reviewed by ZacKr0on and squash-merged into `develop` as `1bdd74c` (13/12), after the requested change on the follow-up denominator (D-60). The client PR [#280](https://github.com/celianunez/2026-ISO2-A1.04/pull/280) was reviewed by ZacKr0on and squash-merged as `bfc43aa` (13/12), after the requested changes (the initial period chosen by the server in Europe/Madrid, D-63, and the form kept after a failed first load). The specification in [#256](https://github.com/celianunez/2026-ISO2-A1.04/issues/256) passed the D-35 review (ZacKr0on, 13/12). The issues [#256](https://github.com/celianunez/2026-ISO2-A1.04/issues/256), [#257](https://github.com/celianunez/2026-ISO2-A1.04/issues/257) and [#258](https://github.com/celianunez/2026-ISO2-A1.04/issues/258) are closed. Release CFG-06 `0.7.0-beta.1` remains pending.

**Created by:** David

### CU-16 implementation and tests

- **Server** [#261](https://github.com/celianunez/2026-ISO2-A1.04/issues/261) → [#284](https://github.com/celianunez/2026-ISO2-A1.04/pull/284). `OperationalReportControllerTest` covers two rooms, CSV parity, audit, combined filters, empty results, invalid input and access control. [Server CI](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/49152566310).
- **Client** [#260](https://github.com/celianunez/2026-ISO2-A1.04/issues/260) → [#285](https://github.com/celianunez/2026-ISO2-A1.04/pull/285). Five tests in `cu-16.test.mjs` cover Madrid dates, filters, empty results, retry, stale responses and access checks. [Client CI](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/49152896127).

[#259](https://github.com/celianunez/2026-ISO2-A1.04/issues/259) was verified on `develop` at `6f112bf` after the approved merges of documentation (#281), server (#284) and client (#285). Actual effort was 11 h (3 h client and 8 h server).

David checked the two-room calculation in the review of #284. The integrated Spring/H2 check with the client running in Node and a simulated DOM reproduced 25% occupancy per room (15/60 min), a 1.50-day average wait and 33.33% cancellations (1/3). The CSV matched all displayed figures for the full selection, CT-HEAD with URGENT (one cancellation) and RX-THORAX with ROUTINE (no activity). The Beta release remains pending.

### CU-22 implementation and tests

**Pablo**, with Orhan as co-author · Client [#279](https://github.com/celianunez/2026-ISO2-A1.04/pull/279) merged at [`c8d0167a`](https://github.com/celianunez/2026-ISO2-A1.04/commit/c8d0167a) · Server [#278](https://github.com/celianunez/2026-ISO2-A1.04/pull/278) merged at [`be61cb0`](https://github.com/celianunez/2026-ISO2-A1.04/commit/be61cb0) · [FR-22 traceability](Requirements-Traceability-Matrix)

| Part | Implementation and evidence |
|---|---|
| Client | `radio-app/src/main/resources/static/cu-22/`; administrator-only menu entry and `?demo=admin`; `cu-22.test.mjs` (13), including the export of the period on the screen even if the fields hold another one and the retry after a failed first load. |
| Server | `MetricsService`, `GlobalStatisticsCalculator`, `GlobalStatisticsCsv` and the five read-only queries of `MetricsQueries`; `GlobalStatisticsControllerTest` (11 HTTP cases: hand calculation, empty period, invalid period, 401/403 and the two audit resources), `GlobalStatisticsCalculatorTest` (3) and `GlobalStatisticsIT` (1) on the real schema. |
| Read | `GET /api/metrics/global` returns the totals and the two breakdowns; `GET /api/metrics/global/export` returns the same figures as a CSV in long format (`Kind,Metric,Scope,Value`, UTF-8), with the name `global-statistics-{from}-{to}.csv`. |
| Permissions | Both endpoints require the `ADMINISTRATOR` role; every read is audited, with `metrics/global/{from}/{to}` for the consultation and `metrics/global/export/{from}/{to}` for the download (D-10). |

The server PR [#278](https://github.com/celianunez/2026-ISO2-A1.04/pull/278) was reviewed by DavidVillanueva2 and squash-merged into `develop` as `be61cb0` (13/12). The client PR [#279](https://github.com/celianunez/2026-ISO2-A1.04/pull/279) was reviewed by ZacKr0on and squash-merged as `c8d0167a` (13/12); the requested change of the review (the export follows the period on the screen) is applied. The specification in [#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262) passed the D-35 review (ZacKr0on, 13/12). The issues [#262](https://github.com/celianunez/2026-ISO2-A1.04/issues/262), [#263](https://github.com/celianunez/2026-ISO2-A1.04/issues/263) and [#264](https://github.com/celianunez/2026-ISO2-A1.04/issues/264) are closed. Release CFG-06 `0.7.0-beta.1` remains pending.

**Created by:** Pablo (Orhan, co-author)

### Documentation of the iteration

**CFG-06 · Beta candidate · 14 December 2026**

All five use cases and their ten client and server issues are closed in [milestone 6](https://github.com/celianunez/2026-ISO2-A1.04/milestone/6). Patients can report incidents, answer surveys and consult guides and follow-ups (CU-04 and CU-05). Physicians can review metrics for their own requests (CU-11), admissions staff can export operational reports (CU-16), and administrators can review global statistics (CU-22).

| Project record | Evidence |
|---|---|
| Requirements and design | The [use case diagram](#iteration-6-use-cases) pairs each client with its server. The [traceability matrix](Requirements-Traceability-Matrix) links FR-04, FR-05, FR-11, FR-16 and FR-22 to their issues, implementations and tests. |
| Candidate code | [Release branch](https://github.com/celianunez/2026-ISO2-A1.04/tree/release/0.7.0-beta.1) · [Tested revision `fdd2541`](https://github.com/celianunez/2026-ISO2-A1.04/commit/fdd254130e51f762ba59a4ecd772ee9a81e5f4cb) · [Change log](https://github.com/celianunez/2026-ISO2-A1.04/blob/fdd254130e51f762ba59a4ecd772ee9a81e5f4cb/CHANGELOG.md) |
| Architecture | [Proposal v1.6](https://github.com/celianunez/2026-ISO2-A1.04/blob/fdd254130e51f762ba59a4ecd772ee9a81e5f4cb/docs/architecture/architecture-proposal.md) incorporates the feedback and metrics modules and the appointment ownership check in [D-69](https://github.com/celianunez/2026-ISO2-A1.04/blob/fdd254130e51f762ba59a4ecd772ee9a81e5f4cb/DECISIONS.md). [PR #288](https://github.com/celianunez/2026-ISO2-A1.04/pull/288) was merged. [#265](https://github.com/celianunez/2026-ISO2-A1.04/issues/265) tracks the final review. |
| Database recovery | Carlos followed the [restore procedure](https://github.com/celianunez/2026-ISO2-A1.04/blob/fdd254130e51f762ba59a4ecd772ee9a81e5f4cb/docs/testing/restore-rehearsal.md) on the candidate. The [recorded run](https://github.com/celianunez/2026-ISO2-A1.04/issues/266#issuecomment-7682959374) passed after the startup timeout was extended. A second team member must repeat the procedure independently. |
| Beta gate | The JavaScript suite passed 351/351. On the [candidate build](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7683052088), branch coverage reached 50% in the domain packages of both `radio-feedback` and `radio-execution`, below the 55% minimum. [PR #289](https://github.com/celianunez/2026-ISO2-A1.04/pull/289) adds targeted tests. |

**Release status.** ✅ [The Beta gate](https://github.com/celianunez/2026-ISO2-A1.04/issues/267#issuecomment-7685883652) passed on 14/12/2026: full Maven verification (983 tests), the SSO, HCE and PACS adapters with their simulators failing, 79/79 API checks across the 26 use cases, the four-role browser walkthrough, the restore rehearsal ([#266](https://github.com/celianunez/2026-ISO2-A1.04/issues/266)) and the functional and physical audits. The first candidate missed the coverage gate and was fixed with tests ([#289](https://github.com/celianunez/2026-ISO2-A1.04/pull/289)). Release [#291](https://github.com/celianunez/2026-ISO2-A1.04/pull/291), tagged [`v0.7.0-beta.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.7.0-beta.1) and `cfg-iter06` on `bed5142`; back-merge [#292](https://github.com/celianunez/2026-ISO2-A1.04/pull/292) and `0.8.0-SNAPSHOT` [#293](https://github.com/celianunez/2026-ISO2-A1.04/pull/293). See [Configurations and Releases](Configurations-and-Releases).

**Created by:** Celia

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 20 | 54 | 27 | ✅ Done — all five use cases merged; Beta gate passed and `v0.7.0-beta.1` released on 14/12/2026. Real hours: [#301](https://github.com/celianunez/2026-ISO2-A1.04/issues/301) |
