# Iteration 3 Page

**Elaboration** · Week W47 (16/11/2026 → 22/11/2026) · Block 2b — Appointments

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

*Use case diagram: pending.*

| **FR#** | **USE CASE** | **PRIORITY** | **ITERATION** | **DEFINITION** |
|---|---|---|---|---|
| FR-13 | CU-28 | 2 | 3 | Assign appointment |
| FR-01 | CU-01 | 2 | 3 | Consult my appointments |
| FR-01 | CU-02 | 2 | 3 | Confirm appointment |
| FR-01 | CU-03 | 2 | 3 | Cancel appointment |
| FR-01 | CU-04 | 2 | 3 | Request appointment change |
| FR-26 | CU-29 | 2 | 3 | Reschedule appointment |
| FR-26 | CU-30 | 2 | 3 | Resolve appointment change request |
| FR-02 | CU-05 | 2 | 3 | Send notification |
| FR-02 | CU-06 | 2 | 3 | Consult notification inbox |

Use cases follow the template of [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Layered modular monolith (see [Architecture](Architecture)). Components touched in this iteration:

- **C1 · UI client**: Screens for each role. No business logic.
- **C2 · API / controllers**: Entry point, validation, permissions checked on the server.
- **C8 · Scheduling**: Agenda, free slots, booking, change requests, worklists, waiting list.
- **C14 · Notifications**: Reminders, preparation, report notices and the patient inbox.
- **C16 · Job scheduler**: The timer: due reminders and follow-up generation.
- **C17 · Persistence**: Repository implementations (JPA/JDBC).
- **C21 · Messaging adapter**: Email/push channel, a stub at first.

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-3-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 18 | 50 | 25 | Not started |
