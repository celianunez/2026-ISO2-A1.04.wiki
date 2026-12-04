# Iteration 3 Page

**Elaboration** · **02/12/2026 → 04/12/2026** (re-planned, D-25) · **closed 04/12/2026** with [`v0.4.0-alpha.2`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.4.0-alpha.2) · planned in v1.0: W47 · Block 2b — Appointments

**Configuration:** CFG-03 · `0.4.0-alpha.2` · **Alpha 2** (architecture baseline) — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

Second half of block 2 closes the booking core: admissions assigns and reschedules appointments, the patient manages them and receives notifications.

- **HU-13: Assign appointments in the agenda**  
  **As** admissions staff, **I want** to assign appointments to medical requests, **so that** bookings are confirmed.

- **HU-01: Manage my appointments**  
  **As a** patient, **I want** to consult, confirm, request a change of or cancel my appointments, **so that** I can manage my tests without calling the hospital.

- **HU-26: Reschedule and cancel appointments and resolve change requests**  
  **As** admissions staff, **I want** to reschedule and cancel appointments and resolve the patients' change requests, **so that** the agenda stays up to date.

- **HU-02: Receive notifications and reminders**  
  **As a** patient, **I want** to receive notices about my appointments, the preparation and the availability of reports, **so that** I attend properly prepared and know when results are ready.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

**Use case diagram** (click to open at full size):

<a href="diagrams/iter03/iter03-use-cases.png"><img src="diagrams/iter03/iter03-use-cases.png" alt="Iteration 3 - use case diagram" width="700"/></a>

Source: [`iter03-use-cases.puml`](diagrams/iter03/iter03-use-cases.puml) · Visual Paradigm import: [`iter03-use-cases.xmi`](diagrams/iter03/iter03-use-cases.xmi) · [how to regenerate and import](diagrams/README.md)

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-13 | Adm·2 | CU-13 ([#131](https://github.com/celianunez/2026-ISO2-A1.04/issues/131)) Assign appointments in the agenda | CU-13-C [#132](https://github.com/celianunez/2026-ISO2-A1.04/issues/132) | CU-13-S [#133](https://github.com/celianunez/2026-ISO2-A1.04/issues/133) | 2 | 3 |
| FR-01 | Pat·1 | CU-01 ([#134](https://github.com/celianunez/2026-ISO2-A1.04/issues/134)) Manage my appointments | CU-01-C [#135](https://github.com/celianunez/2026-ISO2-A1.04/issues/135) | CU-01-S [#136](https://github.com/celianunez/2026-ISO2-A1.04/issues/136) | 2 | 3 |
| FR-26 | Adm·2 | CU-26 ([#137](https://github.com/celianunez/2026-ISO2-A1.04/issues/137)) Reschedule and cancel appointments and resolve change requests | CU-26-C [#138](https://github.com/celianunez/2026-ISO2-A1.04/issues/138) | CU-26-S [#139](https://github.com/celianunez/2026-ISO2-A1.04/issues/139) | 2 | 3 |
| FR-02 | Pat·2 | CU-02 ([#140](https://github.com/celianunez/2026-ISO2-A1.04/issues/140)) Receive notifications and reminders | CU-02-C [#141](https://github.com/celianunez/2026-ISO2-A1.04/issues/141) | CU-02-S [#142](https://github.com/celianunez/2026-ISO2-A1.04/issues/142) | 2 | 3 |

One use case per functional requirement, with a client part and a server part (D-23, D-24). Issues: milestone [0.4.0-alpha.2 · CFG-03 · Iteration 3](https://github.com/celianunez/2026-ISO2-A1.04/milestone/3) (created on 03/12/2026); the specifications in the issues are drafts, reviewed in each issue before the analysis starts (D-35). Owners (client and server): CU-13 Celia, CU-01 Carlos, CU-26 Orhan, CU-02 David. The flows of each use case and the template are in [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v0.3). Modules created in this iteration:

- **`radio-scheduling`** (C6): agenda, free slots, booking, reschedule/cancel, change requests.
- **`radio-notification`** (C12): reminders, preparation, notices, patient inbox and the email/push channel (stub).
- **`radio-jobs`** (C14): the timer: due reminders.
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

### CU-13-S · Appointment booking design

Prepared during Iteration 2 and approved in [PR #111](https://github.com/celianunez/2026-ISO2-A1.04/pull/111).

[Proposed scheduling contract](https://github.com/celianunez/2026-ISO2-A1.04/blob/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13-scheduling-contract.md) · [PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13.puml)

**Analysis**

[![CU-13-S Analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13-analysis.png)

**Booking sequence**

[![CU-13-S Booking sequence](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13-sequence.png)

**Domain classes**

[![CU-13-S Domain classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/a23cd84ffa85c293e6ce0f7bb19aa98e4317da81/docs/diagrams/iter03/cu-13-classes.png)

### CU-01-S · Manage my appointments design

Drawn from the server code in [PR #148](https://github.com/celianunez/2026-ISO2-A1.04/pull/148). See [PR #120](https://github.com/celianunez/2026-ISO2-A1.04/pull/120) for the diagram review.

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/ef89873b4dfd8fe7a4e76197ef9e022d14aa3bc3/docs/diagrams/iter03/cu-01.puml)

**Analysis**

[![CU-01-S Analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/ef89873b4dfd8fe7a4e76197ef9e022d14aa3bc3/docs/diagrams/iter03/cu-01-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/ef89873b4dfd8fe7a4e76197ef9e022d14aa3bc3/docs/diagrams/iter03/cu-01-analysis.png)

**Patient appointment access and changes**

[![CU-01-S Patient appointment sequence](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/ef89873b4dfd8fe7a4e76197ef9e022d14aa3bc3/docs/diagrams/iter03/cu-01-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/ef89873b4dfd8fe7a4e76197ef9e022d14aa3bc3/docs/diagrams/iter03/cu-01-server-sequence.png)

**Design classes**

[![CU-01-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/ef89873b4dfd8fe7a4e76197ef9e022d14aa3bc3/docs/diagrams/iter03/cu-01-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/ef89873b4dfd8fe7a4e76197ef9e022d14aa3bc3/docs/diagrams/iter03/cu-01-server-classes.png)

### CU-02-S · Patient notifications design

Drawn from the code merged in [PR #146](https://github.com/celianunez/2026-ISO2-A1.04/pull/146) (`radio-notification`, `ReminderJob` of `radio-jobs`).

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-02.puml)

**Analysis**

[![CU-02-S Analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-02-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-02-analysis.png)

**Messages, reminders and inbox sequence**

[![CU-02-S Messages, reminders and inbox sequence](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-02-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-02-sequence.png)

**Design classes**

[![CU-02-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-02-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-02-classes.png)

### CU-26-S · Agenda management design

Drawn from the code of [PR #153](https://github.com/celianunez/2026-ISO2-A1.04/pull/153) and its second part (reschedule and accept with the `BookingRules` of CU-13).

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-26.puml)

**Analysis**

[![CU-26-S Analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-26-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-26-analysis.png)

**Reschedule, accept, reject and cancel sequence**

[![CU-26-S Reschedule, accept, reject and cancel sequence](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-26-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-26-sequence.png)

**Design classes**

[![CU-26-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-26-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/739a70bf35dd444a7b25fa06b45fabeea18624db/docs/diagrams/iter03/cu-26-classes.png)

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-3-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

Code of the iteration: tags [`v0.4.0-alpha.2`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.4.0-alpha.2) and `cfg-iter03` on `main` (`157d896`, [#164](https://github.com/celianunez/2026-ISO2-A1.04/pull/164)); changes in the [`CHANGELOG.md` `[0.4.0-alpha.2]`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.4.0-alpha.2/CHANGELOG.md), deployment in [`DEPLOY-0.4.0-alpha.2.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.4.0-alpha.2/docs/releases/DEPLOY-0.4.0-alpha.2.md).

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 18 | 50 | 25 | ✅ Closed: [Alpha 2 gate](08%29-Quality-Report#gate-of-cfg-03--040-alpha2--alpha-2) passed (04/12/2026), released as [`v0.4.0-alpha.2`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.4.0-alpha.2) |
