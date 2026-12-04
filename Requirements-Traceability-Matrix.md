# Requirements Traceability Matrix

<div class="meta"><span class="pill">26 FR → 26 CU</span><span class="pill">Client + server part</span><span class="pill">Updated on every merge</span></div>

For each functional requirement, where it goes in every discipline: the assignment bullet it comes from, its use case and issue, the client and server sub-issues with their pull requests, the code and tests of each part, and the configuration that releases it. Read it from left to right to follow a requirement down to the code, or from right to left to know which requirement a class or a test comes from.

Conventions: HU-nn = FR-nn = CU-nn (D-23); every use case has a client part `CU-nn-C` and a server part `CU-nn-S`, each with its own sub-issue (D-24). The *Spec* abbreviations are explained in [02) Use Cases](02%29-Use-Cases#catalogue).

✅ Released · 🔄 In progress · ⏳ Not started

## How to update it

1. When the use case issue is created (template *Use case* in the code repository), write its number in *Issue* and the numbers of its two sub-issues.
2. When a sub-issue is merged, add `#sub-issue → #PR`, the main class and its test classes in the column of that part.
3. When the configuration of the iteration is tagged (`cfg-iter0N`), fill *Release* and set the status to ✅.
4. The pull request that merges a use case updates this page in the same change (checklist of the PR template).

## Matrix

### Iteration 1

| FR | Spec | Use case | It. | Server module | Issue | Client: sub-issue → PR | Server: sub-issue → PR | Client: screen and tests | Server: service and tests | Release | |
|---|---|---|---:|---|---|---|---|---|---|---|:---:|
| FR-17 | Sys·1 | CU-17 Configure system parameters | 1 | `radio-configuration` | [#23](https://github.com/celianunez/2026-ISO2-A1.04/issues/23) | CU-17-C: [#24](https://github.com/celianunez/2026-ISO2-A1.04/issues/24) → [#88](https://github.com/celianunez/2026-ISO2-A1.04/pull/88) (client and admin menu) | CU-17-S: [#25](https://github.com/celianunez/2026-ISO2-A1.04/issues/25) → [#53](https://github.com/celianunez/2026-ISO2-A1.04/pull/53) (versioned storage); [#87](https://github.com/celianunez/2026-ISO2-A1.04/pull/87) (merged) | `cu-17/index.html`, `cu-17/cu-17.js`, `js/menu.js`; `cu-17.test.mjs` | `SystemParameter`, `SystemParameterRepository`; `SystemParameterTest`, `SystemParameterRepositoryTest`; `ConfigurationService`, `ConfigurationController` plus `ConfigurationAuditIT` and `ConfigurationAuditFailureIT`; `ConfigurationControllerTest` and `ConfigurationServiceContractTest` ([#109](https://github.com/celianunez/2026-ISO2-A1.04/pull/109)) | CFG-01 `0.2.0` · [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) | ✅ |
| FR-18 | Sys·2 | CU-18 Manage roles and permissions | 1 | `radio-auth` | [#26](https://github.com/celianunez/2026-ISO2-A1.04/issues/26) | CU-18-C: [#27](https://github.com/celianunez/2026-ISO2-A1.04/issues/27) → [#50](https://github.com/celianunez/2026-ISO2-A1.04/pull/50), [#55](https://github.com/celianunez/2026-ISO2-A1.04/pull/55), [#56](https://github.com/celianunez/2026-ISO2-A1.04/pull/56) | CU-18-S: [#28](https://github.com/celianunez/2026-ISO2-A1.04/issues/28) → [#49](https://github.com/celianunez/2026-ISO2-A1.04/pull/49), [#51](https://github.com/celianunez/2026-ISO2-A1.04/pull/51) | `cu-18/index.html`, `cu-18/cu-18.js`; `cu-18.test.mjs` (6 passed), `StaticClientIT` | `AuthorizationService`, `UserRoleController`; `AuthorizationServiceTest`, `AuthorizationServiceContractTest`, `UserRoleControllerTest`, `LoginFlowIT` | CFG-01 `0.2.0` · [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) | ✅ |
| FR-19 | Sys·3 | CU-19 Audit activity and access to clinical data | 1 | `radio-audit` | [#29](https://github.com/celianunez/2026-ISO2-A1.04/issues/29) | CU-19-C: [#30](https://github.com/celianunez/2026-ISO2-A1.04/issues/30) → [#79](https://github.com/celianunez/2026-ISO2-A1.04/pull/79); diagrams [#80](https://github.com/celianunez/2026-ISO2-A1.04/pull/80) | CU-19-S: [#31](https://github.com/celianunez/2026-ISO2-A1.04/issues/31) → [#47](https://github.com/celianunez/2026-ISO2-A1.04/pull/47); action and whole-id patient filters in [#79](https://github.com/celianunez/2026-ISO2-A1.04/pull/79) | `cu-19/index.html`, `cu-19/cu-19.js`; `cu-19.test.mjs`, `StaticClientIT` | `AuditService`, `AuditController`, `AuditRepository`; `AuditServiceTest`, `AuditServiceContractTest`, `AuditControllerTest`, `AuditEntryTest`, `AppendOnlyTest` | CFG-01 `0.2.0` · [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) | ✅ |
| FR-20 | Sys·4 | CU-20 Log in with the corporate SSO | 1 | `radio-auth`, `radio-sso-adapter` | [#32](https://github.com/celianunez/2026-ISO2-A1.04/issues/32) | CU-20-C: [#33](https://github.com/celianunez/2026-ISO2-A1.04/issues/33) → [#59](https://github.com/celianunez/2026-ISO2-A1.04/pull/59); A1 with the SSO session in [#92](https://github.com/celianunez/2026-ISO2-A1.04/pull/92) | CU-20-S: [#34](https://github.com/celianunez/2026-ISO2-A1.04/issues/34) → [#52](https://github.com/celianunez/2026-ISO2-A1.04/pull/52); diagrams [#91](https://github.com/celianunez/2026-ISO2-A1.04/pull/91); failure modes [#119](https://github.com/celianunez/2026-ISO2-A1.04/issues/119), [#122](https://github.com/celianunez/2026-ISO2-A1.04/pull/122) | `index.html`, `js/login.js`, `app.html`, `js/app.js`, `js/api.js`; `api.test.mjs`, `cu-20.test.mjs` | `AuthenticationService`, `AuthController`, `SecurityConfig`, `SimulatedSsoGateway`; `AuthenticationServiceTest`, `AuthControllerTest`, `LoginFlowIT`, `LoginFlowUnavailableIT`, `LoginFlowTimeoutIT`, `LoginFlowErrorIT`, `SimulatedSsoGatewayTest`, `SimulatedSsoGatewayPropertyTest` | CFG-01 `0.2.0` · [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) | ✅ |
| FR-23 | Sys·1 | CU-23 Manage the catalogue of test types | 1 | `radio-catalogue` | [#35](https://github.com/celianunez/2026-ISO2-A1.04/issues/35) | CU-23-C: [#36](https://github.com/celianunez/2026-ISO2-A1.04/issues/36) → [#58](https://github.com/celianunez/2026-ISO2-A1.04/pull/58) | CU-23-S: [#37](https://github.com/celianunez/2026-ISO2-A1.04/issues/37) → [#48](https://github.com/celianunez/2026-ISO2-A1.04/pull/48) | `cu-23/index.html`, `cu-23/cu-23.js`; `cu-23.test.mjs`, `StaticClientIT` | `CatalogueService`, `CatalogueController`, `CatalogueSeedData`; `CatalogueServiceTest`, `CatalogueServiceContractTest`, `CatalogueControllerTest`, `CatalogueSeedDataTest` | CFG-01 `0.2.0` · [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) | ✅ |

### Iteration 2

| FR | Spec | Use case | It. | Server module | Issue | Client: sub-issue → PR | Server: sub-issue → PR | Client: screen and tests | Server: service and tests | Release | |
|---|---|---|---:|---|---|---|---|---|---|---|:---:|
| FR-06 | Ph·1 | CU-06 Prescribe a diagnostic test | 2 | `radio-request` | [#72](https://github.com/celianunez/2026-ISO2-A1.04/issues/72) | CU-06-C: [#73](https://github.com/celianunez/2026-ISO2-A1.04/issues/73) → [#124](https://github.com/celianunez/2026-ISO2-A1.04/pull/124) (merged) | CU-06-S: [#74](https://github.com/celianunez/2026-ISO2-A1.04/issues/74) → [#123](https://github.com/celianunez/2026-ISO2-A1.04/pull/123) (merged) | `cu-06/index.html`, `cu-06/cu-06.js`, `js/menu.js`; `cu-06.test.mjs` (C-01…C-10), `StaticClientIT` | `RequestService`, `RequestController`, `DiagnosticRequestRepository`; `RequestControllerTest`, `RequestReadAuditTest`, `RequestAuditRollbackTest`, `DiagnosticRequestTest`, `RequestServiceContractTest`, `RequestFlowIT` (46 tests) | CFG-02 `0.3.0-alpha.1` (planned) | 🔄 |
| FR-12 | Adm·1 | CU-12 Manage patient demographic data | 2 | `radio-patient` | [#69](https://github.com/celianunez/2026-ISO2-A1.04/issues/69) | CU-12-C: [#70](https://github.com/celianunez/2026-ISO2-A1.04/issues/70) → [#117](https://github.com/celianunez/2026-ISO2-A1.04/pull/117) | CU-12-S: [#71](https://github.com/celianunez/2026-ISO2-A1.04/issues/71) → [#114](https://github.com/celianunez/2026-ISO2-A1.04/pull/114) | `cu-12/index.html`, `cu-12/cu-12.js`, `js/menu.js`; `cu-12.test.mjs` (C-01…C-21), `StaticClientIT` ([CI](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/46722602707)) | `PatientService`, `PatientController`, `PatientRepository`; `PatientServiceTest`, `PatientControllerTest`, `PatientPersistenceTest`, `PatientHceUnavailableTest`, `PatientAuditRollbackTest` ([CI, 73 tests](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/46708629827)) | CFG-02 `0.3.0-alpha.1` (planned) | 🔄 |
| FR-21 | Sys·4 | CU-21 Integrate HCE and admission | 2 | `radio-hce-adapter` | [#66](https://github.com/celianunez/2026-ISO2-A1.04/issues/66) | CU-21-C: [#67](https://github.com/celianunez/2026-ISO2-A1.04/issues/67) → [#112](https://github.com/celianunez/2026-ISO2-A1.04/pull/112) | CU-21-S: [#68](https://github.com/celianunez/2026-ISO2-A1.04/issues/68) → [#112](https://github.com/celianunez/2026-ISO2-A1.04/pull/112); failure modes [#118](https://github.com/celianunez/2026-ISO2-A1.04/issues/118), [#121](https://github.com/celianunez/2026-ISO2-A1.04/pull/121) | `cu-21/index.html`, `cu-21/cu-21.js`; `cu-21.test.mjs` | `SimulatedHceGateway`, `HceStatusController`; `HceGatewayContractTest`, `SimulatedHceGatewayContractTest`, `SimulatedHceGatewayTest`, `HceStatusControllerTest`, `SimulatedHceGatewayPropertyTest`, `PatientHceUnavailableTest`, `PatientHceTimeoutTest`, `PatientHceErrorTest` | CFG-02 `0.3.0-alpha.1` (planned) | 🔄 |

### Iteration 3

| FR | Spec | Use case | It. | Server module | Issue | Client: sub-issue → PR | Server: sub-issue → PR | Client: screen and tests | Server: service and tests | Release | |
|---|---|---|---:|---|---|---|---|---|---|---|:---:|
| FR-01 | Pat·1 | CU-01 Manage my appointments | 3 | `radio-scheduling` | [#134](https://github.com/celianunez/2026-ISO2-A1.04/issues/134) | CU-01-C: [#135](https://github.com/celianunez/2026-ISO2-A1.04/issues/135) → [#145](https://github.com/celianunez/2026-ISO2-A1.04/pull/145) (merged) | CU-01-S: [#136](https://github.com/celianunez/2026-ISO2-A1.04/issues/136) → [#148](https://github.com/celianunez/2026-ISO2-A1.04/pull/148) (merged) | `cu-01/index.html`, `cu-01/cu-01.js`, `js/menu.js`; `cu-01.test.mjs` | `PatientAppointmentService`, `PatientAppointmentsController`, `AppointmentChangeRequest`; `PatientAppointmentsTest` | CFG-03 `0.4.0-alpha.2` (planned) | 🔄 |
| FR-02 | Pat·2 | CU-02 Receive notifications and reminders | 3 | `radio-notification`, `radio-jobs` | [#140](https://github.com/celianunez/2026-ISO2-A1.04/issues/140) | CU-02-C: [#141](https://github.com/celianunez/2026-ISO2-A1.04/issues/141) → [#150](https://github.com/celianunez/2026-ISO2-A1.04/pull/150) (in review) | CU-02-S: [#142](https://github.com/celianunez/2026-ISO2-A1.04/issues/142) → [#146](https://github.com/celianunez/2026-ISO2-A1.04/pull/146) (merged) | `cu-02/` *My notifications* (`cu-02.js`); `cu-02.test.mjs` (C1–C6) | `NotificationService`, `NotificationController`, `ReminderJob`, `JobsSchedulingConfig`; `NotificationServiceTest`, `NotificationServiceContractTest`, `NotificationControllerTest`, `ReminderJobTest`, `JobsSchedulingConfigTest`, `ReminderTest`, `ReminderTextTest`, `NotificationTest`, `EmailChannelStubTest` | CFG-03 `0.4.0-alpha.2` (planned) | 🔄 |
| FR-13 | Adm·2 | CU-13 Assign appointments in the agenda | 3 | `radio-scheduling` | [#131](https://github.com/celianunez/2026-ISO2-A1.04/issues/131) | CU-13-C [#132](https://github.com/celianunez/2026-ISO2-A1.04/issues/132) → [#152](https://github.com/celianunez/2026-ISO2-A1.04/pull/152) | CU-13-S [#133](https://github.com/celianunez/2026-ISO2-A1.04/issues/133) → [#147](https://github.com/celianunez/2026-ISO2-A1.04/pull/147), [#151](https://github.com/celianunez/2026-ISO2-A1.04/pull/151), [#156](https://github.com/celianunez/2026-ISO2-A1.04/pull/156) | `cu-13.test.mjs`, [CI #267](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/47230531652) | `SchedulingBookingIT`, `AppointmentRepositoryTest`, `SchedulingFacadeContractTest`, [CI #266](https://github.com/celianunez/2026-ISO2-A1.04/actions/runs/47228984311) | CFG-03 `0.4.0-alpha.2` (planned) | 🔄 |
| FR-26 | Adm·2 | CU-26 Reschedule and cancel appointments and resolve change requests | 3 | `radio-scheduling` | [#137](https://github.com/celianunez/2026-ISO2-A1.04/issues/137) | CU-26-C: [#138](https://github.com/celianunez/2026-ISO2-A1.04/issues/138) → [#154](https://github.com/celianunez/2026-ISO2-A1.04/pull/154) (in review) | CU-26-S: [#139](https://github.com/celianunez/2026-ISO2-A1.04/issues/139) → [#153](https://github.com/celianunez/2026-ISO2-A1.04/pull/153) (in review) | `cu-26/` *Agenda and change requests* (`cu-26.js`); `cu-26.test.mjs` (K1–K15) | `AdmissionsAppointmentService`, `AdmissionsAppointmentsController`, `AppointmentChangeRequest`, `Appointment.moveTo`, `BookingRules` (shared with CU-13); `AdmissionsAppointmentsTest` (S1–S11, W2–W4, I1, R1–R12) | CFG-03 `0.4.0-alpha.2` (planned) | 🔄 |

### Iteration 4

| FR | Spec | Use case | It. | Server module | Issue | Client: sub-issue → PR | Server: sub-issue → PR | Client: screen and tests | Server: service and tests | Release | |
|---|---|---|---:|---|---|---|---|---|---|---|:---:|
| FR-09 | Ph·4 | CU-09 Write, review and sign diagnostic reports | 4 | `radio-report` | – | CU-09-C: – | CU-09-S: – | – | – | CFG-04 `0.5.0` (planned) | ⏳ |
| FR-10 | Ph·5 | CU-10 Record the execution of the test and its incidents | 4 | `radio-execution` | – | CU-10-C: – | CU-10-S: – | – | – | CFG-04 `0.5.0` (planned) | ⏳ |
| FR-24 | Sys·4 | CU-24 Integrate RIS/PACS | 4 | `radio-pacs-adapter` | – | CU-24-C: – | CU-24-S: – | – | – | CFG-04 `0.5.0` (planned) | ⏳ |
| FR-25 | Ph·4 | CU-25 View DICOM images from the report | 4 | `radio-image` | – | CU-25-C: – | CU-25-S: – | – | – | CFG-04 `0.5.0` (planned) | ⏳ |

### Iteration 5

| FR | Spec | Use case | It. | Server module | Issue | Client: sub-issue → PR | Server: sub-issue → PR | Client: screen and tests | Server: service and tests | Release | |
|---|---|---|---:|---|---|---|---|---|---|---|:---:|
| FR-03 | Pat·3 | CU-03 Consult my test history | 5 | `radio-report` | – | CU-03-C: – | CU-03-S: – | – | – | CFG-05 `0.6.0` (planned) | ⏳ |
| FR-07 | Ph·2 | CU-07 Order periodic follow-up tests | 5 | `radio-request`, `radio-jobs` | – | CU-07-C: – | CU-07-S: – | – | – | CFG-05 `0.6.0` (planned) | ⏳ |
| FR-08 | Ph·3 | CU-08 Track my requests and consult the agendas | 5 | `radio-request`, `radio-scheduling` | – | CU-08-C: – | CU-08-S: – | – | – | CFG-05 `0.6.0` (planned) | ⏳ |
| FR-14 | Adm·3 | CU-14 Manage daily worklists | 5 | `radio-scheduling` | – | CU-14-C: – | CU-14-S: – | – | – | CFG-05 `0.6.0` (planned) | ⏳ |
| FR-15 | Adm·4 | CU-15 Manage waiting lists and priorities | 5 | `radio-scheduling`, `radio-request` | – | CU-15-C: – | CU-15-S: – | – | – | CFG-05 `0.6.0` (planned) | ⏳ |

### Iteration 6

| FR | Spec | Use case | It. | Server module | Issue | Client: sub-issue → PR | Server: sub-issue → PR | Client: screen and tests | Server: service and tests | Release | |
|---|---|---|---:|---|---|---|---|---|---|---|:---:|
| FR-04 | Pat·4 | CU-04 Submit incidents and satisfaction surveys | 6 | `radio-feedback` | – | CU-04-C: – | CU-04-S: – | – | – | CFG-06 `0.7.0-beta.1` (planned) | ⏳ |
| FR-05 | Pat·5 | CU-05 Consult clinical guides and follow-up calendar | 6 | `radio-catalogue`, `radio-request` | – | CU-05-C: – | CU-05-S: – | – | – | CFG-06 `0.7.0-beta.1` (planned) | ⏳ |
| FR-11 | Ph·6 | CU-11 Consult operational metrics of my requests | 6 | `radio-metrics` | – | CU-11-C: – | CU-11-S: – | – | – | CFG-06 `0.7.0-beta.1` (planned) | ⏳ |
| FR-16 | Adm·5 | CU-16 Generate operational reports | 6 | `radio-metrics` | – | CU-16-C: – | CU-16-S: – | – | – | CFG-06 `0.7.0-beta.1` (planned) | ⏳ |
| FR-22 | Sys·5 | CU-22 Consult global statistics and usage reports | 6 | `radio-metrics` | – | CU-22-C: – | CU-22-S: – | – | – | CFG-06 `0.7.0-beta.1` (planned) | ⏳ |

Iteration 7 (Transition) has no new use case: it integrates, tests and packages the release `1.0.0`.

## Related pages

- [01) Requirements](01%29-Requirements) — the stories and their origin in the assignment.
- [02) Use Cases](02%29-Use-Cases) — catalogue, flows, client and server parts.
- [07) Iterations](07%29-Iterations) — which iteration realises each use case.
- [Configurations and Releases](Configurations-and-Releases) — the configuration of each iteration.
