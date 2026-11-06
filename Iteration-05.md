# Iteration 5 Page

**Construction** · Week W49 (30/11/2026 → 06/12/2026) · Block 3b — Follow-up and lists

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

| **FR#** | **USE CASE** | **PRIORITY** | **ITERATION** | **DEFINITION** |
|---|---|---|---|---|
| FR-07 | CU-14 | 3 | 5 | Prescribe periodic follow-up |
| FR-07 | CU-15 | 3 | 5 | Manage a follow-up series |
| FR-07 | CU-16 | 3 | 5 | Generate future requests |
| FR-08 | CU-17 | 3 | 5 | Consult the status of my requests |
| FR-08 | CU-18 | 3 | 5 | Consult available agenda |
| FR-14 | CU-31 | 3 | 5 | Manage daily worklist |
| FR-15 | CU-32 | 3 | 5 | Manage waiting list |
| FR-15 | CU-33 | 3 | 5 | Change the priority of a request |
| FR-15 | CU-34 | 3 | 5 | Propose a freed slot |
| FR-03 | CU-07 | 3 | 5 | Consult test history |
| FR-03 | CU-08 | 3 | 5 | Consult the report of a test |

Use cases follow the template of [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Layered modular monolith (see [Architecture](Architecture)). Components touched in this iteration:

- **C1 · UI client**: Screens for each role. No business logic.
- **C2 · API / controllers**: Entry point, validation, permissions checked on the server.
- **C7 · Diagnostic requests**: Prescription, follow-up series, filters and the request status.
- **C8 · Scheduling**: Agenda, free slots, booking, change requests, worklists, waiting list.
- **C10 · Diagnostic reports**: Draft, review and sign with versioning; patient history.
- **C15 · Audit**: Append-only audit of every access to clinical data.
- **C16 · Job scheduler**: The timer: due reminders and follow-up generation.
- **C17 · Persistence**: Repository implementations (JPA/JDBC).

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
