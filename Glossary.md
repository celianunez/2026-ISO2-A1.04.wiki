# Glossary

<div class="meta"><span class="pill">Domain</span><span class="pill">Course vocabulary</span><span class="pill">Acronyms</span></div>

## Course and process

| Term | Meaning |
|---|---|
| **Unified Process (UP)** | Iterative, incremental, use-case driven and architecture-centric development process used in the course |
| **Inception / Elaboration / Construction / Transition** | The four UP phases; each iteration belongs to one of them |
| **Iteration 0** | The inception iteration that builds the skeleton, CI and workflow — no business features |
| **HU** | *Historia de usuario* / user story: a requirement written from a role's point of view |
| **CU** | *Caso de uso* / use case: a sequence of interactions that delivers a goal for an actor. One per FR with the same number: HU-nn = FR-nn = CU-nn (D-23) |
| **CU-nn-C / CU-nn-S** | Client part (screen and call to the server) and server part (business rules, persistence, audit) of a use case; each has its own sub-issue and tests (D-24) |
| **Flow** | One path of a use case: the main flow, an alternative flow or an exception. The smaller actions of a story (confirm, cancel…) are flows, not separate use cases |
| **Spec (Pat·n, Ph·n, Adm·n, Sys·n)** | Bullet *n* of the assignment for patients, physicians, admissions or system administrators, the origin of each FR |
| **RF** | *Requisito funcional* / functional requirement; one per user story |
| **SP** | Story points: relative size used for estimation |
| **Block** | Suggested build order (1 cross-cutting base, 2 booking core, 3 execution and reports, 4 exploitation) |
| **DoD** | Definition of Done: the checklist a task must satisfy before it is considered finished |
| **«include» / «extend»** | UML relations between use cases: mandatory included behaviour / optional extension |
| **Radit** | The disciplines of the course: Requirements, Architecture, Design, Implementation, Testing |
| **SemVer** | Semantic Versioning (`MAJOR.MINOR.PATCH`) |

## Workflow

| Term | Meaning |
|---|---|
| **Git Flow** | Branching model with `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` |
| **Conventional Commits** | Commit format `type(scope): summary` |
| **Kanban board** | GitHub Projects board with Backlog, Ready, In progress, In review, Done |
| **Squash merge** | Merging a PR as a single commit to keep the history readable |
| **Milestone** | GitHub grouping of issues for a planned release |
| **Decision record (AD)** | Entry in `DECISIONS.md` with context, decision, consequences and alternatives |
| **AGENTS.md / CONTEXT.md / PLAN.md** | Persistent agent rules, requirement-to-module mapping and current iteration scope |

## Health domain

| Term | Meaning |
|---|---|
| **SESCAM** | *Servicio de Salud de Castilla-La Mancha*, the regional health service |
| **Radiodiagnostics** | Medical specialty that obtains images of the body for diagnosis (X-ray, CT, MRI, ultrasound, mammography) |
| **HCE** | *Historia Clínica Electrónica* / electronic health record |
| **RIS** | *Radiology Information System*: manages requests, scheduling and reports of the radiology service |
| **PACS** | *Picture Archiving and Communication System*: stores and serves medical images |
| **DICOM** | Standard for storing, transmitting and viewing medical images |
| **FHIR** | *Fast Healthcare Interoperability Resources*: modern HL7 standard for exchanging health data over REST |
| **HL7** | Family of standards for exchanging clinical messages between systems |
| **SSO** | *Single Sign-On*: one corporate login for every application |
| **Modality** | The imaging technique/equipment of a test (RX, US, MG, CT, MR) |
| **Contrast** | Substance administered to improve image visibility; it requires information and often consent |
| **Informed consent** | The patient's documented authorisation before a test with risk or contrast |
| **Waiting list** | Requests pending booking, ordered by priority and seniority |
| **Worklist** | The list of appointments of the day, by room, equipment and professional |
| **Follow-up series** | A test repeated on a recurrence schedule for a chronic condition |
| **Logical deactivation** | Marking a record as inactive instead of deleting it, to keep the history |
| **Append-only audit** | A log that only grows: records cannot be edited or deleted |

## Roles

| Role | Spanish | Main actions |
|---|---|---|
| Patient | Paciente | Own appointments, history, guides, incidents, surveys |
| Physician | Médico | Prescribe, record execution, write and sign reports, own metrics |
| Admissions staff | Personal de Admisiones | Register patients, book/reschedule, worklists, waiting list, reports |
| System administrator | Administrador del sistema | Configuration, roles, catalogue, audit, global statistics |

## Quality model

| Term | Meaning |
|---|---|
| **ISO/IEC 25010** | Product quality model with eight characteristics, e.g. functional suitability, security, maintainability |
| **Functional suitability** | Correctness and completeness of the implemented functions |
| **Maintainability** | Ease of modifying, testing and understanding the system (modularity, testability) |
| **Reliability** | Ability to keep operating correctly when something fails (fault tolerance, recoverability) |
| **Compatibility** | Ability to exchange information with other systems (interoperability) |
| **Coverage** | Percentage of code executed by the tests; JaCoCo measures it |
| **Surefire** | Maven plugin that runs the unit tests |
| **ArchUnit** | Library that asserts architecture rules (e.g. no imports across module internals) |
