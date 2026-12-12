# Iteration 5 Page

**Construction** · **08/12/2026 → 09/12/2026** (re-planned, D-25) · planned in v1.0: W49 · Block 3b — Follow-up and lists

**Configuration:** CFG-05 · `0.6.0` · internal — see [Configurations and Releases](Configurations-and-Releases).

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

*Iteration-wide use case diagram: pending.*

### CU-15 analysis

**Created by:** Celia · [Specification and review #204](https://github.com/celianunez/2026-ISO2-A1.04/issues/204)

```mermaid
flowchart TD
  A[Admissions] --> B[Waiting list page]
  B --> C[Manage waiting list]
  C --> D[Pending diagnostic requests]
  C --> E[Future cancellation slots]
  C --> F[Audit entries]
  D --> G[Configured priority levels]
  B --> H[Confirm booking via CU-13]
  H --> D
  H --> E
```

- **Main flow.** Admissions views requests ordered by configured priority rank, oldest prescription, then lowest request ID. Each row shows the patient, test, priority and waiting time. Changing priority requires a justification and records the old and new priorities and the reason in the audit trail.
- **A1–A3.** Each future cancellation slot that is still free can suggest the first pending request of the same test type. Admissions can book it through CU-13 or hide the suggestion until the next refresh. The same-rank, same-date tie uses the lowest request ID. An empty list has its own state.
- **E1–E4.** Reject a missing justification, unknown priority or request that is no longer pending. Omit a proposal when there is no compatible request. The server requires an authenticated Admissions user (401/403). If the slot is taken or the request ceases to be pending before confirmation, show the error and refresh the proposals.

### CU-07 analysis

Drawn from the specification in [#195](https://github.com/celianunez/2026-ISO2-A1.04/issues/195) and the merged server of [PR #227](https://github.com/celianunez/2026-ISO2-A1.04/pull/227); source and diagrams added in [PR #230](https://github.com/celianunez/2026-ISO2-A1.04/pull/230). These links are pinned to squash commit [`651668c`](https://github.com/celianunez/2026-ISO2-A1.04/commit/651668ca388c650854cac6108a0e0561ece391ab) on `develop`.

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07.puml)

**Robustness analysis**

[![CU-07 Order periodic follow-up tests analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-analysis.png)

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

*Other iteration diagrams: pending.*

### CU-15 design

**Created by:** Celia · [Client #205](https://github.com/celianunez/2026-ISO2-A1.04/issues/205) · [Server #206](https://github.com/celianunez/2026-ISO2-A1.04/issues/206) · [Contracts #216](https://github.com/celianunez/2026-ISO2-A1.04/pull/216)

**Sequence**

```mermaid
sequenceDiagram
  actor A as Admissions
  participant P as Waiting list page
  participant S as Scheduling
  participant R as Requests
  participant B as CU-13 booking
  A->>P: Open or refresh
  P->>S: Get list and proposals
  S->>R: Read ordered pending requests
  R-->>S: Audited requests
  S->>S: Calculate waiting days and check future slots
  S-->>P: List and proposals
  opt Change priority
    A->>P: Select priority and enter reason
    P->>R: Change priority through the server
    R->>R: Validate and audit the change
    R-->>P: Updated request or error
  end
  alt Confirm proposal
    A->>P: Book proposed slot
    P->>B: Book request and slot
    B-->>P: Booking or rejection after revalidation
  else Discard proposal
    P->>P: Hide suggestion in the current view
  end
```

**Design classes**

```mermaid
classDiagram
  direction TB
  class WaitingListController {
    +waitingList()
    +proposals()
    +changePriority(requestId, input)
  }
  class ISchedulingService {
    <<interface>>
    +getWaitingList() List~WaitingRequestDto~
    +getFreedSlotProposals() List~FreedSlotProposalDto~
  }
  class WaitingListService {
    +getWaitingList()
    +getFreedSlotProposals()
  }
  class IRequestService {
    <<interface>>
    +getPendingForScheduling()
    +changePriority(requestId, priority, justification)
  }
  WaitingListController --> ISchedulingService
  WaitingListController --> IRequestService : change priority
  ISchedulingService <|.. SchedulingFacade
  SchedulingFacade --> WaitingListService
  WaitingListService --> IRequestService : read waiting requests
  WaitingListService --> AppointmentRepository : check future slots
  WaitingListService --> IAuditService : audit appointment reads
  WaitingListService --> Clock : calculate waiting days
  ISchedulingService ..> WaitingRequestDto
  ISchedulingService ..> FreedSlotProposalDto
```

The proposed service reuses the order and read audit from `IRequestService.getPendingForScheduling()`. Proposals are calculated on demand (D-53). The request module owns priority changes and their transactional audit (D-54). CU-13 owns booking and revalidates the slot and request when Admissions confirms.

### CU-07-S design

Drawn from the merged code of [PR #227](https://github.com/celianunez/2026-ISO2-A1.04/pull/227) (server, D-51 and D-60); diagrams in [PR #230](https://github.com/celianunez/2026-ISO2-A1.04/pull/230), pinned to squash commit [`651668c`](https://github.com/celianunez/2026-ISO2-A1.04/commit/651668ca388c650854cac6108a0e0561ece391ab) on `develop`. The client is [PR #229](https://github.com/celianunez/2026-ISO2-A1.04/pull/229).

**Order a series, timer, my series, suspend and change**

[![CU-07-S Order a series and generate the due requests](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-sequence.png)

**Design classes**

[![CU-07-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/651668ca388c650854cac6108a0e0561ece391ab/docs/diagrams/iter05/cu-07-server-classes.png)

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-5-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 19 | 52 | 26 | Not started |
