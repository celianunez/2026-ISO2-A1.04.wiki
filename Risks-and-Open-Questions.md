# Risks and Open Questions

<div class="meta"><span class="pill">6 risks</span><span class="pill">24 open questions</span><span class="pill">Decisions pending</span></div>

Nothing on this page is a decision: it is the list of things that can go wrong and things the team must still agree on. Every resolution is recorded in `DECISIONS.md` **before** the code that depends on it is written.

## Risks and how we deal with them

| Risk | Impact | Mitigation |
|---|---|---|
| The repository has 3 branches nobody recognises and no Maven project yet | High | The coordinator audits the branches before enabling protection; keep only `main` and `develop`; push the skeleton as the single allowed first push |
| Branch protection or required checks are not available on this repository | High | Test and record it in the wiki during Iteration 0; otherwise the fallback is a review policy only, which is weaker evidence for 15 December |
| It builds on my machine but not in CI (6 machines, 6 setups) | High | Maven Wrapper + Temurin 17 in `ci.yml`, and “clone and run `mvn -B verify`” as the team entry checklist |
| Modules drift apart and break the final integration | High | One version for the whole repository (D-15), every PR to `develop` builds all modules, and `ArchitectureTest` fails on boundary violations or cycles (D-14), so drift shows up in week one |
| The *1 requirement : 1 use case : 1 iteration* rule is read literally and everything lands in one big integration at the end | High | Each iteration delivers a small tested slice; nothing waits for the last iteration |
| Only one person can protect branches, merge and release | Medium | Give a second member administrator rights and write the release rehearsal in the wiki |
| Dates compress towards 13 November and 15 December because the domain is new | Medium | Iteration 0 is only the skeleton; when a date slips, a post-mortem and re-plan are recorded, as the specification asks |

## Open questions for the team

| # | Question | Why it matters |
|---|---|---|
| T1 | Does everyone have JDK 17 and Maven working, or do we standardise on `./mvnw` only? | Entry requirement for the configuration test |
| T2 | Which technology for the interface and the database? | Needed before Iteration 1, not for Iteration 0 |
| T3 | Which OpenCode model do we all use, and who writes the shared `AGENTS.md`? | Different rules produce different code styles |
| T4 | ~~Central `radio-api` or one `api` package per module?~~ **Proposed: one `api` package per module (D-03)**, to confirm at the meeting | It changes every POM, so decide before pushing the skeleton |
| T5 | Who owns the parent POM, and who is the second repository administrator? | One administrator is a merge bottleneck and a single point of failure |
| T6 | ~~Do we add the build rules (enforcer, ArchUnit) now, and what coverage do we require?~~ **Proposed: yes, already in the build (D-14); coverage grows per release (D-17, [08) Quality Report](08%29-Quality-Report))**, to confirm at the meeting | The Definition of Done needs a measurable number |
| T7 | How do we split the theory report (13 November) among the six? | It is graded separately from the lab work |

## Open questions for the professor

| # | Question | Context |
|---|---|---|
| P1 | One tag per module (`radio-scheduling-1.3.0`) or a single global tag? Our proposal: a single global version and tag, plus `cfg-iter0N` and the configuration map that lists the modules of each configuration (D-15) | `v1.3.0` alone does not say which module it is; the configuration map answers that |
| P2 | Is *1 use case = 1 iteration* strict for Block 1, or can an iteration group a few small use cases? | Taken literally, the 1:1 rule becomes a pseudo-waterfall, as the specification itself warns. Current answer: 1 FR = 1 CU (D-23), and each iteration groups several use cases, each realised in only one iteration (D-21) |
| P3 | Are PlantUML diagrams imported into Visual Paradigm enough, or is the `.vpp` file required? | The specification asks for both |
| P4 | Will branch protection, required checks, Actions minutes and the wiki work on the public repository? | The whole workflow depends on them |

## Architecture questions

| # | Question | Recommendation |
|---|---|---|
| Q1 | Which is the source of truth for patient data: our system (HU-12) or HCE/admission (HU-21)? | HCE/admission when the patient exists there; our system keeps a local copy plus the data the HCE does not have |
| Q2 | Which SSO protocol (HU-20)? | OpenID Connect: simpler and easy to simulate |
| Q3 | Where is the boundary between HU-17 (configuration), HU-23 (catalogue) and HU-15 (priorities)? | Catalogue = attributes per test type. Configuration = global parameters (schedules, policies, priority levels). The waiting list only uses priority levels from configuration |
| Q4 | Web app or desktop app? | Web: HU-25 asks for a *web* DICOM viewer and HU-02 for push notifications |
| Q5 | Spring Boot or plain Java? | Spring Boot (dependency injection, JPA, security, scheduled jobs) |
| Q6 | Which database? | H2 for development and tests; PostgreSQL or MySQL for the demo |
| Q7 | Direct calls between modules, or events? | Direct calls for now (simpler, matches the «include» relations); events only if cycles appear |
| Q8 | Single Maven module or multi-module? | Single module with one package per component; split later if needed |
| Q9 | Are there only four roles? In the stories, the physician also records the execution (HU-10) | Keep the four roles of HU-18 |
| Q10 | Notification channels: email, push, or only the in-app inbox? | In-app inbox and an email stub first; push later |

## Pending domain decisions

| # | Decision | Blocked stories | Resolution |
|---|---|---|---|
| D1 | Source of truth for patient data | HU-12, HU-21 | ✅ [D-27](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md) (P-01): HCE / admission when the patient exists there |
| D2 | SSO protocol | HU-20 | ✅ [D-27](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md) (P-02): simulated OpenID Connect |
| D3 | Minimum cancellation lead time (if any) | HU-01, HU-17, HU-26 | ✅ [D-32](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md): until 24 h before the appointment (parameter of CU-17) |
| D4 | UI technology and database | everything from Iteration 1 | ✅ [D-27](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md) (P-04, P-05): static HTML/JS in `radio-app`, H2 |
| D5 | Whether a signed report can be amended (and how it is versioned) | HU-09 | Open (iteration 4) |
| D6 | Retention period of audit records | HU-19 | ✅ [D-39](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md): every entry is kept, at least 5 years (Ley 41/2002); the application has no purge (D-10) |

## How a decision is recorded

`DECISIONS.md` gets one entry per decision, appended through a pull request. Since 28/11/2026 the team holds no meetings ([D-35](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md)): a decision is accepted when its pull request is merged, and design decisions are taken by the coordinator. Example of the format:

```markdown
## AD-05 · Only `radio-request` changes the request status

- **Date:** 2026-11-03
- **Status:** accepted
- **Context:** HU-08 requires a single lifecycle for a request; four modules could change it.
- **Decision:** the request status is owned by the request module (`radio-request`, C5 in proposal v0.3; D-07). Other modules call
  markScheduled / markPerformed / markReported / cancel.
- **Consequences:** `radio-scheduling`, `radio-execution` and `radio-report` lose the ability to write the status directly; a call
  can fail, so callers must handle the error.
- **Alternatives considered:** events; each module writing its own status (rejected: divergence).
```
