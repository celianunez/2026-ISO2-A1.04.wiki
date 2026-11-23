# 01) Requirements

<div class="meta"><span class="pill">26 user stories</span><span class="pill">4 epics</span><span class="pill">116 SP</span><span class="pill">26 use cases (1 FR : 1 CU)</span></div>

Requirements come from `historias_de_usuario_SESCAM_v2.xlsx` (v2). Every user story maps to **one
functional requirement** (FR), to **one use case** (CU) and to **one iteration**, all with the same number
(HU-12 ↔ FR-12 ↔ CU-12, D-23). Three stories
were created by splitting an original one, so the total effort did not change: HU-24 (from HU-21),
HU-25 (from HU-09) and HU-26 (from HU-13). The identifier `HU-nn` is the user story; `FR-nn` is the
same number as a functional requirement.

| Epic | Functional requirements |
|---|---|
| 1 — Patient | FR-01 · FR-02 · FR-03 · FR-04 · FR-05 |
| 2 — Physician | FR-06 · FR-07 · FR-08 · FR-09 · FR-10 · FR-11 · FR-25 |
| 3 — Admissions | FR-12 · FR-13 · FR-14 · FR-15 · FR-16 · FR-26 |
| 4 — System administrator | FR-17 · FR-18 · FR-19 · FR-20 · FR-21 · FR-22 · FR-23 · FR-24 |

The effort of each story is estimated in [03) Budget and Estimation](03%29-Budget-and-Estimation);
the iteration that delivers it is in [07) Iterations](07%29-Iterations).

Task types in the spreadsheet: **H** = engineer task (analysis, interface design, test design),
**A** = delegable to an AI agent with human review.

## Origin in the assignment

The assignment lists 21 functional bullets (section 3 of the specification). Our 26 FR refine them:
four bullets were split so that each story fits in one iteration, and the SSO login comes from the
*Integration* bullet of the administrators.

| Assignment bullet | FR / CU |
|---|---|
| Patients 1–5 | FR-01 … FR-05 |
| Physicians 1–3, 5, 6 | FR-06, FR-07, FR-08, FR-10, FR-11 |
| Physicians 4 (reports and images) | FR-09 reports · FR-25 DICOM images |
| Admissions 1, 3, 4, 5 | FR-12, FR-14, FR-15, FR-16 |
| Admissions 2 (schedule) | FR-13 assign · FR-26 reschedule, cancel and change requests |
| Administrators 1 (parameters, test types) | FR-17 parameters · FR-23 catalogue of test types |
| Administrators 2, 3 | FR-18, FR-19 |
| Administrators 4 (integration SSO, HCE, admission, RIS/PACS) | FR-20 SSO · FR-21 HCE/admission · FR-24 RIS/PACS |
| Administrators 5 | FR-22 |

## Epics

| Epic | User stories | SP | Hours without AI | Hours with AI |
|---|---:|---:|---:|---:|
| 1 — Patient | 5 | 18 | 48 | 24 |
| 2 — Physician | 7 | 29 | 80 | 40 |
| 3 — Admissions | 6 | 26 | 72 | 36 |
| 4 — System administrator | 8 | 43 | 122 | 61 |
| **Total** | **26** | **116** | **322** | **161** |

## Epic 1 — Patient

### HU-01 · Manage my appointments

**As a** patient, **I want** to consult, confirm, request a change of or cancel my appointments, **so that** I can manage my tests without calling the hospital.

- I see the list of my future appointments with test, date, time, room and status.
- I can confirm or cancel an appointment; a cancellation frees the slot in the agenda.
- I can request a date change; the request stays pending for admissions and I see its status.
- I cannot cancel or change past appointments or appointments of other patients.

`5 SP · Block 2 · CU-01 (client + server) · depends on HU-13, HU-20`

### HU-02 · Receive notifications and reminders

**As a** patient, **I want** to receive notices about my appointments, the preparation and the availability of reports, **so that** I attend properly prepared and know when results are ready.

- I receive a reminder before each appointment with the configured lead time.
- When the test requires preparation (fasting, contrast), the notice includes the instructions.
- I receive a notice when a report becomes available.
- If I cancel or reschedule an appointment, the previous reminder is no longer sent.

`5 SP · Block 2 · CU-02 (client + server) · depends on HU-13`

### HU-03 · Consult my test history

**As a** patient, **I want** to consult the diagnostic tests performed on me, **so that** I have access to my history.

- I see my performed tests ordered by date, with test type and report status.
- I can open the report when it is available.
- I only access my own data; every access is recorded for audit.

`3 SP · Block 3 · CU-03 (client + server) · depends on HU-09, HU-20`

### HU-04 · Submit incidents and satisfaction surveys

**As a** patient, **I want** to report incidents and rate the care received, **so that** I contribute to improving the service.

- I can submit an incident with a description and, optionally, link it to an appointment.
- After a completed test I can answer a satisfaction survey once.
- I receive confirmation of the submission and can see the status of my incidents.

`3 SP · Block 4 · CU-04 (client + server) · depends on HU-20`

### HU-05 · Consult clinical guides and periodic follow-ups

**As a** patient, **I want** to access clinical guides and my calendar of periodic reviews, **so that** I know which follow-up tests apply to me and when.

- I can consult the guides associated with each test type.
- I see the planned dates of my follow-up tests.
- Only authorised staff modify the content of the guides.

`2 SP · Block 4 · CU-05 (client + server) · depends on HU-07, HU-23`

## Epic 2 — Physician

### HU-06 · Prescribe a diagnostic test

**As a** physician, **I want** to prescribe a test stating clinical indication, justification and priority, **so that** admissions can book the patient.

- I select the patient and the test type from the catalogue; indication and justification are mandatory.
- Priority (urgent, preferential, routine) is mandatory.
- The system warns me if the test has safety restrictions or needs contrast and informed consent.
- The request stays in status *pending appointment* and is visible to admissions.

`5 SP · Block 2 · CU-06 (client + server) · depends on HU-12, HU-18, HU-23`

### HU-07 · Order periodic follow-up tests

**As a** physician, **I want** to order tests with a recurrence interval, **so that** future booking needs are generated automatically.

- I can only schedule follow-up for tests marked as suitable for it.
- I define the interval and the number of repetitions or the end date.
- The system generates the future requests on the corresponding dates.
- I can suspend or modify the series and the future requests are updated.

`5 SP · Block 3 · CU-07 (client + server) · depends on HU-06`

### HU-08 · Follow the status of my requests and see the agendas

**As a** physician, **I want** to see the status of my requests and the available agendas, **so that** I know when the tests will be performed.

- I see my requests with their status (pending, booked, performed, reported, cancelled).
- I can filter by patient, priority and status.
- I can consult the free slots by test type, without modifying them.

`3 SP · Block 3 · CU-08 (client + server) · depends on HU-06, HU-13`

### HU-09 · Write, review and sign diagnostic reports

**As a** physician, **I want** to write, edit, review and sign the report of a test, **so that** I issue the diagnosis of my patients.

- I save drafts, edit and sign the report; once signed it is versioned and never overwritten.
- I only access reports of my assigned patients.
- Signing triggers the notice to the patient (HU-02).

`5 SP · Block 3 · CU-09 (client + server) · depends on HU-06, HU-10`

### HU-25 · View DICOM images from the report

**As a** physician, **I want** to open the images of the test in a web DICOM viewer from the report, **so that** I can support the diagnosis.

- I open the viewer from the report with the images of the test.
- I only access images of my assigned patients and every access is audited.
- If the PACS is unavailable I see a clear message and can keep writing the report.

`3 SP · Block 3 · CU-25 (client + server) · depends on HU-09, HU-24`

### HU-10 · Record the execution of the test and its incidents

**As a** physician, **I want** to record how a test was performed and document clinical or operational incidents, **so that** there is traceability.

- I record the actual time, the room/equipment used and observations.
- I can link incidents (technical, clinical, patient absent) to the execution.
- The request becomes *performed* when the execution is saved.

`3 SP · Block 3 · CU-10 (client + server) · depends on HU-13`

### HU-11 · Consult operational metrics of my requests

**As a** physician, **I want** to see waiting times, resource use and follow-up compliance, **so that** I can evaluate how my requests are served.

- I see the average waiting time between request and performance, by priority.
- I see the use of technical resources for my tests.
- I see the percentage of follow-ups performed on time.
- Data is limited to my own requests and can be filtered by period.

`5 SP · Block 4 · CU-11 (client + server) · depends on HU-06, HU-10`

## Epic 3 — Admissions

### HU-12 · Manage patient demographic data

**As** admissions staff, **I want** to register, modify and deactivate patients, **so that** their data stays up to date.

- Registration requires the mandatory fields and rejects duplicate identifiers.
- I can modify contact and demographic data with a record of the change.
- Deactivation is logical: it keeps the history and blocks new appointments.

`5 SP · Block 2 · CU-12 (client + server) · depends on HU-18, HU-21`

### HU-13 · Assign appointments in the agenda

**As** admissions staff, **I want** to assign appointments to medical requests, **so that** bookings are confirmed.

- I only assign slots compatible with the test type, room/equipment and duration.
- Two appointments cannot overlap on the same resource.
- Assigning an appointment notifies the patient.

`5 SP · Block 2 · CU-13 (client + server) · depends on HU-06, HU-12, HU-17, HU-23`

### HU-26 · Reschedule and cancel appointments and resolve change requests

**As** admissions staff, **I want** to reschedule and cancel appointments and resolve the patients' change requests, **so that** the agenda stays up to date.

- Rescheduling or cancelling frees the slot and notifies the patient.
- I can accept or reject the patients' change requests (HU-01) and the patient sees the result.
- Rescheduling follows the same compatibility and non-overlap rules as HU-13.

`3 SP · Block 2 · CU-26 (client + server) · depends on HU-01, HU-13`

### HU-14 · Manage daily worklists

**As** admissions staff, **I want** to generate and manage the daily worklist of the medical staff, **so that** the working day is organised.

- I see the appointments of the day by room, equipment and professional.
- I can reassign an appointment to another compatible professional or room.
- The list reflects cancellations and changes in real time.

`3 SP · Block 3 · CU-14 (client + server) · depends on HU-13`

### HU-15 · Manage waiting lists and priorities

**As** admissions staff, **I want** to manage the waiting list, the priority levels and the slots that are freed, **so that** the most urgent cases are attended first.

- The waiting list is ordered by priority and seniority.
- When a slot is freed, the system proposes the most prioritised compatible request.
- I can change a priority with a recorded justification.

`5 SP · Block 3 · CU-15 (client + server) · depends on HU-13, HU-17`

### HU-16 · Generate operational reports

**As** admissions staff, **I want** to generate reports on occupancy, waits and cancellations, **so that** I can evaluate how the service works.

- I obtain occupancy by room/equipment, average waiting time and cancellation rate.
- I can filter by period, test type and priority.
- I can export the report.

`5 SP · Block 4 · CU-16 (client + server) · depends on HU-13, HU-15`

## Epic 4 — System administrator

### HU-17 · Configure system parameters

**As an** administrator, **I want** to configure protocols, schedules, booking policies and priorities, **so that** the system adapts to the service without touching code.

- I can edit room schedules, booking policies and priority levels.
- Changes apply without restarting and only affect future appointments.
- Every change is recorded in the audit log.

`5 SP · Block 1 · CU-17 (client + server) · depends on HU-18`

### HU-18 · Manage roles and permissions

**As an** administrator, **I want** to assign roles and permissions to users, **so that** I control who accesses each function and data set.

- I can assign and withdraw roles (patient, physician, admissions staff, administrator).
- A user without permission is denied in the interface and on the server.
- Role changes take effect in the next session and are audited.

`5 SP · Block 1 · CU-18 (client + server)`

### HU-19 · Audit activity and access to clinical data

**As an** administrator, **I want** to consult who accessed which clinical data and when, **so that** I comply with data protection regulations.

- User, date, action and resource are recorded on every access to clinical data.
- I can filter by user, patient, date and action type.
- Records cannot be edited or deleted from the application.

`5 SP · Block 1 · CU-19 (client + server) · depends on HU-18`

### HU-20 · Corporate SSO login

**As an** administrator, **I want** to integrate the corporate single sign-on, **so that** users log in with their hospital credentials.

- A user authenticated in the SSO accesses without identifying again.
- The role is assigned from the corporate identity and the HU-18 configuration.
- If the SSO is unavailable a clear error is shown.

`5 SP · Block 1 · CU-20 (client + server) · depends on HU-18`

### HU-21 · Integrate HCE and admission (FHIR/HL7)

**As an** administrator, **I want** to integrate the health record and admission with HL7 and FHIR, **so that** patient data is obtained without duplicating it.

- Patient data is obtained from admission/HCE via FHIR or HL7.
- The integration has a replaceable adapter and a simulator.
- Integration failures are recorded and do not block the rest of the system.

`8 SP · Block 2 · CU-21 (client + server)`

### HU-24 · Integrate RIS/PACS (DICOM)

**As an** administrator, **I want** to integrate the RIS/PACS through DICOM, **so that** images are retrieved without duplicating them.

- Images are retrieved from the PACS via DICOM.
- The integration has a replaceable adapter and a simulator.
- Integration failures are recorded and do not block the rest of the system.

`5 SP · Block 3 · CU-24 (client + server)`

### HU-22 · Global statistics and usage reports

**As an** administrator, **I want** to see global statistics of the system, **so that** I know its use and performance.

- I see active users, requests, appointments and performed tests by period.
- I can break them down by test type and by role.
- I can export the reports.

`5 SP · Block 4 · CU-22 (client + server) · depends on HU-13, HU-19`

### HU-23 · Manage the catalogue of test types

**As an** administrator, **I want** to maintain the catalogue of tests with their attributes, **so that** physicians and admissions work with correct information.

- I can create, edit and deactivate test types with modality, equipment/room, duration, preparation, contrast and consent, restrictions, priority and follow-up suitability.
- A deactivated test cannot be requested but is kept in the history.
- Mandatory fields are validated.

`5 SP · Block 1 · CU-23 (client + server) · depends on HU-18`

## Traceability rules

- **RF ↔ HU:** one functional requirement per story. Stories born from a split share the RF of their origin (N:1).
- **HU ↔ FR ↔ CU:** 1:1:1 with the same number (D-23). The smaller actions of a story are flows of its use case. Every use case has a client part and a server part (D-24).
- **Spec ↔ FR:** each FR comes from one bullet of the assignment (table *Origin in the assignment*). Four bullets were split into several stories so that each fits in one iteration.
- **Order:** the block column is the build order. Blocks 1–2 are delivered in Elaboration and blocks 3–4 in Construction — see [07) Iterations](07%29-Iterations).
- **Acceptance criteria** follow the *Dado que / cuando / entonces* (Given/When/Then) convention of the issue template.

## Related pages

- [02) Use Cases](02%29-Use-Cases) — the 26 use cases, one per story, with their client and server parts.
- [Requirements Traceability Matrix](Requirements-Traceability-Matrix) — each FR down to its issue, code, tests and release.
- [03) Budget and Estimation](03%29-Budget-and-Estimation) — story points, hours and cost.
- [07) Iterations](07%29-Iterations) — which iteration delivers each story.
- [Architecture](Architecture) — which components implement each story.
