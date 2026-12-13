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

*Use case diagram: pending.*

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

If a use case is not merged by the code freeze, block 4 is cut use case by use case (project plan), never the gate (D-16, D-17). Open defect carried over from CFG-05: [#241](https://github.com/celianunez/2026-ISO2-A1.04/issues/241) (Alejandro). D-67 and [#271](https://github.com/celianunez/2026-ISO2-A1.04/pull/271) fixed `radio-request` and `radio-image`; the follow-ups for `radio-execution` ([#272](https://github.com/celianunez/2026-ISO2-A1.04/pull/272)) and `radio-report` ([#273](https://github.com/celianunez/2026-ISO2-A1.04/pull/273)) are still draft.

**Created by:** David (planning); analysis of each use case by its owner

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

## Design

Modular monolith (see [Architecture](Architecture), proposal v1.4 after the contracts; v1.5 for the Beta baseline in [#265](https://github.com/celianunez/2026-ISO2-A1.04/issues/265)). Modules created (+) or changed (~) in this iteration (contracts in [#249](https://github.com/celianunez/2026-ISO2-A1.04/issues/249)):

- **+ `radio-feedback`** (C10): patient incidents and the satisfaction survey.
- **+ `radio-metrics`** (C11): one shared metrics engine: physician, operational and global.
- **~ `radio-catalogue`** (C3): clinical guides.
- **~ `radio-request`** (C5): follow-up calendar.
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

### CU-05 design

Drawn from the merged server and client code in [PR #274](https://github.com/celianunez/2026-ISO2-A1.04/pull/274) and [PR #275](https://github.com/celianunez/2026-ISO2-A1.04/pull/275); [PlantUML source](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05.puml).

**Consult the calendar and the guides**

[![CU-05-S Consult the clinical guides and the follow-up calendar](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-05-server-sequence.png)

**Design classes**

[![CU-05-S Design classes](https://raw.githubusercontent.com/wiki/celianunez/2026-ISO2-A1.04/docs/diagrams/iter06/cu-05-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/wiki/docs/diagrams/iter06/cu-05-server-classes.png)

*Other iteration diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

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

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 20 | 54 | 27 | In progress — CU-05 done; CU-22 in review (#278, #279); CU-04, CU-11 and CU-16 pending |
