# Iteration 5 Page

**Construction** · **08/12/2026 → 09/12/2026** (re-planned, D-25) · planned in v1.0: W49 · Block 3b — Follow-up and lists

**Configuration:** CFG-05 · `0.6.0` · internal ✅ [`cfg-iter05`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter05) — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

Second half of block 3: periodic follow-ups, request status, daily worklists, the waiting list and the patient's test history.

- **HU-07: Order periodic follow-up tests**  
  **As a** physician, **I want** to order tests with a recurrence interval, **so that** future booking needs are generated automatically.

- **HU-08: Follow the status of my requests and see the agendas**  
  **As a** physician, **I want** to see the status of my requests and the available agendas, **so that** I know when the tests will be performed.

- **HU-14: Manage daily worklists**  
  **As** admissions staff, **I want** to generate and manage the daily worklist of the medical staff, **so that** the working day is organised.

- **HU-15: Manage waiting lists and priorities**  
  **As** admissions staff, **I want** to manage the waiting list, the priority levels and the slots that are freed, **so that** the most urgent cases are attended first.

- **HU-03: Consult my test history**  
  **As a** patient, **I want** to consult the diagnostic tests performed on me, **so that** I have access to my history.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

### Iteration 5 use cases

**Celia** · [PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/5faee8fba87abf13288aa03139fed5d4be667390/docs/diagrams/iter05/iter05-use-cases.puml) · [XMI 2.1 for Visual Paradigm](https://github.com/celianunez/2026-ISO2-A1.04/blob/5faee8fba87abf13288aa03139fed5d4be667390/docs/diagrams/iter05/iter05-use-cases.xmi) · [PR #242](https://github.com/celianunez/2026-ISO2-A1.04/pull/242)

[![CFG-05 client and server use cases for patients, physicians and admissions](https://github.com/celianunez/2026-ISO2-A1.04/raw/5faee8fba87abf13288aa03139fed5d4be667390/docs/diagrams/iter05/iter05-use-cases.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/5faee8fba87abf13288aa03139fed5d4be667390/docs/diagrams/iter05/iter05-use-cases.png)

Each row pairs the client and server parts of one use case (D-23, D-24). The scheduler generates due requests for CU-07. Admissions retrieves CU-15 proposals on demand (D-53).

### CU-14 analysis

**Pablo** · Specification: [#201](https://github.com/celianunez/2026-ISO2-A1.04/issues/201) · Client [#202](https://github.com/celianunez/2026-ISO2-A1.04/issues/202) · Server [#203](https://github.com/celianunez/2026-ISO2-A1.04/issues/203)

**Robustness analysis (D-33)** · [PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14.puml) · [Documentation PR #238](https://github.com/celianunez/2026-ISO2-A1.04/pull/238)

[![CU-14 robustness analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14-analysis.png)

**Client and server use cases (D-24)**

```mermaid
flowchart LR
  A[Admissions staff] --> C([CU-14-C Daily worklist])
  C -->|Query and reassign| S([CU-14-S Worklist service])
  S -->|Read compatible rooms| T([CU-05 Test catalogue])
  S -->|Read room schedule| G([CU-17 Configuration])
  S -->|Audit access and changes| U([CU-19 Audit])
  S -->|Notify after room change| N([CU-02 Notifications])
```

- **Main flow.** Admissions selects a date (today by default) and optional room/equipment and professional filters. The server returns matching appointments in start-time and id order, including their current status; the page groups them by room and professional.
- **A1–A2.** An empty day or filter returns an empty list. Refresh queries current data, so cancellations and other changes since the previous read are shown.
- **Reassignment.** Admissions confirms a target room and/or professional. The server locks the request and target room, reloads the appointment for update, and rejects cancelled or already-started appointments. A room change keeps the time and checks test-type compatibility, opening hours and overlap. The notification to the patient and audit entry are in the reassignment transaction. A professional-only change does not notify the patient.
- **E1–E4.** An incompatible, closed or occupied room is rejected without changing the appointment; an unknown appointment returns 404; invalid input is rejected; a missing session returns 401 and a user without the admissions role receives 403. Every returned appointment and reassignment is audited.

### CU-15 analysis

**Created by:** Celia · [Specification and review #204](https://github.com/celianunez/2026-ISO2-A1.04/issues/204)

**Client and server use cases (D-24)**

```mermaid
flowchart LR
  A[Admissions staff] --> C([CU-15-C Waiting list])
  C --> S([CU-15-S Order requests and propose slots])
  C -->|Confirm| B([CU-13 Book appointment])
  S -->|Read levels| L([CU-17 Priority levels])
  S -->|Record access and changes| T([CU-19 Audit])
```

**Robustness analysis (D-33)** · [PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/0ae4d5b8bfd11425ed984e3b2e100560f4015608/docs/diagrams/iter05/cu-15.puml) · [#234](https://github.com/celianunez/2026-ISO2-A1.04/pull/234)

[![CU-15 robustness analysis](https://github.com/celianunez/2026-ISO2-A1.04/raw/0ae4d5b8bfd11425ed984e3b2e100560f4015608/docs/diagrams/iter05/cu-15-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/0ae4d5b8bfd11425ed984e3b2e100560f4015608/docs/diagrams/iter05/cu-15-analysis.png)

- **Main flow.** Admissions views requests ordered by configured priority rank, oldest prescription, then lowest request ID. Each row shows the patient, test, priority and waiting time. Changing priority requires a justification and stores the previous level, new level, reason, actor and time in priority history. The same transaction records the CHANGE_PRIORITY audit event.
- **A1–A3.** Each future cancellation slot that is still free can suggest the first pending request of the same test type. Admissions can book it through CU-13 or hide the suggestion until the next refresh. The same-rank, same-date tie uses the lowest request ID. An empty list has its own state.
- **E1–E4.** Reject a missing justification, unknown priority or request that is no longer pending. Omit a proposal when there is no compatible request. The server requires an authenticated Admissions user (401/403). If the slot is taken or the request ceases to be pending before confirmation, show the error and refresh the proposals.
- **E5.** A concurrent priority change returns HTTP 409. Refresh the list, keep the justification and let Admissions decide whether to resubmit.

### CU-07 analysis

Drawn from the specification in [#195](https://github.com/celianunez/2026-ISO2-A1.04/issues/195) and the merged server of [PR #227](https://github.com/celianunez/2026-ISO2-A1.04/pull/227); source and diagrams added in [PR #230](https://github.com/celianunez/2026-ISO2-A1.04/pull/230). These links are pinned to squash commit [`651668c`](https://github.com/celianunez/2026-ISO2-A1.04/commit/651668ca388c650854cac6108a0e0561ece391ab) on `develop`.

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07.puml)

**Robustness analysis**

[![CU-07 Order periodic follow-up tests analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-analysis.png)

### CU-08 analysis

Drawn from the specification in [#198](https://github.com/celianunez/2026-ISO2-A1.04/issues/198) and the server of [PR #235](https://github.com/celianunez/2026-ISO2-A1.04/pull/235) (D-61); source and diagrams in [PR #237](https://github.com/celianunez/2026-ISO2-A1.04/pull/237). Done by David for Orhan, owner of CU-08, with Orhan as co-author. These links are pinned to commit [`880f319`](https://github.com/celianunez/2026-ISO2-A1.04/commit/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d) on `develop`.

**Client and server use cases (D-24)**

```mermaid
flowchart LR
  P[Physician] --> C([CU-08-C My requests])
  C -->|List with filters| S([CU-08-S Requests of the physician])
  C -->|Free slots, read only| A([CU-13 Agenda query])
  S -->|Own requests only| R([CU-06 Prescribed requests])
  S -->|Current appointment| A
  C -->|Test types| K([CU-05 Test catalogue])
  C -->|Priority levels| L([CU-17 Configuration])
  R -->|Record reads| T([CU-19 Audit])
```

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d/docs/diagrams/iter05/cu-08.puml)

**Robustness analysis**

[![CU-08 Track my requests and consult the agendas analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d/docs/diagrams/iter05/cu-08-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d/docs/diagrams/iter05/cu-08-analysis.png)

- **Main flow.** The physician sees the requests they prescribed (D-47), newest first, with patient, test type, priority, status and, for a scheduled one, the date and room of its appointment (D-49); they filter by patient, priority and status (D-55). *Available agenda* shows the free slots of a test type in a period with the rules of CU-13, read only.
- **A1–A2.** No request matches the filters, or no slot is free in the period: the page says so and keeps the filters.
- **E1–E3.** An unknown status or priority, or a period whose end is before its start, is 400. No session is 401; another role is 403, and a physician cannot book (403, CU-13). The requests of another physician are never returned. Nothing changes; every read is audited (D-10).

### CU-03 analysis

Drawn from the specification reviewed in [#207](https://github.com/celianunez/2026-ISO2-A1.04/issues/207); source and diagram added in [PR #232](https://github.com/celianunez/2026-ISO2-A1.04/pull/232). These links are pinned to squash commit [`ca44596`](https://github.com/celianunez/2026-ISO2-A1.04/commit/ca445966d1fb4f61931ee349e0fbbc5ca8b89192) on `develop`.

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/ca445966d1fb4f61931ee349e0fbbc5ca8b89192/docs/diagrams/iter05/cu-03.puml)

**Robustness analysis**

[![CU-03 Consult my test history analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/ca445966d1fb4f61931ee349e0fbbc5ca8b89192/docs/diagrams/iter05/cu-03-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/ca445966d1fb4f61931ee349e0fbbc5ca8b89192/docs/diagrams/iter05/cu-03-analysis.png)

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-07 | Ph·2 | CU-07 ([#195](https://github.com/celianunez/2026-ISO2-A1.04/issues/195)) Order periodic follow-up tests | CU-07-C [#196](https://github.com/celianunez/2026-ISO2-A1.04/issues/196) | CU-07-S [#197](https://github.com/celianunez/2026-ISO2-A1.04/issues/197) | 3 | 5 |
| FR-08 | Ph·3 | CU-08 ([#198](https://github.com/celianunez/2026-ISO2-A1.04/issues/198)) Track my requests and consult the agendas | CU-08-C [#199](https://github.com/celianunez/2026-ISO2-A1.04/issues/199) | CU-08-S [#200](https://github.com/celianunez/2026-ISO2-A1.04/issues/200) | 3 | 5 |
| FR-14 | Adm·3 | CU-14 ([#201](https://github.com/celianunez/2026-ISO2-A1.04/issues/201)) Manage daily worklists | CU-14-C [#202](https://github.com/celianunez/2026-ISO2-A1.04/issues/202) | CU-14-S [#203](https://github.com/celianunez/2026-ISO2-A1.04/issues/203) | 3 | 5 |
| FR-15 | Adm·4 | CU-15 ([#204](https://github.com/celianunez/2026-ISO2-A1.04/issues/204)) Manage waiting lists and priorities | CU-15-C [#205](https://github.com/celianunez/2026-ISO2-A1.04/issues/205) | CU-15-S [#206](https://github.com/celianunez/2026-ISO2-A1.04/issues/206) | 3 | 5 |
| FR-03 | Pat·3 | CU-03 ([#207](https://github.com/celianunez/2026-ISO2-A1.04/issues/207)) Consult my test history | CU-03-C [#208](https://github.com/celianunez/2026-ISO2-A1.04/issues/208) | CU-03-S [#209](https://github.com/celianunez/2026-ISO2-A1.04/issues/209) | 3 | 5 |

One use case per functional requirement, with a client part and a server part (D-23, D-24). Issues: milestone [0.6.0 · CFG-05 · Iteration 5](https://github.com/celianunez/2026-ISO2-A1.04/milestone/5) (created on 07/12/2026); the specifications in the issues are drafts, reviewed in each issue before the analysis starts (D-35). Contracts first: [#194](https://github.com/celianunez/2026-ISO2-A1.04/issues/194) (Alejandro, merged by 08/12 morning). Owners (client and server): CU-07 Alejandro (timer of `radio-jobs`: David), CU-08 Orhan, CU-14 Pablo (reviewed by Celia), CU-15 Celia, CU-03 Carlos. Regression of iterations 1 to 4 on `v0.5.0`: [#210](https://github.com/celianunez/2026-ISO2-A1.04/issues/210) (George). The flows of each use case and the template are in [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v1.1). Modules changed in this iteration (no new module; contracts in [#194](https://github.com/celianunez/2026-ISO2-A1.04/issues/194)):

- **`radio-request`** (C5): follow-up series, filters, priority changes.
- **`radio-scheduling`** (C6): worklists, waiting list, freed-slot proposals.
- **`radio-report`** (C8): patient history.
- **`radio-jobs`** (C14): generation of due follow-ups.
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

### CU-03 design

[Patient history server #239](https://github.com/celianunez/2026-ISO2-A1.04/pull/239) · [Design diagrams #240](https://github.com/celianunez/2026-ISO2-A1.04/pull/240) · [PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/fd78603d0cf191449a6f0fa24ff345c8eb23bc7b/docs/diagrams/iter05/cu-03.puml)

**Sequence**

[![CU-03 test history and signed report sequence](https://github.com/celianunez/2026-ISO2-A1.04/raw/fd78603d0cf191449a6f0fa24ff345c8eb23bc7b/docs/diagrams/iter05/cu-03-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/fd78603d0cf191449a6f0fa24ff345c8eb23bc7b/docs/diagrams/iter05/cu-03-server-sequence.png)

**Design classes**

[![CU-03 patient history design classes](https://github.com/celianunez/2026-ISO2-A1.04/raw/fd78603d0cf191449a6f0fa24ff345c8eb23bc7b/docs/diagrams/iter05/cu-03-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/fd78603d0cf191449a6f0fa24ff345c8eb23bc7b/docs/diagrams/iter05/cu-03-server-classes.png)

### CU-14 design

**Created by:** Pablo · [Iteration 5 contracts #194](https://github.com/celianunez/2026-ISO2-A1.04/issues/194) · [Server #203](https://github.com/celianunez/2026-ISO2-A1.04/issues/203) · [Client #202](https://github.com/celianunez/2026-ISO2-A1.04/issues/202) · [Diagrams #238](https://github.com/celianunez/2026-ISO2-A1.04/pull/238)

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14.puml)

**Sequence (server)**

[![CU-14-S Query and reassign daily worklist](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14-server-sequence.png)

**Design classes (server)**

[![CU-14-S Daily worklist design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/dd798bebf6fef23693f2177540a3f4d04f0a9737/docs/diagrams/iter05/cu-14-server-classes.png)

`WorklistController` exposes `GET /api/worklists/daily` and `POST /api/worklists/{id}/reassign` to ADMISSIONS only (`@PreAuthorize`, D-09). `SchedulingFacade` delegates to `DailyWorklistService`, which reads the day's appointments in time order, applies optional room/professional filters, audits each returned row (D-10), and reassigns after locking the request/target room through `BookingRules`. A room change keeps the same slot time, checks compatibility/opening hours/overlap, notifies the patient in the same transaction (D-43), and audits the change; a professional-only reassignment only assigns the professional and audits. The optional professional is stored in `Appointment.professionalId` (D-52).

### CU-15 design

**Created by:** Celia · [Client #205](https://github.com/celianunez/2026-ISO2-A1.04/issues/205) · [Server #206](https://github.com/celianunez/2026-ISO2-A1.04/issues/206) · [Contracts #216](https://github.com/celianunez/2026-ISO2-A1.04/pull/216)

**Sequence**

[![CU-15 server sequence](https://github.com/celianunez/2026-ISO2-A1.04/raw/0ae4d5b8bfd11425ed984e3b2e100560f4015608/docs/diagrams/iter05/cu-15-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/0ae4d5b8bfd11425ed984e3b2e100560f4015608/docs/diagrams/iter05/cu-15-server-sequence.png)

**Design classes**

[![CU-15 server classes](https://github.com/celianunez/2026-ISO2-A1.04/raw/0ae4d5b8bfd11425ed984e3b2e100560f4015608/docs/diagrams/iter05/cu-15-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/0ae4d5b8bfd11425ed984e3b2e100560f4015608/docs/diagrams/iter05/cu-15-server-classes.png)

`AdmissionsAppointmentsController` calls `AdmissionsAppointmentService` directly. Other modules can query the list and proposals through `ISchedulingService` and `SchedulingFacade`. The service reads the ordered queue from `IRequestService.getPendingForScheduling()` and checks future cancellations for overlaps (D-53). Only `IRequestService.changePriority` changes the request (D-54). CU-13 rechecks the proposal on confirmation.

### CU-07-S design

Drawn from the merged code of [PR #227](https://github.com/celianunez/2026-ISO2-A1.04/pull/227) (server, D-51 and D-60); diagrams in [PR #230](https://github.com/celianunez/2026-ISO2-A1.04/pull/230), pinned to squash commit [`651668c`](https://github.com/celianunez/2026-ISO2-A1.04/commit/651668ca388c650854cac6108a0e0561ece391ab) on `develop`. The client is [PR #229](https://github.com/celianunez/2026-ISO2-A1.04/pull/229).

**Order a series, timer, my series, suspend and change**

[![CU-07-S Order a series and generate the due requests](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-sequence.png)

**Design classes**

[![CU-07-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-classes.png)

**Created by:** Alejandro · [Server #197](https://github.com/celianunez/2026-ISO2-A1.04/issues/197) · [Client #196](https://github.com/celianunez/2026-ISO2-A1.04/issues/196) · [Diagrams #230](https://github.com/celianunez/2026-ISO2-A1.04/pull/230)

### CU-08-S design

Drawn from the server of [PR #235](https://github.com/celianunez/2026-ISO2-A1.04/pull/235) (D-61); diagrams in [PR #237](https://github.com/celianunez/2026-ISO2-A1.04/pull/237), pinned to commit [`880f319`](https://github.com/celianunez/2026-ISO2-A1.04/commit/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d). The client is [PR #236](https://github.com/celianunez/2026-ISO2-A1.04/pull/236).

**My requests with their appointment, and the read-only agenda**

[![CU-08-S My requests and the read-only agenda](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d/docs/diagrams/iter05/cu-08-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d/docs/diagrams/iter05/cu-08-server-sequence.png)

**Design classes**

[![CU-08-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d/docs/diagrams/iter05/cu-08-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/880f31905ddf9121bb3beba9aea3d3d53c2f9f1d/docs/diagrams/iter05/cu-08-server-classes.png)

`PhysicianRequestsService` lives in `radio-scheduling` because that module already depends on `radio-request` (D-05): it calls `IRequestService.find` and adds the current appointment of each scheduled request, so no operation is added to either contract. `findFreeSlots` accepts physicians; booking stays for admissions (D-61).

**Created by:** David for Orhan · [Server #200](https://github.com/celianunez/2026-ISO2-A1.04/issues/200) · [Client #199](https://github.com/celianunez/2026-ISO2-A1.04/issues/199) · [Diagrams #237](https://github.com/celianunez/2026-ISO2-A1.04/pull/237)

## Implementation

### CU-14 implementation and tests

**Pablo** · Client [#220](https://github.com/celianunez/2026-ISO2-A1.04/pull/220) merged at [`a4ce3b3`](https://github.com/celianunez/2026-ISO2-A1.04/commit/a4ce3b36724d142d7a06408bde7037e5b47e2982) · Server [#219](https://github.com/celianunez/2026-ISO2-A1.04/pull/219) merged at [`bd6c590`](https://github.com/celianunez/2026-ISO2-A1.04/commit/bd6c590f5e2b6002fe18686edd1e5652c49afee8) · [FR-14 traceability](Requirements-Traceability-Matrix)

| Part | Implementation and evidence |
|---|---|
| Client | `radio-app/src/main/resources/static/cu-14/`; `cu-14.test.mjs` (including room choices), shared `js/api.js`; admissions-only menu entry. |
| Server | `DailyWorklistService`, `WorklistController`, `BookingRules`, `Appointment`; `DailyWorklistTest` (including the post-lock room race) and `SchedulingFacadeContractTest`. |
| Read | `GET /api/worklists/daily?date=YYYY-MM-DD&roomCode=...&professionalId=...`; cancelled appointments remain visible on refresh; returned clinical rows are audited. |
| Reassign | `POST /api/worklists/{id}/reassign` with `roomCode` and/or `professionalId`; compatibility, opening hours and overlap are checked; a room-change notification and audit are transactional. |

The server and client PRs passed CI and were squash-merged into `develop`. The design diagrams are linked above; the use case is released in CFG-05 `0.6.0` ([`cfg-iter05`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter05)).

**Created by:** Pablo

### CU-15 implementation and tests

**Celia** · Client [#218](https://github.com/celianunez/2026-ISO2-A1.04/pull/218) and server [#221](https://github.com/celianunez/2026-ISO2-A1.04/pull/221) merged into develop. [FR-15 traceability](Requirements-Traceability-Matrix) · [Integration evidence](https://github.com/celianunez/2026-ISO2-A1.04/pull/218)

| Operation | Endpoint | Evidence |
|---|---|---|
| List and proposals | GET /api/appointments/admissions/waiting-list and /proposals relative to it | AdmissionsAppointmentsTest, SchedulingFacadeContractTest, RequestServiceContractTest |
| Justified priority change | PUT /api/appointments/admissions/waiting-list/{id}/priority | RequestPriorityChangeTest, AdmissionsAppointmentsTest (including 409) |
| Discard or confirm | Local discard or POST /api/appointments via CU-13 | cu-15.test.mjs (nine client tests including menu, stale proposals and conflicts) |


### CU-08 implementation and tests

**David for Orhan** · Server [#235](https://github.com/celianunez/2026-ISO2-A1.04/pull/235) merged at [`031d445`](https://github.com/celianunez/2026-ISO2-A1.04/commit/031d445f9582d2598f64d83176b355494fcb29c7) · Client [#236](https://github.com/celianunez/2026-ISO2-A1.04/pull/236) merged at [`1191e30`](https://github.com/celianunez/2026-ISO2-A1.04/commit/1191e3001fef21c3d2f8f43a8ac23486f422aaf8) · [FR-08 traceability](Requirements-Traceability-Matrix)

| Operation | Endpoint | Evidence |
|---|---|---|
| My requests with filters and appointment | GET /api/appointments/physician/requests?patientId=&priority=&status= | PhysicianRequestsTest (12), RequestControllerTest 7b–7c, RequestServiceContractTest (E3) |
| Read-only agenda | GET /api/appointments/slots (physicians allowed, booking not) | SchedulingBookingIT, SchedulingFacadeContractTest |
| Page *My requests* | `static/cu-08/` | cu-08.test.mjs (14), StaticClientIT |

Both PRs passed CI, were reviewed by Pablo and were squash-merged into `develop`. The use case is released in CFG-05 `0.6.0` ([`cfg-iter05`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter05)).

**Created by:** David for Orhan (co-author)

### CU-03 implementation and tests

Carlos · Client [#231](https://github.com/celianunez/2026-ISO2-A1.04/pull/231) and server [#239](https://github.com/celianunez/2026-ISO2-A1.04/pull/239) merged into `develop`. [FR-03 traceability](Requirements-Traceability-Matrix).

| Part | Implementation and evidence |
| --- | --- |
| Client | `static/cu-03/`, **My tests** in the patient menu, `cu-03.test.mjs` (10) and `StaticClientIT`. |
| Server | `ReportService`, `PatientHistoryController` and `PatientHistoryTest` (9). The list uses the performed date (D-58) and the patient's own requests (D-59). The report endpoint returns the latest signed version (D-56). |
| Live integration | In the demo, the patient opened the page from the menu, filtered their history and opened a signed report. The API checks also covered pending reports, a mixed-role session, and auditing of refused access. |

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 19 | 52 | 26 | Done — released in CFG-05 `0.6.0` |
