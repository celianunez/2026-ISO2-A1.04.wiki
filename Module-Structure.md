# Module Structure and Coding Conventions

<div class="meta"><span class="pill">Maven multi-module</span><span class="pill">JDK 17 (to confirm)</span><span class="pill">Draft v0.1</span></div>

> Source: `Project Structure.pdf`. Two proposals coexist: this one, with **one Maven submodule per component**, and the architecture proposal, which starts as a **single Maven module with one package per component**. Both are allowed; the team must choose and record it in `DECISIONS.md`. See [Risks and Open Questions](Risks-and-Open-Questions).

## Repository layout

```
radio-sescam/                       repository root
├── pom.xml                         parent POM (packaging: pom)
├── mvnw, mvnw.cmd, .mvn/           Maven Wrapper: same build on every machine
├── AGENTS.md CONTEXT.md PLAN.md DECISIONS.md README.md   changed only through a PR
├── .github/workflows/ci.yml        mvn -B verify on every pull request
├── .gitattributes, .gitignore      LF endings; Java, Maven, Eclipse, VS Code
├── radio-api/                      interfaces and shared data classes
├── radio-patients/                 patients, users, roles, access
├── radio-catalogue/                exam types, physician orders, follow-up protocols
├── radio-scheduling/               slots, bookings, waiting lists, worklists
├── radio-reports/                  reports, incidents, surveys
├── radio-integration/              SSO, EHR, RIS/PACS (simulated), notifications
└── radio-app/                      composition root and user interface (last iteration)
```

Every module repeats the same shape:

```
├── pom.xml                         parent = radio-sescam, no versions here
├── CHANGELOG.md                    history of this component
└── src/
    ├── main/java/es/uclm/sescam/<module>/   api/  domain/  internal/  app/
    ├── test/java/...               tests mirror the main packages
    └── test/resources/             fixtures with fictitious data
```

## Module list (proposal)

| Module | Groups | Target iteration |
|---|---|---|
| `radio-api` | Interfaces and shared data classes. The only package other modules may import | Iteration 0 |
| `radio-patients` | Patients, users, roles (patient, physician, admin) and permissions | 0–1 |
| `radio-catalogue` | Exam types (modality, room, duration, preparation, priority), orders, follow-up protocols | 1–2 |
| `radio-scheduling` | Slots, booking, rescheduling, waiting lists, worklists, occupancy metrics | 2–3 |
| `radio-reports` | Reports and their review, incidents, surveys, follow-up reminders | 3–4 |
| `radio-integration` | Simulated adapters for SSO, EHR and RIS/PACS, plus notifications | 4–5 |
| `radio-app` | Wires the modules and shows the client (web and/or desktop, open question) | Transition |

## Packages inside a module

| Package | What goes there | Rule |
|---|---|---|
| `es.uclm.sescam.<module>.api` | Public interfaces and immutable data classes | The only package another module may import |
| `es.uclm.sescam.<module>.domain` | Internal domain model and business rules | Never imported from another module |
| `es.uclm.sescam.<module>.internal` | Implementations, persistence, framework glue | Never imported from another module |
| `src/test/java` | Unit and integration tests | Mirror the main tree |

## Iteration 0 scope

- Parent POM with the module list, Java 17, UTF-8, JUnit 5 and Surefire in the parent, plus the Maven Wrapper.
- `radio-api` and **one small module that delivers one use case end to end, with its test**.
- `ci.yml`, `AGENTS.md`, `CONTEXT.md`, `PLAN.md`, `DECISIONS.md` and the wiki index.
- The rest of the module list is only planned: a module is created when an iteration needs it. *Empty folders are not progress.*

## Open choice: central `radio-api` or `api` per module

| Option | Good | Bad |
|---|---|---|
| A · One central `radio-api` module | Simple dependency graph; one place with every contract | Can become a dumping ground; every change rebuilds all modules |
| B · Each module has its own `api` package | Ownership follows the module; no artificial shared kernel | Denser graph; the parent must pin the versions |

Both are allowed by the specification. This is an architectural decision: it belongs to the team meeting, and the choice and its reason go to `DECISIONS.md`.

## Naming

- Classes `PascalCase`, methods `camelCase`, booleans starting with `is` / `has` / `can`, constants `UPPER_SNAKE_CASE`.
- No abbreviations (`appt` → `appointment`), no numbers in names (`Service2`), no shorthands (`mName`).
- Packages lowercase and singular.
- No `I` prefix on interfaces *for now* (Visual Paradigm uses `IFoo`); to be confirmed by the team, because renaming later touches every file.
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

- Modules talk only through `api`. Never import another module's `domain` or `internal` package.
- Shared data classes are immutable (records): no public fields, no setters.
- Do not return `null`: use `Optional<T>`. `null` only for a missing optional parameter.
- Domain exceptions are unchecked. Never swallow an exception, never `printStackTrace()` — use the logger.
- No static mutable state; no business logic in DTOs or UI classes.

## Dependencies

- Versions live only in the parent `dependencyManagement`; modules declare `groupId`, `artifactId` and `scope`.
- No new dependency or tool without a line in `DECISIONS.md`.
- Released versions from Maven Central only. The parent pins our own modules so they cannot drift.

## Tests

- JUnit 5. Unit tests `<Class>Test`, integration tests `<Class>IT`, in the same package as the class under test.
- One behaviour per test, named after it (`rejectsBookingOutsideOpeningHours`), written Arrange–Act–Assert.
- Fictitious data only. `mvn -B verify` must be green locally and in CI before review.

## Rules the build should enforce (needs a team decision)

Two cheap rules turn this document into a build failure:

1. `maven-enforcer` in the parent: agreed Java version, no undeclared dependencies.
2. An **ArchUnit** test that fails when a module imports another module's `internal` package.

Checkstyle and SpotBugs can wait: the specification asks us to avoid overengineering.
