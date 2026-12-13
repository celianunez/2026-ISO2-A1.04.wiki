# Architecture

<div class="meta"><span class="pill">Modular monolith</span><span class="pill">17 components = 17 Maven modules + radio-app</span><span class="pill">Proposal v0.3</span></div>

> Source: [`docs/architecture/architecture-proposal.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/development-workflow/docs/architecture/architecture-proposal.md)
> **v0.3** (Alejandro Aceña, 04/11/2026, reviewed with Pablo) and decisions D-01…D-13 and D-19…D-20
> of `DECISIONS.md`. It replaces the draft v0.2 of 27/10/2026, which had 21 components (with a
> central API component, a central persistence component and one integration module); that draft
> is kept only in [10) Project History](10%29-Project-History). Everything here is still *proposed*
> until the team meeting accepts it.

**What changed from v0.2:** one Maven module per component (17) plus `radio-app`, which only starts
the application; no central API module (each module has its own `api` package, D-03); no central
persistence module (each module owns its tables, D-06); the messaging adapter lives inside
`radio-notification`; three adapter modules, one per external system, each with a simulator (D-08).
`radio-app` exists from Iteration 1 (D-19). The module of each component, the configuration in which
it appears and its quality requirements are in [09) Version Control](09%29-Version-Control),
[Configurations and Releases](Configurations-and-Releases) and [08) Quality Report](08%29-Quality-Report).

## Architectural style and technology

- **Style:** a modular monolith. There are 17 component modules, deployed together as **one Spring Boot application** (`radio-app`).
- **Inside each module:** the layers are `api` (public interfaces, DTOs, REST controllers), `domain`, `application` and `infrastructure`.
- **Module communication:** modules communicate only through the other module's `api` interfaces. A module never uses another module's classes or tables directly.
- **External systems:** each one (SSO, HCE/admission, PACS) has its own adapter module with a **simulator**, as HU-20, HU-21 and HU-24 require.
- **Stack:** Java 17 · Maven (multi-module) · Spring Boot 3.5.16 · JUnit 5.

## Components (= Maven modules)

| ID | Maven module | Component | Responsibility | Provides | REST api | User stories |
|----|--------------|-----------|----------------|----------|----------|--------------|
| C1 | `radio-auth` | Identity & Access | SSO login, users, roles and permissions (matrix of 4 roles). Configures Spring Security for the whole application. | `IAuthenticationService`, `IAuthorizationService` | `/api/auth` | HU-18, HU-20 |
| C2 | `radio-configuration` | Configuration | Room schedules, appointment policies, priority levels, reminder lead time. Changes apply only to future appointments. | `IConfigurationService` | `/api/config` | HU-17 |
| C3 | `radio-catalogue` | Test Catalogue & Guides | Test types and their attributes (modality, room/equipment, duration, preparation, contrast/consent, restrictions, follow-up suitability). Clinical guides. Logical deactivation. | `ICatalogueService` | `/api/catalogue` | HU-23, HU-05 |
| C4 | `radio-patient` | Patients | Register, update and deactivate patients (logical deactivation, no duplicates). Gets data from HCE/admission. | `IPatientService` | `/api/patients` | HU-12, HU-21 |
| C5 | `radio-request` | Diagnostic Requests | Prescribing tests, follow-up series, priority changes, filters, follow-up calendar. **Owns the request status.** | `IRequestService` | `/api/requests` | HU-06, HU-07, HU-08, HU-05, HU-15 |
| C6 | `radio-scheduling` | Scheduling | Agenda and free slots, booking without overlaps, confirm/cancel/reschedule, change requests, daily worklists, waiting list, proposing freed slots. | `ISchedulingService` | `/api/appointments` | HU-01, HU-13, HU-26, HU-14, HU-15, HU-08 |
| C7 | `radio-execution` | Exam Execution | Records how the exam was performed (actual time, room/equipment, notes) and its incidents. | `IExecutionService` | `/api/executions` | HU-10 |
| C8 | `radio-report` | Diagnostic Reports | Draft, edit, review and sign reports. Signed reports are versioned and never overwritten. Patient's test history. | `IReportService` | `/api/reports` | HU-09, HU-03 |
| C9 | `radio-image` | Image Access | Opens the DICOM web viewer from the report, applies the image access policy, shows a clear message if the PACS is down. | `IImageService` | `/api/images` | HU-25, HU-24 |
| C10 | `radio-feedback` | Incidents & Surveys | Patient incidents, and a satisfaction survey only once per completed test. | `IFeedbackService` | `/api/feedback` | HU-04 |
| C11 | `radio-metrics` | Metrics & Statistics | One metrics engine for physician metrics, operational reports and global statistics. Filters by period and export. | `IMetricsService` | `/api/metrics` | HU-11, HU-16, HU-22 |
| C12 | `radio-notification` | Notifications | Notifications, reminders, preparation instructions, patient inbox. Contains the email/push channel (a stub at first). | `INotificationService` | `/api/notifications` | HU-02 |
| C13 | `radio-audit` | Audit | Records user, date, action and resource for every access to clinical data, and lets the administrator query it. Records cannot be edited or deleted. | `IAuditService` | `/api/audit` | HU-19 |
| C14 | `radio-jobs` | Job Scheduler | The "timer" actor: sends due reminders and generates follow-up requests. | – | – | HU-02, HU-07 |
| C15 | `radio-sso-adapter` | SSO Adapter | Connection to the corporate SSO, plus a simulator. | `ISsoGateway` | – | HU-20 |
| C16 | `radio-hce-adapter` | HCE / Admission Adapter | FHIR/HL7 connection to HCE and admission, plus a simulator. | `IHceGateway` | – | HU-21 |
| C17 | `radio-pacs-adapter` | RIS/PACS Adapter | DICOM query and retrieve, plus a simulator. Images are never copied. | `IPacsGateway` | – | HU-24 |
| – | `radio-app` | *(not a component)* | `@SpringBootApplication`, configuration (`application.yml`, profiles to choose real adapters or simulators), static web pages of the UI. Depends on all 17 modules and builds the executable jar. | – | – | – |

## Interfaces

Each interface lives in the `api` package of the module that provides it.

| Interface | Module | Used by | Main operations (draft) |
|-----------|--------|---------|-------------------------|
| `IAuthenticationService` | C1 auth | UI (REST) | `loginWithSso()`, `currentUser()`, `logout()` |
| `IAuthorizationService` | C1 auth | UI (REST) | `assignRole(user, role)`, `removeRole(user, role)`, `getPermissions(user)` (checks are done by Spring Security) |
| `IConfigurationService` | C2 configuration | C6, C12 | `getRoomSchedule(room)`, `getAppointmentPolicy()`, `getPriorityLevels()`, `getReminderLeadTime()`, `update(parameter, value)` |
| `ICatalogueService` | C3 catalogue | C5, C6, C12 | `findTestType(id)`, `listActiveTestTypes()`, `isRequestable(id)`, `getGuides(testType)`, `create/update/deactivate(...)` |
| `IPatientService` | C4 patient | C5, C6 | `register(data)`, `update(id, data)`, `deactivate(id)`, `findById(id)`, `search(criteria)` |
| `IRequestService` | C5 request | C6, C7, C8, C14 | `create(...)`, `createFollowUpSeries(...)`, `suspendSeries(id)`, `find(filters)`, `getPendingForScheduling()`, `changePriority(id, priority, justification)`, `markScheduled(id)`, `markUnscheduled(id)`, `markPerformed(id)`, `markReported(id)`, `cancel(id)`, `generateDueFollowUps()`, `getFollowUpCalendar(patient)` |
| `ISchedulingService` | C6 scheduling | C7, C10 | `findFreeSlots(testType, period)`, `book(requestId, slot)`, `confirm(id)`, `cancel(id)`, `reschedule(id, slot)`, `requestChange(...)`, `resolveChange(id, accepted)`, `getPatientAppointments(patient)`, `getDailyWorklist(date, room/professional)`, `reassign(...)`, `getWaitingList()` |
| `IExecutionService` | C7 execution | C8 | `registerExecution(appointmentId, data)`, `registerIncident(executionId, incident)`, `getExecution(requestId)` |
| `IReportService` | C8 report | UI (REST) | `saveDraft(...)`, `sign(reportId)`, `getReport(id)`, `getVersions(id)`, `getPatientHistory(patient)` |
| `IImageService` | C9 image | C8 | `openViewer(requestId)` → viewer URL, or a "PACS unavailable" result |
| `IFeedbackService` | C10 feedback | UI (REST) | `submitIncident(...)`, `getMyIncidents(patient)`, `getTestsAwaitingSurvey()`, `getMyAppointments()`, `submitSurvey(requestId, answers)` |
| `IMetricsService` | C11 metrics | UI (REST) | `physicianMetrics(physician, period)`, `operationalReport(filters)`, `globalStatistics(filters)`, `export(report, format)` |
| `INotificationService` | C12 notification | C6, C8, C14 | `notify(patient, type, data)`, `scheduleReminder(appointment)`, `cancelReminder(appointment)`, `sendDueReminders()`, `getInbox(patient)` |
| `IAuditService` | C13 audit | C1, C2, C4, C5, C8, C9 | `record(user, action, resource)`, `query(filters)` (there is no update or delete) |
| `ISsoGateway` | C15 sso-adapter | C1 | `authenticate(token)`, `getCorporateIdentity(token)` |
| `IHceGateway` | C16 hce-adapter | C4 | `findPatient(identifier)` |
| `IPacsGateway` | C17 pacs-adapter | C9 | `findStudies(requestId)`, `getViewerUrl(studyUid)` |

## Dependencies between modules

This table is the list of `<dependency>` entries between our modules in each `pom.xml`. A module depends on another one because it uses that module's interface.

| Module | Depends on | Interfaces used |
|--------|------------|-----------------|
| C1 `radio-auth` | sso-adapter, audit | `ISsoGateway`, `IAuditService` |
| C2 `radio-configuration` | audit | `IAuditService` |
| C3 `radio-catalogue` | – | – |
| C4 `radio-patient` | hce-adapter, audit | `IHceGateway`, `IAuditService` |
| C5 `radio-request` | patient, catalogue, audit | `IPatientService`, `ICatalogueService`, `IAuditService` |
| C6 `radio-scheduling` | request, patient, catalogue, configuration, notification | `IRequestService`, `IPatientService`, `ICatalogueService`, `IConfigurationService`, `INotificationService` |
| C7 `radio-execution` | scheduling, request | `ISchedulingService`, `IRequestService` |
| C8 `radio-report` | request, execution, image, notification, audit | `IRequestService`, `IExecutionService`, `IImageService`, `INotificationService`, `IAuditService` |
| C9 `radio-image` | pacs-adapter, audit | `IPacsGateway`, `IAuditService` |
| C10 `radio-feedback` | scheduling | `ISchedulingService` |
| C11 `radio-metrics` | – | read-only queries (decision D-06) |
| C12 `radio-notification` | configuration, catalogue | `IConfigurationService`, `ICatalogueService` |
| C13 `radio-audit` | – | – |
| C14 `radio-jobs` | notification, request | `INotificationService`, `IRequestService` |
| C15–C17 adapters | – | – |
| `radio-app` | all 17 modules | – |

**There are no cycles.** Ordering the modules by levels shows it: each module only depends on modules of lower levels. This is also a valid build order.

| Level | Modules |
|:-----:|---------|
| 0 | audit, catalogue, metrics, sso-adapter, hce-adapter, pacs-adapter |
| 1 | auth, configuration, patient, image |
| 2 | request, notification |
| 3 | scheduling, jobs |
| 4 | execution, feedback |
| 5 | report |
| 6 | radio-app |

**Rules:**

- A module only uses the `api` package of another module.
- No module depends on `radio-app`.
- The adapters do not depend on any of our modules.
- Only C5 changes the request status. C6 calls `markScheduled` and `markUnscheduled`, C7 `markPerformed`, and C8 `markReported`.
- Permissions are checked on the server with Spring Security (HU-18). This is configured in C1, and the other modules use the roles and the current user from Spring Security.
- Every access to clinical data calls `IAuditService` (CU-19-S).
- Integration failures are recorded and never block the rest of the system (integration-failure flow of CU-20, CU-21 and CU-24). For example, if the PACS is down, the physician can still write the report (HU-25).

## Communication between components

| From → To | Mechanism |
|-----------|-----------|
| UI → modules | HTTP/JSON. Each module exposes its own REST api (`/api/...`). |
| Module → module | Direct Java calls through the other module's `api` interfaces (Spring dependency injection). This matches the «include» relations of the use cases. |
| Job Scheduler → modules | Periodic calls: `sendDueReminders()` and `generateDueFollowUps()`. |
| Module → database | JPA, each module with its own tables. |
| Adapters → external systems | SSO: OpenID Connect or SAML (pending decision). HCE/admission: FHIR/HL7. PACS: DICOM. Notifications: SMTP/push (stub). |

### Main flow (end to end)

1. A user logs in with the SSO: C1 → `ISsoGateway`. The role comes from the role matrix of HU-18.
2. Admissions registers a patient: C4 gets the data with `IHceGateway`. If the HCE fails, the failure is recorded and the data is entered manually.
3. A physician prescribes a test: C5 checks the patient (`IPatientService`) and the test rules (`ICatalogueService`). The request status becomes *pending appointment*.
4. Admissions books an appointment:
   - C6 only accepts a compatible slot without overlaps.
   - Then it calls `IRequestService.markScheduled`.
   - Finally it calls `INotificationService` (notification and reminder).
5. The patient confirms, cancels or asks to change the appointment (C6). A cancellation frees the slot, and the waiting list proposes the most urgent compatible request (HU-15).
6. The Job Scheduler (C14) sends the reminders that are due and generates the follow-up requests.
7. The physician records the exam execution: C7 → `IRequestService.markPerformed`.
8. The physician writes and signs the report:
   - C8 opens the images with `IImageService` (C9 → `IPacsGateway`).
   - The physician signs; the report becomes a new version that is never overwritten.
   - Then C8 calls `IRequestService.markReported` and `INotificationService` (report available).
9. The patient checks their history and the report (C8), and every access is recorded with `IAuditService`.

## Component diagram

```mermaid
flowchart TB
    UI["Web UI - browser<br/>one view per role"]

    subgraph APP["radio-app - one Spring Boot application with 17 component modules"]
        subgraph BUS["Business modules"]
            AUTH["C1 radio-auth<br/>IAuthenticationService<br/>IAuthorizationService"]
            CONF["C2 radio-configuration<br/>IConfigurationService"]
            CAT["C3 radio-catalogue<br/>ICatalogueService"]
            PAT["C4 radio-patient<br/>IPatientService"]
            REQ["C5 radio-request<br/>IRequestService"]
            SCH["C6 radio-scheduling<br/>ISchedulingService"]
            EXE["C7 radio-execution<br/>IExecutionService"]
            REP["C8 radio-report<br/>IReportService"]
            IMG["C9 radio-image<br/>IImageService"]
            FBK["C10 radio-feedback<br/>IFeedbackService"]
            MET["C11 radio-metrics<br/>IMetricsService"]
        end
        subgraph CROSS["Cross-cutting modules"]
            NOT["C12 radio-notification<br/>INotificationService"]
            AUD["C13 radio-audit<br/>IAuditService"]
            JOB["C14 radio-jobs<br/>timer"]
        end
        subgraph ADP["Integration adapters - each with a simulator"]
            SSOA["C15 radio-sso-adapter<br/>ISsoGateway"]
            HCEA["C16 radio-hce-adapter<br/>IHceGateway"]
            PACSA["C17 radio-pacs-adapter<br/>IPacsGateway"]
        end
    end

    subgraph EXT["External systems"]
        DB[("Database")]
        SSO["Corporate SSO"]
        HCE["HCE / Admission"]
        PACS["RIS / PACS"]
        MAIL["Email / push service"]
    end

    UI -->|"REST HTTP/JSON - each module has its own api"| APP

    REQ -.->|IPatientService| PAT
    REQ -.->|ICatalogueService| CAT
    SCH -.->|IRequestService| REQ
    SCH -.->|IPatientService| PAT
    SCH -.->|ICatalogueService| CAT
    SCH -.->|IConfigurationService| CONF
    SCH -.->|INotificationService| NOT
    EXE -.->|ISchedulingService| SCH
    EXE -.->|IRequestService| REQ
    REP -.->|IRequestService| REQ
    REP -.->|IExecutionService| EXE
    REP -.->|IImageService| IMG
    REP -.->|INotificationService| NOT
    FBK -.->|ISchedulingService| SCH
    NOT -.->|IConfigurationService| CONF
    NOT -.->|ICatalogueService| CAT
    JOB -.->|INotificationService| NOT
    JOB -.->|IRequestService| REQ
    BUS -.->|IAuditService| AUD
    AUTH -.->|ISsoGateway| SSOA
    PAT -.->|IHceGateway| HCEA
    IMG -.->|IPacsGateway| PACSA

    APP -->|"JPA - each module its own tables"| DB
    SSOA -->|"OpenID Connect or SAML"| SSO
    HCEA -->|"FHIR / HL7"| HCE
    PACSA -->|DICOM| PACS
    NOT -->|"SMTP / push - stub"| MAIL
```

*Dashed arrow = Maven dependency: the module uses the interface named on the arrow. Solid arrow = communication protocol. `IAuditService` is used by C1, C2, C4, C5, C8 and C9; the diagram shows it as a single arrow.*

## Request lifecycle (`radio-request`)

```
pending appointment → scheduled → performed → reported
any status before performed → cancelled
```

## Related pages

- [Module Structure](Module-Structure) — Maven layout, packages and coding conventions.
- [Risks and Open Questions](Risks-and-Open-Questions) — what is still undecided (P-01…P-13).
- [08) Quality Report](08%29-Quality-Report) — quality requirements per module.
