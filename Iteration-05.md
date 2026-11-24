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

*Use case diagram: pending.*

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-07 | Ph·2 | CU-07 Order periodic follow-up tests | CU-07-C | CU-07-S | 3 | 5 |
| FR-08 | Ph·3 | CU-08 Track my requests and consult the agendas | CU-08-C | CU-08-S | 3 | 5 |
| FR-14 | Adm·3 | CU-14 Manage daily worklists | CU-14-C | CU-14-S | 3 | 5 |
| FR-15 | Adm·4 | CU-15 Manage waiting lists and priorities | CU-15-C | CU-15-S | 3 | 5 |
| FR-03 | Pat·3 | CU-03 Consult my test history | CU-03-C | CU-03-S | 3 | 5 |

One use case per functional requirement, with a client part and a server part (D-23, D-24). The flows of each use case and the template are in [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v0.3). Modules changed in this iteration (no new module):

- **`radio-request`** (C5): follow-up series, filters, priority changes.
- **`radio-scheduling`** (C6): worklists, waiting list, freed-slot proposals.
- **`radio-report`** (C8): patient history.
- **`radio-jobs`** (C14): generation of due follow-ups.
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-5-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 19 | 52 | 26 | Not started |
