# 02) Use Cases

<div class="meta"><span class="pill">26 use cases</span><span class="pill">26 user stories</span><span class="pill">1 FR : 1 CU</span><span class="pill">One CU → one iteration</span><span class="pill">Client + server part</span></div>

The system is use-case driven. Three rules organise this page:

1. **1 FR : 1 CU, with the same number.** Each user story `HU-nn` is one functional requirement `FR-nn`
   and one use case `CU-nn` (D-23). The smaller actions of a story (cancel, confirm, reschedule…) are
   **flows** of its use case, not separate use cases.
2. **1 CU : 1 iteration.** Each use case is realised in exactly one of the 8 iterations, and the
   *Iteration* column must match [07) Iterations](07%29-Iterations).
3. **Every use case has a client part and a server part** (`CU-nn-C` and `CU-nn-S`, D-24), joined by
   the system actors *Client* and *Server*. Each part has its own sub-issue, branch and tests.

Diagrams and full specifications are written **in the iteration that realises the use case**, not all
at once (assignment, footnote 14). This page keeps the catalogue that every iteration starts from.
The trace of each use case down to code, tests and release is in the
[Requirements Traceability Matrix](Requirements-Traceability-Matrix).

## Actors

| Actor | Type | Generalisation | Notes |
|---|---|---|---|
| Authenticated user | Human (abstract) | – | Holds the SSO session; every role inherits from it |
| Patient | Human | Authenticated user | Only sees their own data |
| Physician | Human | Patient | The assignment gives physicians "all applicable Patient features" |
| Admissions staff | Human | Authenticated user | Final booking of every appointment |
| Administrator | Human | Authenticated user | Configuration, roles, audit, integrations, global statistics |
| Scheduler (timer) | System | – | Starts the time-driven flows: reminders (CU-02), future requests (CU-07) |
| Corporate SSO | External system | – | Secondary actor of CU-20; simulated behind `ISsoGateway` (D-08) |
| HCE / admission | External system | – | Secondary actor of CU-12 and CU-21; simulated behind an adapter (D-08) |
| RIS/PACS | External system | – | Secondary actor of CU-24 and CU-25; simulated behind an adapter (D-08) |
| Client | System | – | Actor of the **server** diagrams: the part that calls the server |
| Server | System | – | Actor of the **client** diagrams: the part that answers the client |

## General diagram

All 26 use cases, grouped by the role that starts them (click to open at full size). The client and
server parts are drawn in the diagram of each iteration, for example [Iteration 1](Iteration-01).

<a href="diagrams/general-use-cases.png"><img src="diagrams/general-use-cases.png" alt="General use case diagram" width="800"/></a>

Source: [`general-use-cases.puml`](diagrams/general-use-cases.puml) · shared actors: [`_actors.puml`](diagrams/_actors.puml) · [how to regenerate](diagrams/README.md)

## Client part and server part

| Part | Responsibility | Where it lives (modular monolith) | Tested with |
|---|---|---|---|
| **Client** `CU-nn-C` | Screen, input format checks, confirmation dialogs, call to the server, show results and errors | UI page of the role in `radio-app` and its REST call | UI / controller tests against a server stub |
| **Server** `CU-nn-S` | Business rules, permission check, state changes, persistence, audit (CU-19-S), calls to the adapters | `web` + `api` + `application` + `domain` of the module that owns the use case | Unit tests of the application service and integration tests with the simulators |

Rules: the client never decides a business rule on its own (the server repeats every check, NFR of
HU-18); the server never depends on the client; both sides only share the `api` contract (D-03).

## Catalogue

*Spec* is the bullet of the assignment that the story comes from: *Pat* = Patients, *Ph* = Physicians,
*Adm* = Administrative / Admissions, *Sys* = System administrators (for example *Pat·1* = Patients,
bullet 1). Four bullets were split into two or three stories so that each one fits in one iteration
(D-23): *Adm·2* → HU-13, HU-26 · *Ph·4* → HU-09, HU-25 · *Sys·1* → HU-17, HU-23 · *Sys·4* → HU-20, HU-21, HU-24.

| CU | Use case | Primary actor | Secondary actors | Spec | It. | Flows (former CU of v1) | Relations |
|---|---|---|---|---|---:|---|---|
| CU-01 | Manage my appointments | Patient | – | Pat·1 | 3 | Consult (01), confirm (02), cancel (03), request a change (04) | «include» CU-02-S (notice) · CU-15 freed-slot follow-up (Iteration 5) · a change request is resolved in CU-26 |
| CU-02 | Receive notifications and reminders | Patient | Scheduler | Pat·2 | 3 | Send notification (05), consult the inbox (06) | Server part included by CU-01, CU-09, CU-13, CU-26 |
| CU-03 | Consult my test history | Patient | – | Pat·3 | 5 | Consult the history (07), open a report (08) | Reuses the report reading of CU-09-S · «include» CU-19-S |
| CU-04 | Submit incidents and satisfaction surveys | Patient | – | Pat·4 | 6 | Submit an incident (09), answer a survey (10) | – |
| CU-05 | Consult clinical guides and follow-up calendar | Patient | – | Pat·5 | 6 | Consult guides (11), consult the follow-up calendar (12) | Reads CU-23 (guides) and CU-07 (series) |
| CU-06 | Prescribe a diagnostic test | Physician | – | Ph·1 | 2 | Prescribe (13) | Reads the catalogue of CU-23 · «include» CU-19-S |
| CU-07 | Order periodic follow-up tests | Physician | Scheduler | Ph·2 | 5 | Prescribe a follow-up (14), manage the series (15), generate future requests (16) | «extend» CU-06 |
| CU-08 | Track my requests and consult the agendas | Physician | – | Ph·3 | 5 | Status of my requests (17), available agenda (18) | Agenda query shared with CU-13-S |
| CU-09 | Write, review and sign diagnostic reports | Physician | – | Ph·4 | 4 | Write (19), review and sign (20) | «include» CU-02-S (report available) · «include» CU-19-S · opens CU-25 |
| CU-10 | Record the execution of the test and its incidents | Physician | – | Ph·5 | 4 | Record execution (22), record an incident (23) | – |
| CU-11 | Consult operational metrics of my requests | Physician | – | Ph·6 | 6 | Physician metrics (24) | Shared metrics engine with CU-16 and CU-22 (D-11) |
| CU-12 | Manage patient demographic data | Admissions staff | HCE / admission | Adm·1 | 2 | Register (25), modify (26), deactivate (27) | Uses CU-21-S to read the patient from HCE · «include» CU-19-S |
| CU-13 | Assign appointments in the agenda | Admissions staff | – | Adm·2 | 3 | Assign (28) | «include» CU-02-S · uses the agenda query of CU-08-S |
| CU-14 | Manage daily worklists | Admissions staff | – | Adm·3 | 5 | Daily worklist (31) | – |
| CU-15 | Manage waiting lists and priorities | Admissions staff | Scheduler | Adm·4 | 5 | Waiting list (32), change a priority (33), propose a freed slot (34) | Freed-slot flow started by CU-01 and CU-26 |
| CU-16 | Generate operational reports | Admissions staff | – | Adm·5 | 6 | Operational report (35) | Shared metrics engine (D-11) |
| CU-17 | Configure system parameters | Administrator | – | Sys·1 | 1 | Configure parameters (36) | «include» CU-19-S |
| CU-18 | Manage roles and permissions | Administrator | – | Sys·2 | 1 | Manage roles (37) | «include» CU-19-S · its permission check is used by every CU-nn-S |
| CU-19 | Audit activity and access to clinical data | Administrator | – | Sys·3 | 1 | Record access (38, server), consult the audit log (39) | Server part included by every use case that touches clinical data |
| CU-20 | Log in with the corporate SSO | Authenticated user | Corporate SSO | Sys·4 | 1 | Authenticate (40) | Integration-failure flow (former 42) |
| CU-21 | Integrate HCE and admission | Administrator | HCE / admission | Sys·4 | 2 | Obtain patient data (41), record an integration failure (42) | Server part used by CU-12 |
| CU-22 | Consult global statistics and usage reports | Administrator | – | Sys·5 | 6 | Global statistics (44) | Shared metrics engine (D-11) |
| CU-23 | Manage the catalogue of test types | Administrator | – | Sys·1 | 1 | Create, edit, deactivate (45) | «include» CU-19-S · read by CU-05, CU-06, CU-13 |
| CU-24 | Integrate RIS/PACS | Administrator | RIS/PACS | Sys·4 | 4 | Retrieve images (43), record an integration failure (42) | Server part used by CU-25 |
| CU-25 | View DICOM images from the report | Physician | RIS/PACS | Ph·4 | 4 | View images (21) | Uses CU-24-S · «include» CU-19-S |
| CU-26 | Reschedule and cancel appointments and resolve change requests | Admissions staff | – | Adm·2 | 3 | Reschedule (29), resolve a change request (30), cancel any appointment (part of 03) | «include» CU-02-S · resolves the requests of CU-01 · starts the freed-slot flow of CU-15 |

### Client and server parts per use case

| CU | Client part `-C` | Server part `-S` |
|---|---|---|
| CU-01 | Patient page with the list of appointments and the confirm / cancel / request-change actions | Rules (only own and future appointments), status changes, free the slot, create the change request |
| CU-02 | Patient notification inbox | Scheduler job for reminders, notices on events, channel stub (in-app, email) |
| CU-03 | Patient history page and report viewer | History query of own tests, report reading, audit |
| CU-04 | Incident form and survey form | Store incidents and answers, one survey per completed test |
| CU-05 | Guides page and follow-up calendar | Read guides of the catalogue and the planned dates of the series |
| CU-06 | Prescription form (patient, test type, indication, justification, priority) | Validation, safety and consent warnings, request created as *pending appointment* |
| CU-07 | Follow-up form and series management | Series rules, Scheduler job that generates the future requests |
| CU-08 | Physician requests list with filters and read-only agenda | Requests and agenda queries |
| CU-09 | Report editor (draft, edit, sign) | Versioning, signature, assigned-patient check, notice to the patient |
| CU-10 | Execution form and incident form | Record execution, request becomes *performed* |
| CU-11 | Physician metrics page | Metrics engine limited to the physician's requests |
| CU-12 | Patient form (register, modify, deactivate) | Duplicate check, change log, logical deactivation, data from HCE |
| CU-13 | Booking screen with free slots | Compatibility and non-overlap rules, booking, notice |
| CU-14 | Daily worklist screen | Worklist by room / equipment / professional, reassignment |
| CU-15 | Waiting list screen and priority change | Ordering by priority and seniority, justification, freed-slot proposal |
| CU-16 | Report screen with filters and export | Metrics engine for the whole service |
| CU-17 | Parameter editor | Parameter storage, applies only to future appointments, audit |
| CU-18 | Role and permission editor | Roles, permission check used by all servers, audit |
| CU-19 | Audit log viewer with filters | Append-only audit record (D-10) and its queries |
| CU-20 | Login page and SSO redirect | SSO gateway, session, role mapping, clear error when the SSO is down |
| CU-21 | Integration status page (connections and failures) | HCE/admission adapter with simulator, failure log |
| CU-22 | Global statistics page with export | Metrics engine for the whole system |
| CU-23 | Catalogue editor | Test types with all attributes, validation, logical deactivation, audit |
| CU-24 | Integration status page (PACS) | PACS adapter with simulator, failure log, no image stored (D-12) |
| CU-25 | DICOM web viewer opened from the report | Image access through CU-24-S, assigned-patient check, audit |
| CU-26 | Agenda screen with reschedule / cancel and the change-request queue | Same rules as CU-13, free the slot, accept or reject requests, notice |

## Relations used

| Relation | Meaning in this project | Example |
|---|---|---|
| «include» | The behaviour is always part of the including use case | CU-13 *Assign appointments* always includes CU-02-S (notice to the patient) |
| «extend» | Optional behaviour added at an extension point | CU-07 *Order periodic follow-up tests* extends CU-06 |
| Actor generalisation | A role inherits the use cases of another | Physician inherits from Patient; every role from Authenticated user |
| Client ↔ Server | Each use case is drawn twice: the client part talks to the *Server* actor, the server part is started by the *Client* actor | CU-20-C → Server · Client → CU-20-S → Corporate SSO |
| Time-driven flow | A flow started by the Scheduler, not by a person | Reminders in CU-02-S, future requests in CU-07-S, freed slots in CU-15-S |

## Former use cases (v1 → v2)

Version 1 of this page had 45 use cases (1.73 per story). They are now flows; the column *Flows* of the
catalogue keeps their old number between brackets so that earlier minutes and documents can still be
followed. The old cross-cutting use cases became server parts: CU-38 → **CU-19-S** (record access),
CU-05 → **CU-02-S** (send notification), CU-42 → the integration-failure flow of **CU-20, CU-21, CU-24**.

## Worked example · CU-01 Manage my appointments (flow *Cancel*)

| Field | Content |
|---|---|
| ID / version / iteration | CU-01 · v0.2 · Iteration 3 |
| Traceability | HU-01 · FR-01 · Spec Pat·1 |
| Goal | Let the patient consult, confirm, cancel or ask to change their future appointments |
| Primary actor | Patient (own appointments only) |
| Secondary actors | Notification service (CU-02-S) |
| Relations | «include» CU-02-S. The CU-15 freed-slot follow-up is planned for Iteration 5. A change request is resolved by admissions in CU-26 |
| Preconditions | The patient is authenticated (CU-20). The appointment exists, is in the future and is not cancelled |
| Trigger | The patient opens *My appointments* |
| Main flow | 1. The system shows the patient's future appointments (test, date, time, room, status). 2. The patient selects an appointment and an action. 3. The system shows its data and asks for confirmation. 4. The patient confirms. 5. The system applies the action, records it in the audit log (CU-19-S) and, for a patient cancellation in Iteration 3, writes the CU-02 inbox notice and cancels the reminder in the same transaction. Confirmation and change-request submission are shown on the page. CU-26 notifies the patient when admissions resolves the request. 6. The system shows the result |
| Alternative flows | A1 *Confirm* (step 2): the appointment becomes *confirmed*. A2 *Cancel* (step 2): the appointment becomes *cancelled* and the slot is freed. A3 *Request change* (step 2): a pending request is created for admissions (CU-26) and the patient sees its status. A4 (step 4): the patient does not confirm; the system returns to the list with no changes |
| Exceptions | E1 (step 2): the appointment is past or belongs to another patient; the server denies the operation. E2 (step 5): freeing the slot or saving the notice, reminder change or audit fails; the cancellation and its related writes roll back, and an error is reported. E3 (after commit): delivery fails; the cancellation stays saved and radio-jobs retries the pending notice (D-43, D-45) |
| Postconditions | Success: the appointment has its new status, the slot is free if it was cancelled, and the cancellation notice is available in the inbox. Failure before commit leaves the appointment unchanged |
| **Client part CU-01-C** | Steps 1–4 and 6: list, action buttons, confirmation dialog, error messages. Hides the actions that are not allowed, but does not decide them |
| **Server part CU-01-S** | Steps 1 and 5: query of own appointments, ownership and date checks (E1), status change, slot release, audit and notice |
| Business rules / NFR | Every change is audited (HU-19). Pending: is there a minimum cancellation lead time? (parameter of HU-17) |
| Assumptions and decisions | D-23, D-24 · pending decision: minimum cancellation lead time |

## Rules for writing a use case

1. The specification is written in the iteration of the use case, with the template above, and is
   copied into its GitHub issue (template *Use case*, D-24). The wiki keeps the catalogue and the
   diagrams; the issue keeps the detailed specification and its acceptance criteria.
2. The main flow has a single successful path; alternatives and exceptions are listed separately with their step of origin and step of return.
3. Name the use case with a verb in infinitive and the object (*Assign appointments*, not *Assignment*).
4. Keep the number of the story: HU-nn ↔ FR-nn ↔ CU-nn. A new action of a story is a new flow, not a new use case.
5. Fill in both the client part and the server part, and open one sub-issue for each.
6. Every access to clinical data includes CU-19-S.
7. The diagram is a PlantUML file in [`diagrams/`](diagrams/README.md): one per iteration, plus the general diagram, with the shared actors of `diagrams/_actors.puml`. The `.png` is regenerated from the `.puml`, and the `.xmi` is the import file for Visual Paradigm.
