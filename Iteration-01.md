# Iteration 1 Page

**Elaboration** · **25/11/2026 → 28/11/2026** (re-planned, D-25; foundation 24–25/11) · **closed 30/11/2026** with [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) · planned in v1.0: W45 · Block 1 — Cross-cutting base

**Configuration:** CFG-01 · `0.2.0` · internal — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

Block 1 builds what every other story needs: roles and permissions, SSO login, the audit log, the system parameters and the catalogue of test types.

- **HU-18: Manage roles and permissions**  
  **As an** administrator, **I want** to assign roles and permissions to users, **so that** I control who accesses each function and data set.

- **HU-20: Corporate SSO login**  
  **As an** administrator, **I want** to integrate the corporate single sign-on, **so that** users log in with their hospital credentials.

- **HU-19: Audit activity and access to clinical data**  
  **As an** administrator, **I want** to consult who accessed which clinical data and when, **so that** I comply with data protection regulations.

- **HU-17: Configure system parameters**  
  **As an** administrator, **I want** to configure protocols, schedules, booking policies and priorities, **so that** the system adapts to the service without touching code.

- **HU-23: Manage the catalogue of test types**  
  **As an** administrator, **I want** to maintain the catalogue of tests with their attributes, **so that** physicians and admissions work with correct information.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

**Use case diagram** (click to open at full size):

<a href="diagrams/iter01/iter01-use-cases.png"><img src="diagrams/iter01/iter01-use-cases.png" alt="Iteration 1 - use case diagram" width="700"/></a>

Source: [`iter01-use-cases.puml`](diagrams/iter01/iter01-use-cases.puml) · Visual Paradigm import: [`iter01-use-cases.xmi`](diagrams/iter01/iter01-use-cases.xmi) · [how to regenerate and import](diagrams/iter01/README.md)

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-18 | Sys·2 | CU-18 ([#26](https://github.com/celianunez/2026-ISO2-A1.04/issues/26)) Manage roles and permissions | CU-18-C [#27](https://github.com/celianunez/2026-ISO2-A1.04/issues/27) | CU-18-S [#28](https://github.com/celianunez/2026-ISO2-A1.04/issues/28) | 1 | 1 |
| FR-20 | Sys·4 | CU-20 ([#32](https://github.com/celianunez/2026-ISO2-A1.04/issues/32)) Log in with the corporate SSO | CU-20-C [#33](https://github.com/celianunez/2026-ISO2-A1.04/issues/33) | CU-20-S [#34](https://github.com/celianunez/2026-ISO2-A1.04/issues/34) | 1 | 1 |
| FR-19 | Sys·3 | CU-19 ([#29](https://github.com/celianunez/2026-ISO2-A1.04/issues/29)) Audit activity and access to clinical data | CU-19-C [#30](https://github.com/celianunez/2026-ISO2-A1.04/issues/30) | CU-19-S [#31](https://github.com/celianunez/2026-ISO2-A1.04/issues/31) | 1 | 1 |
| FR-17 | Sys·1 | CU-17 ([#23](https://github.com/celianunez/2026-ISO2-A1.04/issues/23)) Configure system parameters | CU-17-C [#24](https://github.com/celianunez/2026-ISO2-A1.04/issues/24) | CU-17-S [#25](https://github.com/celianunez/2026-ISO2-A1.04/issues/25) | 1 | 1 |
| FR-23 | Sys·1 | CU-23 ([#35](https://github.com/celianunez/2026-ISO2-A1.04/issues/35)) Manage the catalogue of test types | CU-23-C [#36](https://github.com/celianunez/2026-ISO2-A1.04/issues/36) | CU-23-S [#37](https://github.com/celianunez/2026-ISO2-A1.04/issues/37) | 1 | 1 |

One use case per functional requirement, with a client part and a server part (D-23, D-24). Issues: milestone [0.2.0 · CFG-01 · Iteration 1](https://github.com/celianunez/2026-ISO2-A1.04/milestone/1); the specifications in the issues are drafts to be reviewed. The flows of each use case and the template are in [02) Use Cases](02%29-Use-Cases).

**Owners (D-29):** CU-17 Celia · CU-18 Carlos · CU-19 George · CU-20 Alejandro (server) and Orhan (client) · CU-23 Pablo. Foundation: #38 build baseline (Pablo), #39 contracts (Alejandro), #40 client shell (Orhan).

**Created by:** each owner adds the sequence and design class diagrams of their use case in `diagrams/iter01/`

## Design

Modular monolith (see [Architecture](Architecture), proposal v0.3). Modules created in this iteration:

- **`radio-auth`** (C1): SSO login, users, roles and permissions; configures Spring Security.
- **`radio-sso-adapter`** (C15): `ISsoGateway` plus simulator.
- **`radio-audit`** (C13): append-only audit of every access to clinical data.
- **`radio-configuration`** (C2): room schedules, booking policies, priority levels, reminder lead time.
- **`radio-catalogue`** (C3): test types with all their attributes and the clinical guides.
- **`radio-app`**: created in this iteration (D-19): composition root, profiles and the first UI pages. No business logic.

**CU-17 · Configure system parameters** (celianunez)

- [Analysis, sequence and design class diagrams (PlantUML)](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter01/cu-17.puml), reviewed in [#83](https://github.com/celianunez/2026-ISO2-A1.04/pull/83).
- Analysis classes (boundary, control, entity) and the flows they cover (D-33):
<a href="diagrams/iter01/cu-17-analysis.png"><img src="diagrams/iter01/cu-17-analysis.png" alt="CU-17 - analysis classes" width="500"/></a>

- Sequence diagram (view a parameter, edit it with its effective date, cancel, client and server checks, 401, 403, audit of the new value with D-30):
<a href="diagrams/iter01/cu-17-sequence.png"><img src="diagrams/iter01/cu-17-sequence.png" alt="CU-17 - sequence diagram" width="700"/></a>

- Design class diagram (`radio-configuration` and the `cu-17` client page):
<a href="diagrams/iter01/cu-17-classes.png"><img src="diagrams/iter01/cu-17-classes.png" alt="CU-17 - design classes and interfaces" width="700"/></a>

**Created by:** celianunez (CU-17)

**CU-18 · Manage roles and permissions** (Carlos Ruiz Velasco)

- [Sequence and design class diagrams (PlantUML)](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter01/cu-18.puml), reviewed in [#57](https://github.com/celianunez/2026-ISO2-A1.04/pull/57).
- [Client and server acceptance evidence](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter01/cu-18-evidence.md) ([#62](https://github.com/celianunez/2026-ISO2-A1.04/pull/62)).
- Analysis classes (boundary, control, entity) and the flows they cover, reviewed in [#63](https://github.com/celianunez/2026-ISO2-A1.04/pull/63):
<a href="diagrams/iter01/cu-18-analysis.png"><img src="diagrams/iter01/cu-18-analysis.png" alt="CU-18 - analysis classes" width="500"/></a>

- Sequence diagram:
<a href="diagrams/iter01/cu-18-sequence.png"><img src="diagrams/iter01/cu-18-sequence.png" alt="CU-18 - sequence diagram" width="700"/></a>

- Design class diagram:
<a href="diagrams/iter01/cu-18-classes.png"><img src="diagrams/iter01/cu-18-classes.png" alt="CU-18 - design classes and interfaces" width="700"/></a>

**Created by:** Carlos Ruiz Velasco (CU-18)

**CU-19 · Audit activity and access to clinical data** (use case of George Hulubina, diagrams by David Villanueva)

- [Analysis, sequence and design class diagrams (PlantUML)](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter01/cu-19.puml), reviewed in [#80](https://github.com/celianunez/2026-ISO2-A1.04/pull/80).
- Analysis classes (robustness diagram, D-33):
<a href="diagrams/iter01/cu-19-analysis.png"><img src="diagrams/iter01/cu-19-analysis.png" alt="CU-19 - analysis classes" width="500"/></a>

- Sequence diagram (record, E2, query with filters, A1, client and server checks, E1):
<a href="diagrams/iter01/cu-19-sequence.png"><img src="diagrams/iter01/cu-19-sequence.png" alt="CU-19 - sequence diagram" width="700"/></a>

- Design class diagram (`radio-audit` and the `cu-19` client page):
<a href="diagrams/iter01/cu-19-classes.png"><img src="diagrams/iter01/cu-19-classes.png" alt="CU-19 - design classes and interfaces" width="700"/></a>

**Created by:** David Villanueva (CU-19 diagrams, #80)

**CU-20-S · Log in with the corporate SSO** (Alejandro Aceña)

- Sequence diagram of the main flow and its alternatives:
<img width="1678" height="1186" alt="cu-20-sequence" src="https://github.com/user-attachments/assets/cf4c4529-a2a2-446b-b77c-66dede9c31a5" />

- Analysis classes (boundary, control, entity) and the flows they cover, source [`docs/diagrams/iter01/cu-20-server.puml`](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter01/cu-20-server.puml):
<a href="diagrams/iter01/cu-20-server-analysis.png"><img src="diagrams/iter01/cu-20-server-analysis.png" alt="CU-20-S - analysis classes" width="500"/></a>

- Design class diagram of `radio-auth` (login part) and `radio-sso-adapter` (same PlantUML source):
<a href="diagrams/iter01/cu-20-server-classes.png"><img src="diagrams/iter01/cu-20-server-classes.png" alt="CU-20-S - design classes and interfaces" width="500"/></a>

**Use case of:** Alejandro Aceña (CU-20-S) · **Diagrams by:** Pablo Caballero (with OpenCode)

**CU-20-C · Log in with the corporate SSO, client** (part of Orhan, done by David Villanueva)

- Sequence diagram of the client flows (session already open, A1 with the SSO session ([#92](https://github.com/celianunez/2026-ISO2-A1.04/pull/92)), login, SSO unavailable, identity without a role, rejected token, session expired, logout and back button), source [`docs/diagrams/iter01/cu-20-client.puml`](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter01/cu-20-client.puml).
<a href="diagrams/iter01/cu-20-client-sequence.png"><img src="diagrams/iter01/cu-20-client-sequence.png" alt="CU-20-C - sequence of the client flows" width="700"/></a>

- Diagram of the client modules and the server contract they use:
<a href="diagrams/iter01/cu-20-client-classes.png"><img src="diagrams/iter01/cu-20-client-classes.png" alt="CU-20-C - client modules" width="700"/></a>

**Created by:** David Villanueva (CU-20-C)

**CU-23 · Manage the catalogue of test types** (PabloCab1)

- [Sequence, exception sequence, analysis and design class diagrams (PlantUML)](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter01/cu-23.puml), reviewed in [#64](https://github.com/celianunez/2026-ISO2-A1.04/pull/64).
- Analysis classes (boundary, control, entity) and the flows they cover, reviewed in [#64](https://github.com/celianunez/2026-ISO2-A1.04/pull/64):
<a href="diagrams/iter01/cu-23-analysis.png"><img src="diagrams/iter01/cu-23-analysis.png" alt="CU-23 - analysis classes" width="500"/></a>

- Sequence diagram (list, create, edit, deactivation with confirmation and `isRequestable`):
<a href="diagrams/iter01/cu-23-sequence.png"><img src="diagrams/iter01/cu-23-sequence.png" alt="CU-23 - sequence diagram" width="700"/></a>

- Exception sequence diagram (empty mandatory field, repeated code and 403):
<a href="diagrams/iter01/cu-23-sequence-errors.png"><img src="diagrams/iter01/cu-23-sequence-errors.png" alt="CU-23 - exception flows" width="700"/></a>

- Design class diagram (`radio-catalogue` and the `cu-23` client page):
<a href="diagrams/iter01/cu-23-classes.png"><img src="diagrams/iter01/cu-23-classes.png" alt="CU-23 - design classes and interfaces" width="700"/></a>

**Created by:** PabloCab1 (CU-23)

## Implementation

Code of the iteration: tag [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01) on `develop` (`d6acd9c`, version `0.2.0`); changes in the [`CHANGELOG.md` `[0.2.0]`](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/CHANGELOG.md). One `feature/<issue>-…` branch per use case part, squash-merged into `develop`; each row of the [Requirements Traceability Matrix](Requirements-Traceability-Matrix) links its pull requests, classes and tests.

| Use case | Client | Server | Owner |
|---|---|---|---|
| CU-17 Configure system parameters | [#88](https://github.com/celianunez/2026-ISO2-A1.04/pull/88), [#93](https://github.com/celianunez/2026-ISO2-A1.04/pull/93) | [#53](https://github.com/celianunez/2026-ISO2-A1.04/pull/53), [#87](https://github.com/celianunez/2026-ISO2-A1.04/pull/87) | Celia |
| CU-18 Manage roles and permissions | [#50](https://github.com/celianunez/2026-ISO2-A1.04/pull/50), [#56](https://github.com/celianunez/2026-ISO2-A1.04/pull/56) | [#49](https://github.com/celianunez/2026-ISO2-A1.04/pull/49), [#51](https://github.com/celianunez/2026-ISO2-A1.04/pull/51) | Carlos |
| CU-19 Audit activity and access to clinical data | [#79](https://github.com/celianunez/2026-ISO2-A1.04/pull/79) | [#47](https://github.com/celianunez/2026-ISO2-A1.04/pull/47), [#82](https://github.com/celianunez/2026-ISO2-A1.04/pull/82), [#89](https://github.com/celianunez/2026-ISO2-A1.04/pull/89) | George |
| CU-20 Log in with the corporate SSO | [#55](https://github.com/celianunez/2026-ISO2-A1.04/pull/55), [#59](https://github.com/celianunez/2026-ISO2-A1.04/pull/59), [#92](https://github.com/celianunez/2026-ISO2-A1.04/pull/92) | [#52](https://github.com/celianunez/2026-ISO2-A1.04/pull/52), [#54](https://github.com/celianunez/2026-ISO2-A1.04/pull/54) | Alejandro (server); client of Orhan, done by David |
| CU-23 Manage the catalogue of test types | [#58](https://github.com/celianunez/2026-ISO2-A1.04/pull/58), [#61](https://github.com/celianunez/2026-ISO2-A1.04/pull/61) | [#48](https://github.com/celianunez/2026-ISO2-A1.04/pull/48) | Pablo |

Foundation: [#45](https://github.com/celianunez/2026-ISO2-A1.04/pull/45) build baseline (Pablo), [#46](https://github.com/celianunez/2026-ISO2-A1.04/pull/46) contracts (Alejandro), [#55](https://github.com/celianunez/2026-ISO2-A1.04/pull/55) client shell (David). Release: [#96](https://github.com/celianunez/2026-ISO2-A1.04/pull/96) `0.2.0` and [#98](https://github.com/celianunez/2026-ISO2-A1.04/pull/98) `0.3.0-SNAPSHOT` (David).

**Created by:** the owners above (D-29)

### Documentation of the iteration

- **Quality gate:** [08) Quality Report · Gate of CFG-01](08%29-Quality-Report#gate-of-cfg-01--020--internal): passed (G1–G5, R0), 85.4 % lines · 71.3 % branches on `domain` + `application`, 231 Java + 101 client tests green, observations O1–O6.
- **Physical audit and release:** [#96](https://github.com/celianunez/2026-ISO2-A1.04/pull/96); tag [`cfg-iter01`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/cfg-iter01).
- **Decisions of the iteration:** D-30 to D-39 in [`DECISIONS.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/DECISIONS.md).
- **Open defects:** [#97](https://github.com/celianunez/2026-ISO2-A1.04/issues/97) (minor, Iteration 2).
- **Slippage:** planned to close on 28/11, closed on 30/11 (CU-17 and CU-20 A1 merged on 29/11).

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 25 | 70 | 35 | ✅ Done (30/11/2026, `cfg-iter01`) |
