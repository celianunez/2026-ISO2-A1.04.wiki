# Module Structure and Coding Conventions

<div class="meta"><span class="pill">Maven multi-module</span><span class="pill">JDK 17</span><span class="pill">17 modules + radio-app</span><span class="pill">Draft v0.2</span></div>

> Sources: `Project Structure 1.1.pdf` (branch `Project-Structure`), [Architecture](Architecture)
> (proposal v0.3) and `DECISIONS.md` D-02, D-03, D-13, D-14, D-19, D-20. The earlier draft of this
> page (7 modules, a central `radio-api` module and packages `api/domain/internal/app`) is replaced:
> the team proposal is **one Maven module per component, each with its own `api` package**.

## Repository layout

```
2026-ISO2-A1.04/                    repository root
├── pom.xml                         parent POM sescam-parent (packaging: pom)
├── DECISIONS.md CHANGELOG.md README.md CONTRIBUTING.md   changed only through a PR
├── AGENTS.md CONTEXT.md PLAN.md    planned: created when the AI agent is first used (Iteration 1)
├── docs/plans/  docs/workflow/  docs/architecture/
├── .github/workflows/ci.yml        mvn -B verify on every pull request
├── .gitignore
├── module-a/  module-b/            configuration test of Iteration 0, replaced in Iteration 1
├── radio-auth/  radio-configuration/  radio-catalogue/  radio-patient/  radio-request/
├── radio-scheduling/  radio-execution/  radio-report/  radio-image/  radio-feedback/
├── radio-metrics/  radio-notification/  radio-audit/  radio-jobs/
├── radio-sso-adapter/  radio-hce-adapter/  radio-pacs-adapter/
└── radio-app/                      composition root and UI, from Iteration 1 (D-19)
```

A module is created by the iteration that needs it (map in
[Configurations and Releases](Configurations-and-Releases)): *empty folders are not progress.*
Every module repeats the same shape:

```
├── pom.xml                         parent = sescam-parent, no versions here
└── src/
    ├── main/java/es/uclm/sescam/<component>/   api/  domain/  application/  infrastructure/
    ├── test/java/...               tests mirror the main packages
    └── test/resources/             fixtures with fictitious data
```

There is **one `CHANGELOG.md`** at the root, with the entries grouped by module, and one version for
the whole repository (D-15).

## Module list (D-13)

| Module | Component | Stories | Created in |
|---|---|---|---|
| `radio-auth` | Identity and access; configures Spring Security | HU-18, HU-20 | Iteration 1 |
| `radio-sso-adapter` | SSO adapter + simulator | HU-20 | Iteration 1 |
| `radio-audit` | Audit, append-only | HU-19 | Iteration 1 |
| `radio-configuration` | System parameters | HU-17 | Iteration 1 |
| `radio-catalogue` | Test catalogue and clinical guides | HU-23, HU-05 | Iteration 1 |
| `radio-app` | `@SpringBootApplication`, profiles, UI pages; depends on all modules | – | Iteration 1 |
| `radio-hce-adapter` | HCE / admission adapter (FHIR/HL7) + simulator | HU-21 | Iteration 2 |
| `radio-patient` | Patients | HU-12, HU-21 | Iteration 2 |
| `radio-request` | Diagnostic requests; owns the request status | HU-06, HU-07, HU-08, HU-05, HU-15 | Iteration 2 |
| `radio-scheduling` | Agenda, booking, worklists, waiting list | HU-13, HU-01, HU-26, HU-14, HU-15, HU-08 | Iteration 3 |
| `radio-notification` | Notifications, reminders, email/push channel | HU-02 | Iteration 3 |
| `radio-jobs` | Job scheduler (the timer) | HU-02, HU-07 | Iteration 3 |
| `radio-execution` | Exam execution | HU-10 | Iteration 4 |
| `radio-report` | Diagnostic reports and patient history | HU-09, HU-03 | Iteration 4 |
| `radio-image` | Image access (DICOM viewer) | HU-25, HU-24 | Iteration 4 |
| `radio-pacs-adapter` | RIS/PACS adapter (DICOM) + simulator | HU-24 | Iteration 4 |
| `radio-feedback` | Incidents and surveys | HU-04 | Iteration 6 |
| `radio-metrics` | Metrics and statistics (one engine) | HU-11, HU-16, HU-22 | Iteration 6 |

Open point P-09: a technical `radio-common` module for a few shared value objects (`UserRef`,
`DomainException`), still to be decided at the meeting.

## Packages inside a module (D-20)

| Package | What goes there | Rule |
|---|---|---|
| `es.uclm.sescam.<component>.api` | Public interfaces (`I...Service`, `I...Gateway`), immutable DTOs, REST controllers (or a separate `web` package, P-10) | The only package another module may use (D-03) |
| `es.uclm.sescam.<component>.domain` | Domain model and business rules | Never used from another module |
| `es.uclm.sescam.<component>.application` | Implementation of the use cases of the module | Never used from another module |
| `es.uclm.sescam.<component>.infrastructure` | Repositories (JPA), adapters, framework glue | Never used from another module |
| `src/test/java` | Unit, acceptance, contract and fault-injection tests | Mirror the main tree |

In the configuration test, `module-a` uses `internal` for what will be `domain` + `application` +
`infrastructure`.

## Iteration 0 scope

- Parent POM with the module list, Java 17, UTF-8, JUnit 5, Surefire, JaCoCo and the enforcer.
- `module-a` and `module-b` as the configuration test: one interface in `api`, one implementation,
  one consumer that uses only the interface, their tests and `ArchitectureTest`.
- `ci.yml`, `DECISIONS.md`, `CHANGELOG.md` and the wiki index.
- The `radio-*` modules are only planned: each one is created by the iteration that needs it.

## Decided: one `api` package per module (D-03)

| Option | Good | Bad |
|---|---|---|
| A · One central `radio-api` module | Simple dependency graph; one place with every contract | Can become a dumping ground; every change rebuilds all modules |
| **B · Each module has its own `api` package** ✅ | Ownership follows the module; no artificial shared kernel | Denser graph; the parent must pin the versions |

Option B is the team proposal (D-02, D-03), because the assignment asks for one submodule per
component. It is enforced by the build (D-14, see below).

## Naming

- Classes `PascalCase`, methods `camelCase`, booleans starting with `is` / `has` / `can`, constants `UPPER_SNAKE_CASE`.
- No abbreviations (`appt` → `appointment`), no numbers in names (`Service2`), no shorthands (`mName`).
- Packages lowercase and singular.
- Interfaces keep the `I` prefix (`IPatientService`, `IPacsGateway`), as in the architecture proposal and in Visual Paradigm (P-11, to be confirmed by the team, because renaming later touches every file).
- One class, one job. No wildcard imports, no unused imports, no commented-out code.

## Formatting

- 4 spaces, no tabs; max 120 columns; K&R braces; final newline in every file.
- UTF-8 everywhere and LF endings through `.gitattributes`, so Windows, macOS and Linux produce the same diff.
- The Eclipse formatter profile lives in the repository; formatting is not a review topic.

## Comments and documentation

- Every public type in an `api` package needs a Javadoc sentence saying what it is for, plus `@param` / `@return` when it is not obvious.
- Internal code needs no boilerplate.
- Comments say *why*, not *what*. English everywhere. A `TODO` needs an issue number: `// TODO(#42)`.

## Design rules

- Modules talk only through `api`. Never import another module's `domain`, `application` or `infrastructure` package (checked by `ArchitectureTest`).
- Shared data classes are immutable (records): no public fields, no setters.
- Do not return `null`: use `Optional<T>`. `null` only for a missing optional parameter.
- Domain exceptions are unchecked. Never swallow an exception, never `printStackTrace()` — use the logger.
- No static mutable state; no business logic in DTOs or UI classes.

## Dependencies

- Versions live only in the parent `dependencyManagement`; modules declare `groupId`, `artifactId` and `scope`.
- No new dependency or tool without a line in `DECISIONS.md`.
- Released versions from Maven Central only. All our modules share the version of the parent (D-15), so they cannot drift.

## Tests

- JUnit 5. Unit tests `<Class>Test`, integration tests `<Class>IT`, in the same package as the class under test.
- One behaviour per test, named after it (`rejectsBookingOutsideOpeningHours`), written Arrange–Act–Assert.
- Fictitious data only. `mvn -B verify` must be green locally and in CI before review.

## Rules the build enforces (D-14)

Two cheap rules turn this document into a build failure, and both run inside `mvn -B verify`:

1. `maven-enforcer` in the parent: Java ≥ 17 and Maven ≥ 3.8.
2. `ArchitectureTest` (ArchUnit): a class of one module may use another module **only through its
   `api` package**, and there are **no cycles** between modules (D-05). It lives in `module-b` during
   Iteration 0 and moves to `radio-app` in Iteration 1, because `radio-app` sees every module.

The JaCoCo `check` adds a third gate: coverage of domain and application code at or above the
threshold of the current release ([08) Quality Report](08%29-Quality-Report)). Checkstyle and SpotBugs
can wait: the specification asks us to avoid overengineering.
