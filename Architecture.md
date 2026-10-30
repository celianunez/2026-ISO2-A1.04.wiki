# Architecture

<div class="meta"><span class="pill">Layered modular monolith</span><span class="pill">21 components</span><span class="pill">Draft v0.2</span></div>

> Source: `architecture-proposal.md` (Alejandro Aceña, 27/10/2026, draft for team discussion). Everything here is a proposal: it must be agreed by the team and recorded in `DECISIONS.md` before implementation starts.

## Architectural style

A **layered modular monolith**:

- **Layers:** Presentation → Business → Infrastructure.
- **Modules:** the business layer has one module per functional area. The 26 user stories are grouped into 11 business modules plus 3 cross-cutting modules, instead of one module per story.
- **Interfaces:** every module exposes a public interface (`I...Service`). Other modules may only use that interface — never another module's classes or tables.
- **External systems:** each one is behind an `I...Gateway`, implemented by a replaceable adapter that also has a **simulator** (required by HU-20, HU-21 and HU-24).

Why this style: it fits a team of six and the course timeline, needs a single deployment, is easy to test with mocks and simulators, and maps directly to a Maven multi-module project. Microservices were rejected: too much operational overhead for the scope.

<div class="diagram">
<div class="layer"><div class="layer-title">Presentation</div><div class="row"><div class="box"><b>C1 · UI client</b><span>one view per role</span></div><div class="box"><b>C2 · API / controllers</b><span>validation + permissions on the server</span></div></div></div>
<div class="arrow">▼ HTTP / JSON ▼</div>
<div class="layer"><div class="layer-title">Business · one module per functional area</div><div class="row"><div class="box core"><b>C3 · Identity &amp; access</b><span>IAuthentication / IAuthorization</span></div><div class="box core"><b>C4 · Configuration</b><span>IConfigurationService</span></div><div class="box core"><b>C5 · Catalogue &amp; guides</b><span>ICatalogueService</span></div><div class="box core"><b>C6 · Patients</b><span>IPatientService</span></div></div><div class="row"><div class="box core"><b>C7 · Requests</b><span>IRequestService · owns the status</span></div><div class="box core"><b>C8 · Scheduling</b><span>ISchedulingService</span></div><div class="box core"><b>C9 · Execution</b><span>IExecutionService</span></div></div><div class="row"><div class="box core"><b>C10 · Reports</b><span>IReportService</span></div><div class="box core"><b>C11 · Image access</b><span>IImageService</span></div><div class="box core"><b>C12 · Incidents &amp; surveys</b><span>IFeedbackService</span></div><div class="box core"><b>C13 · Metrics</b><span>IMetricsService</span></div></div></div>
<div class="arrow">▼ interfaces ▼</div>
<div class="layer"><div class="layer-title">Cross-cutting</div><div class="row"><div class="box"><b>C14 · Notifications</b><span>INotificationService</span></div><div class="box"><b>C15 · Audit</b><span>IAuditService · append-only</span></div><div class="box"><b>C16 · Job scheduler</b><span>the “timer” actor</span></div></div></div>
<div class="arrow">▼ interfaces implemented by infrastructure ▼</div>
<div class="layer"><div class="layer-title">Infrastructure · adapters with simulators</div><div class="row"><div class="box"><b>C17 · Persistence</b><span>I...Repository · JPA/JDBC</span></div><div class="box"><b>C18 · SSO adapter</b><span>ISsoGateway + simulator</span></div><div class="box"><b>C19 · HCE / admission</b><span>IHceGateway · FHIR/HL7</span></div><div class="box"><b>C20 · RIS/PACS</b><span>IPacsGateway · DICOM</span></div><div class="box"><b>C21 · Messaging</b><span>IMessageChannel</span></div></div></div>
<div class="arrow">▼ protocols ▼</div>
<div class="layer"><div class="layer-title">External systems</div><div class="row"><div class="box"><b>Database</b><span>SQL</span></div><div class="box"><b>Corporate SSO</b><span>OpenID Connect or SAML</span></div><div class="box"><b>HCE / admission</b><span>FHIR / HL7</span></div><div class="box"><b>RIS / PACS</b><span>DICOM</span></div><div class="box"><b>Email / push</b><span>SMTP / push</span></div></div></div>
</div>

## Components and responsibilities

| ID | Component | Layer | Responsibility | Stories |
|---|---|---|---|---|
| C1 | UI client | Presentation | Screens for each role. No business logic | all |
| C2 | API / controllers | Presentation | Entry point, input validation, authentication and permissions on the server | all |
| C3 | Identity & access | Business | SSO login, users, roles, permissions; role from the corporate identity | HU-18, HU-20 |
| C4 | Configuration | Business | Room schedules, booking policies, priority levels, reminder lead time. Changes apply to future appointments only | HU-17 |
| C5 | Catalogue & guides | Business | Test types with all attributes (modality, room, duration, preparation, contrast, restrictions, follow-up suitability) and clinical guides. Logical deactivation | HU-23, HU-05 |
| C6 | Patients | Business | Register, update, deactivate patients (logical). Gets data from HCE/admission | HU-12, HU-21 |
| C7 | Diagnostic requests | Business | Prescription, follow-up series, status and filters, follow-up calendar. **Owns the request status** | HU-06, HU-07, HU-08, HU-05 |
| C8 | Scheduling | Business | Agenda and free slots, non-overlapping booking, confirm/cancel/reschedule, change requests, worklists, waiting list by priority, freed-slot proposals | HU-01, HU-13, HU-26, HU-14, HU-15, HU-08 |
| C9 | Exam execution | Business | Actual time, room/equipment, notes and incidents; marks the request as performed | HU-10 |
| C10 | Diagnostic reports | Business | Draft, edit, review and sign with versioning (a signed report is never overwritten); patient history | HU-09, HU-03 |
| C11 | Image access | Business | Opens the DICOM web viewer from the report, applies the access policy, degrades gracefully when the PACS is down | HU-25, HU-24 |
| C12 | Incidents & surveys | Business | Patient incidents (optionally linked to an appointment) and a survey answered once per completed test | HU-04 |
| C13 | Metrics & statistics | Business | **One shared metrics engine** for physician metrics, operational reports and global statistics; filters and export | HU-11, HU-16, HU-22 |
| C14 | Notifications | Cross-cutting | Reminders, preparation, report-available notices, patient inbox; the channel is decoupled | HU-02 |
| C15 | Audit | Cross-cutting | User, date, action and resource for every clinical access; queryable; records cannot be edited or deleted | HU-19 |
| C16 | Job scheduler | Cross-cutting | The timer: sends due reminders and generates follow-up requests | HU-02, HU-07 |
| C17 | Persistence | Infrastructure | Repository implementations (JPA/JDBC) per module | all |
| C18 | SSO adapter | Infrastructure | Implements `ISsoGateway` plus an SSO simulator | HU-20 |
| C19 | HCE / admission adapter | Infrastructure | Implements `IHceGateway` (FHIR/HL7) plus a simulator | HU-21 |
| C20 | RIS/PACS adapter | Infrastructure | Implements `IPacsGateway` (DICOM query and retrieve) plus a simulator. Images are not copied | HU-24 |
| C21 | Messaging adapter | Infrastructure | Implements `IMessageChannel` (email/push, a stub at first) | HU-02 |

## Interfaces

### Provided by the business modules

| Interface | Provided by | Used by | Main operations (draft) |
|---|---|---|---|
| `IAuthenticationService` | C3 | C2 | `loginWithSso()`, `currentUser()`, `logout()` |
| `IAuthorizationService` | C3 | C2, all modules | `hasPermission(user, action, resource)`, `assignRole(...)`, `removeRole(...)` |
| `IConfigurationService` | C4 | C8, C14 | `getRoomSchedule(room)`, `getAppointmentPolicy()`, `getPriorityLevels()`, `getReminderLeadTime()`, `update(parameter, value)` |
| `ICatalogueService` | C5 | C7, C8, C14 | `findTestType(id)`, `listActiveTestTypes()`, `isRequestable(id)`, `getGuides(testType)`, create/update/deactivate |
| `IPatientService` | C6 | C2, C7, C8 | `register(data)`, `update(id, data)`, `deactivate(id)`, `findById(id)`, `search(criteria)` |
| `IRequestService` | C7 | C2, C8, C9, C10, C16 | `create(...)`, `createFollowUpSeries(...)`, `suspendSeries(id)`, `find(filters)`, `changePriority(...)`, `markScheduled(id)`, `markPerformed(id)`, `markReported(id)`, `cancel(id)`, `generateDueFollowUps()`, `getFollowUpCalendar(patient)` |
| `ISchedulingService` | C8 | C2, C9, C12 | `findFreeSlots(testType, period)`, `book(requestId, slot)`, `confirm(id)`, `cancel(id)`, `reschedule(id, slot)`, `requestChange(...)`, `resolveChange(...)`, `getPatientAppointments(patient)`, `getDailyWorklist(...)`, `reassign(...)`, `getWaitingList()` |
| `IExecutionService` | C9 | C2, C10 | `registerExecution(appointmentId, data)`, `registerIncident(...)`, `getExecution(requestId)` |
| `IReportService` | C10 | C2 | `saveDraft(...)`, `sign(reportId)`, `getReport(id)`, `getVersions(id)`, `getPatientHistory(patient)` |
| `IImageService` | C11 | C10 | `openViewer(requestId)` → viewer URL, or a *PACS unavailable* result |
| `IFeedbackService` | C12 | C2 | `submitIncident(...)`, `getMyIncidents(patient)`, `submitSurvey(requestId, answers)` |
| `IMetricsService` | C13 | C2 | `physicianMetrics(...)`, `operationalReport(filters)`, `globalStatistics(filters)`, `export(report, format)` |
| `INotificationService` | C14 | C8, C10, C16 | `notify(...)`, `scheduleReminder(appointment)`, `cancelReminder(appointment)`, `sendDueReminders()`, `getInbox(patient)` |
| `IAuditService` | C15 | every module that reads clinical data | `record(user, action, resource)`, `query(filters)` — no update or delete |

### Required by the business layer (implemented by infrastructure)

| Interface | Implemented by | Used by |
|---|---|---|
| `I...Repository` (one per entity) | C17 | Each module, only its own repositories. C13 uses read-only query repositories |
| `ISsoGateway` | C18 + simulator | C3 |
| `IHceGateway` | C19 + simulator | C6 |
| `IPacsGateway` | C20 + simulator | C11 |
| `IMessageChannel` | C21 | C14 |

## Communication rules

| From → To | Mechanism |
|---|---|
| UI client → API | HTTP/JSON (REST) |
| API → modules | Direct Java calls through `I...Service` (dependency injection) |
| Module → module | Direct calls through the other module's interface — matches the «include» relations of the use cases |
| Job scheduler → modules | Periodic calls: `INotificationService.sendDueReminders()`, `IRequestService.generateDueFollowUps()` |
| Module → database | Through its own repositories (JPA/JDBC, SQL) |
| Adapters → external systems | SSO: OpenID Connect or SAML (to decide). HCE: FHIR/HL7. PACS: DICOM. Notifications: SMTP/push |

**Non-negotiable rules**

1. Presentation → Business → interfaces ← Infrastructure. No other direction.
2. No cycles between modules (C8 calls C7, C7 never calls C8).
3. Only C7 changes the request status; the others ask it: C8 `markScheduled`, C9 `markPerformed`, C10 `markReported`.
4. Permissions are checked on the server, not only in the UI (HU-18).
5. Every access to clinical data calls `IAuditService` (CU-38).
6. Integration failures are recorded and **never block the rest of the system** (CU-42): if the PACS is down, the physician can still write the report (HU-25).

## Request lifecycle (C7)

```
pending appointment → scheduled → performed → reported
any status before performed → cancelled
```

## Main flow, end to end

1. A user logs in with the SSO: UI → API → `IAuthenticationService` (C3) → `ISsoGateway`. The role comes from the corporate identity (HU-18).
2. Admissions registers a patient: `IPatientService` (C6) gets the data through `IHceGateway`. If the HCE fails, the failure is recorded and the data is entered manually.
3. A physician prescribes a test: `IRequestService.create` (C7) checks the patient (`IPatientService`) and the test rules (`ICatalogueService`). Status becomes *pending appointment*.
4. Admissions assigns an appointment:
   - `ISchedulingService.book` (C8) accepts only a compatible, non-overlapping slot (`ICatalogueService`, `IConfigurationService`);
   - calls `IRequestService.markScheduled`;
   - calls `INotificationService` (notification and reminder).
5. The patient confirms, cancels or requests a change (C8). A cancellation frees the slot and the waiting list proposes the most urgent compatible request (HU-15).
6. The job scheduler (C16) sends due reminders and generates follow-up requests.
7. The physician records the execution: `IExecutionService` (C9) → `IRequestService.markPerformed`.
8. The physician writes and signs the report: `IReportService` (C10) opens the images with `IImageService` (C11 → `IPacsGateway`); signing creates a new version that is never overwritten; then `markReported` and a notification (report available).
9. The patient consults the history and the report: `IReportService.getPatientHistory`, and every access is recorded with `IAuditService`.

## Architectural decisions proposed

| ID | Decision | Rationale |
|---|---|---|
| AD-01 | Layered modular monolith | Team size, timeline, single deployment |
| AD-02 | 13 modules by functional area, communicating only through interfaces | Cohesion, low coupling, one owner per module |
| AD-03 | Each external system behind a replaceable adapter with a simulator | Required by HU-20, HU-21, HU-24; testable without the real systems |
| AD-04 | Integration failures are recorded and never block the system | CU-42, HU-21, HU-24, HU-25 |
| AD-05 | Only C7 changes the request status | One source of truth for the lifecycle (HU-08) |
| AD-06 | One notification service with a decoupled channel | HU-02, reused by HU-01, 09, 13, 26 |
| AD-07 | Cross-cutting, append-only audit | HU-19, CU-38; GDPR on health data |
| AD-08 | One metrics engine for HU-11, HU-16 and HU-22 | Avoids repeating the same queries three times |
| AD-09 | Permissions checked on the server and in the UI | HU-18 |
| AD-10 | Images are never stored, only retrieved from the PACS | HU-24 (“without duplicating them”) |

## Component diagram source

Kept as Mermaid so it can be regenerated and imported into the documentation:

```mermaid
flowchart TB
    UI["C1 UI Client"] -->|REST HTTP/JSON| API["C2 API / Controllers"]
    API -.->|I...Service| BUS["C3-C13 Business modules"]
    BUS -.->|INotificationService| NOT["C14 Notifications"]
    BUS -.->|IAuditService| AUD["C15 Audit"]
    JOB["C16 Job Scheduler"] -.->|reminders / follow-ups| NOT
    JOB -.->|generateDueFollowUps| BUS
    BUS -.->|I...Repository| DBA["C17 Persistence"]
    AUTH["C3 Identity & Access"] -.->|ISsoGateway| SSOA["C18 SSO adapter"]
    PAT["C6 Patients"] -.->|IHceGateway| HCEA["C19 HCE adapter"]
    IMG["C11 Image access"] -.->|IPacsGateway| PACSA["C20 RIS/PACS adapter"]
    NOT -.->|IMessageChannel| MSGA["C21 Messaging adapter"]
    DBA --> DB[("Database")]
    SSOA --> SSO["Corporate SSO"]
    HCEA --> HCE["HCE / Admission"]
    PACSA --> PACS["RIS / PACS"]
    MSGA --> MAIL["Email / push"]
```

Dashed arrow = uses the named interface. Solid arrow = protocol. To keep the diagram readable, some secondary dependencies appear only in the component table (for example C14 also uses C4 and C5, C8 also uses C6, C10 also uses C9).
