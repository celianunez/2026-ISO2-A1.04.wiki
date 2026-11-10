# 02) Use Cases

<div class="meta"><span class="pill">45 use cases</span><span class="pill">26 user stories</span><span class="pill">1.73 CU per HU</span><span class="pill">One CU → one iteration</span></div>

The system is use-case driven: each iteration delivers a block of requirements through their use cases, and each use case is realised in exactly one of the 8 iterations. A
use case is **shared** when another user story reuses it, and every specification follows the
template shown at the end of this page. The *Iteration* column is the iteration of the story that owns
the use case, and it must match [07) Iterations](07%29-Iterations).

## Catalogue

| ID | Use case | Type | Primary actor | HU | Iteration | Relations and notes |
|---|---|---|---|---|---:|---|
| CU-01 | Consult my appointments | User | Patient | HU-01 | 3 |  |
| CU-02 | Confirm appointment | User | Patient | HU-01 | 3 |  |
| CU-03 | Cancel appointment | User | Patient; Admissions | HU-01 | 3 | «include» CU-05 · shared: patients cancel their own, admissions any |
| CU-04 | Request appointment change | User | Patient | HU-01 | 3 | Creates a pending request resolved by CU-30 |
| CU-05 | Send notification | System | Scheduler (timer) | HU-02 | 3 | Cross-cutting: included by CU-03, CU-29, CU-28, CU-20 |
| CU-06 | Consult notification inbox | User | Patient | HU-02 | 3 |  |
| CU-07 | Consult test history | User | Patient | HU-03 | 5 | «include» CU-08 |
| CU-08 | Consult the report of a test | User | Patient; Physician | HU-03 | 5 | Reused from the physician reporting flow |
| CU-09 | Submit incident | User | Patient | HU-04 | 6 |  |
| CU-10 | Answer satisfaction survey | User | Patient | HU-04 | 6 | Only once per completed test |
| CU-11 | Consult clinical guides | User | Patient | HU-05 | 6 |  |
| CU-12 | Consult follow-up calendar | User | Patient | HU-05 | 6 |  |
| CU-13 | Prescribe diagnostic test | User | Physician | HU-06 | 2 | Uses the catalogue (HU-23) |
| CU-14 | Prescribe periodic follow-up | User | Physician | HU-07 | 5 | «extend» CU-13 |
| CU-15 | Manage a follow-up series | User | Physician | HU-07 | 5 | Suspend or modify the series |
| CU-16 | Generate future requests | System | Scheduler (timer) | HU-07 | 5 | Triggered by the recurrence calendar |
| CU-17 | Consult the status of my requests | User | Physician | HU-08 | 5 |  |
| CU-18 | Consult available agenda | User | Physician; Admissions | HU-08 | 5 | Read-only; shared with CU-28 |
| CU-19 | Write report | User | Physician | HU-09 | 4 | «include» CU-21 |
| CU-20 | Review and sign report | User | Physician | HU-09 | 4 | «include» CU-05, CU-21 · notifies the patient |
| CU-21 | View the images of the test | User | Physician | HU-25 | 4 | Secondary actor RIS/PACS · uses CU-43 |
| CU-22 | Record test execution | User | Physician | HU-10 | 4 |  |
| CU-23 | Record execution incident | User | Physician | HU-10 | 4 | «extend» CU-22 |
| CU-24 | Consult physician operational metrics | User | Physician | HU-11 | 6 | Shared metrics engine with CU-35 and CU-44 |
| CU-25 | Register patient | User | Admissions | HU-12 | 2 | Secondary actor HCE/admission |
| CU-26 | Modify patient data | User | Admissions | HU-12 | 2 |  |
| CU-27 | Deactivate patient | User | Admissions | HU-12 | 2 | Logical deactivation |
| CU-28 | Assign appointment | User | Admissions | HU-13 | 3 | «include» CU-18, CU-05 |
| CU-29 | Reschedule appointment | User | Admissions | HU-26 | 3 | «include» CU-05 |
| CU-30 | Resolve appointment change request | User | Admissions | HU-26 | 3 | «include» CU-29 · resolves CU-04 |
| CU-31 | Manage daily worklist | User | Admissions | HU-14 | 5 |  |
| CU-32 | Manage waiting list | User | Admissions | HU-15 | 5 |  |
| CU-33 | Change the priority of a request | User | Admissions | HU-15 | 5 | With recorded justification |
| CU-34 | Propose a freed slot | System | Scheduler (timer) | HU-15 | 5 | Triggered when a slot is freed (CU-03, CU-29) |
| CU-35 | Generate operational report | User | Admissions | HU-16 | 6 | Shared metrics engine with CU-24 and CU-44 |
| CU-36 | Configure system parameters | User | Administrator | HU-17 | 1 |  |
| CU-37 | Manage roles and permissions | User | Administrator | HU-18 | 1 |  |
| CU-38 | Record access to clinical data | System | Any authenticated user | HU-19 | 1 | Cross-cutting: invoked by every story that touches clinical data |
| CU-39 | Consult the audit log | User | Administrator | HU-19 | 1 |  |
| CU-40 | Authenticate with SSO | User | All users | HU-20 | 1 | Secondary actor corporate SSO |
| CU-41 | Obtain patient data from HCE/admission | System | System | HU-21 | 2 | Secondary actors HCE, admission |
| CU-42 | Record integration failure | System | System | HU-21 | 2 | Common to every adapter |
| CU-43 | Retrieve images from the PACS | System | System | HU-24 | 4 | Contract used by CU-21 |
| CU-44 | Consult global statistics | User | Administrator | HU-22 | 6 | Shared metrics engine with CU-24 and CU-35 |
| CU-45 | Manage the catalogue of test types | User | Administrator | HU-23 | 1 | One CU with alternative flows (create, edit, deactivate) |

## Relations used

| Relation | Meaning in this project | Example |
|---|---|---|
| «include» | The behaviour is always part of the including use case | CU-28 *Assign appointment* always includes CU-05 *Send notification* |
| «extend» | Optional behaviour added at an extension point | CU-14 *Prescribe periodic follow-up* extends CU-13 |
| Actor generalisation | A use case is started by more than one role | CU-03 is started by patient and by admissions staff |
| System use case | Started by the timer or by another subsystem, not by a person | CU-05, CU-16, CU-34, CU-41, CU-42, CU-43 |

## Worked example · CU-03 Cancel appointment

| Field | Content |
|---|---|
| ID / version / iteration | CU-03 · v0.1 · iteration to be assigned |
| Traceability | HU-01 (primary), HU-26 · RF-01 |
| Goal | Void a future appointment and free the agenda slot |
| Primary actor | Patient (own appointments) or admissions staff (any appointment) |
| Secondary actors | Notification service |
| Relations | «include» CU-05 *Send notification*. Freeing the slot triggers CU-34 |
| Preconditions | The actor is authenticated. The appointment exists, is in the future and is not cancelled. A patient can only cancel their own appointments |
| Trigger | The actor selects *Cancel* on an appointment |
| Main flow | 1. The actor selects a future appointment. 2. The system shows its data and asks for confirmation. 3. The actor confirms. 4. The system sets the appointment to *cancelled* and frees the slot. 5. The system records the action in the audit log and notifies the patient (CU-05). 6. The system shows the confirmation |
| Alternative flows | A1 (step 3): the actor does not confirm; the system returns to the list with no changes. A2 (step 3, admissions): the actor states the reason for the cancellation and continues in step 4 |
| Exceptions | E1 (step 1): the appointment is past or belongs to another patient; the system denies the operation. E2 (step 4): freeing the slot fails; the appointment is not cancelled and an error is reported. E3 (step 5): the notification fails; the appointment stays cancelled and the notice is retried |
| Postconditions | Success: appointment cancelled, slot free and patient notified. Failure: the appointment does not change |
| Business rules / NFR | Every cancellation is audited (HU-19). Pending: is there a minimum cancellation lead time? (parameter of HU-17) |
| Assumptions and decisions | Pending decision: minimum cancellation lead time |

## Rules for writing a new use case

1. One file per use case, using the template above.
2. The main flow has a single successful path; alternatives and exceptions are listed separately with their step of origin and step of return.
3. Name the use case with a verb in infinitive and the object (*Cancel appointment*, not *Cancellation*).
4. Link it to its user story and RF; if another story reuses it, mark it as *shared*.
5. Every access to clinical data includes CU-38.
6. Store the diagram in Visual Paradigm and keep the exported image in the wiki.
