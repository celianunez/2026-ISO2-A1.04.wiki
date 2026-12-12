# Iteration 4 Page

**Construction** · **05/12/2026 → 07/12/2026** (re-planned, D-25) · planned in v1.0: W48 · Block 3a — Execution, reports and images

**Configuration:** CFG-04 · `0.5.0` · internal — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

First half of block 3: the test is performed, the radiologist writes and signs the report and opens the DICOM images retrieved from the PACS.

- **HU-10: Record the execution of the test and its incidents**  
  **As a** physician, **I want** to record how a test was performed and document clinical or operational incidents, **so that** there is traceability.

- **HU-09: Write, review and sign diagnostic reports**  
  **As a** physician, **I want** to write, edit, review and sign the report of a test, **so that** I issue the diagnosis of my patients.

- **HU-24: Integrate RIS/PACS (DICOM)**  
  **As an** administrator, **I want** to integrate the RIS/PACS through DICOM, **so that** images are retrieved without duplicating them.

- **HU-25: View DICOM images from the report**  
  **As a** physician, **I want** to open the images of the test in a web DICOM viewer from the report, **so that** I can support the diagnosis.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

**Use case diagram** (click to open at full size):

<a href="diagrams/iter04/iter04-use-cases.png"><img src="diagrams/iter04/iter04-use-cases.png" alt="Iteration 4 - use case diagram" width="700"/></a>

Source: [`iter04-use-cases.puml`](diagrams/iter04/iter04-use-cases.puml) · Visual Paradigm import: [`iter04-use-cases.xmi`](diagrams/iter04/iter04-use-cases.xmi) · [how to regenerate and import](diagrams/README.md)

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-10 | Ph·5 | CU-10 ([#171](https://github.com/celianunez/2026-ISO2-A1.04/issues/171)) Record the execution of the test and its incidents | CU-10-C [#172](https://github.com/celianunez/2026-ISO2-A1.04/issues/172) | CU-10-S [#173](https://github.com/celianunez/2026-ISO2-A1.04/issues/173) | 3 | 4 |
| FR-09 | Ph·4 | CU-09 ([#177](https://github.com/celianunez/2026-ISO2-A1.04/issues/177)) Write, review and sign diagnostic reports | CU-09-C [#178](https://github.com/celianunez/2026-ISO2-A1.04/issues/178) | CU-09-S [#179](https://github.com/celianunez/2026-ISO2-A1.04/issues/179) | 3 | 4 |
| FR-24 | Sys·4 | CU-24 ([#168](https://github.com/celianunez/2026-ISO2-A1.04/issues/168)) Integrate RIS/PACS | CU-24-C [#169](https://github.com/celianunez/2026-ISO2-A1.04/issues/169) | CU-24-S [#170](https://github.com/celianunez/2026-ISO2-A1.04/issues/170) | 3 | 4 |
| FR-25 | Ph·4 | CU-25 ([#174](https://github.com/celianunez/2026-ISO2-A1.04/issues/174)) View DICOM images from the report | CU-25-C [#175](https://github.com/celianunez/2026-ISO2-A1.04/issues/175) | CU-25-S [#176](https://github.com/celianunez/2026-ISO2-A1.04/issues/176) | 3 | 4 |

One use case per functional requirement, with a client part and a server part (D-23, D-24). Issues: milestone [0.5.0 · CFG-04 · Iteration 4](https://github.com/celianunez/2026-ISO2-A1.04/milestone/4) (created on 04/12/2026); the specifications in the issues are drafts, reviewed in each issue before the analysis starts (D-35). Contracts first: [#167](https://github.com/celianunez/2026-ISO2-A1.04/issues/167) (Alejandro, merged by 05/12 morning). Owners (client and server): CU-24 Pablo, CU-10 George, CU-25 Alejandro, CU-09 Carlos. The flows of each use case and the template are in [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v1.0, the architecture baseline of CFG-03). Modules created in this iteration (contracts in [#167](https://github.com/celianunez/2026-ISO2-A1.04/issues/167)):

- **`radio-execution`** (C7): actual time, room/equipment, observations and incidents.
- **`radio-report`** (C8): draft, review and sign with versioning.
- **`radio-image`** (C9): DICOM web viewer access; degrades when the PACS is down.
- **`radio-pacs-adapter`** (C17): DICOM query/retrieve gateway plus simulator.
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

### CU-10-S · Record the execution design

Drawn from the code of [PR #186](https://github.com/celianunez/2026-ISO2-A1.04/pull/186) (server, with the appointment lock of D-50) and [PR #180](https://github.com/celianunez/2026-ISO2-A1.04/pull/180) (client); diagrams in [PR #187](https://github.com/celianunez/2026-ISO2-A1.04/pull/187).

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/3b2142b08b6ce4487f21073bd348d3c7a1434b94/docs/diagrams/iter04/cu-10.puml)

**Analysis**

[![CU-10 Analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/3b2142b08b6ce4487f21073bd348d3c7a1434b94/docs/diagrams/iter04/cu-10-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/3b2142b08b6ce4487f21073bd348d3c7a1434b94/docs/diagrams/iter04/cu-10-analysis.png)

**Queue, record, incident and lookup sequence**

[![CU-10-S Queue, record, incident and lookup sequence](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/3b2142b08b6ce4487f21073bd348d3c7a1434b94/docs/diagrams/iter04/cu-10-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/3b2142b08b6ce4487f21073bd348d3c7a1434b94/docs/diagrams/iter04/cu-10-sequence.png)

**Design classes**

[![CU-10-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/3b2142b08b6ce4487f21073bd348d3c7a1434b94/docs/diagrams/iter04/cu-10-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/3b2142b08b6ce4487f21073bd348d3c7a1434b94/docs/diagrams/iter04/cu-10-classes.png)

### CU-09-S · Write, review and sign diagnostic reports design

Drawn from the code of [PR #185](https://github.com/celianunez/2026-ISO2-A1.04/pull/185) (server, with the report lock shared by saving and signing) and [PR #181](https://github.com/celianunez/2026-ISO2-A1.04/pull/181) (client); diagrams in [PR #188](https://github.com/celianunez/2026-ISO2-A1.04/pull/188).

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/7f2241c9aa31f606eed9122b1d9279954e3ea153/docs/diagrams/iter04/cu-09.puml)

**Analysis**

[![CU-09 Analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/7f2241c9aa31f606eed9122b1d9279954e3ea153/docs/diagrams/iter04/cu-09-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/7f2241c9aa31f606eed9122b1d9279954e3ea153/docs/diagrams/iter04/cu-09-analysis.png)

**Read an execution, edit a draft and sign the reviewed revision**

[![CU-09-S Read an execution, edit a draft and sign the reviewed revision](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/7f2241c9aa31f606eed9122b1d9279954e3ea153/docs/diagrams/iter04/cu-09-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/7f2241c9aa31f606eed9122b1d9279954e3ea153/docs/diagrams/iter04/cu-09-server-sequence.png)

**Design classes**

[![CU-09-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/7f2241c9aa31f606eed9122b1d9279954e3ea153/docs/diagrams/iter04/cu-09-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/7f2241c9aa31f606eed9122b1d9279954e3ea153/docs/diagrams/iter04/cu-09-server-classes.png)

### CU-24 · Integrate RIS/PACS design

Drawn from the merged server and client code in [PR #184](https://github.com/celianunez/2026-ISO2-A1.04/pull/184) and [PR #190](https://github.com/celianunez/2026-ISO2-A1.04/pull/190); diagrams and PlantUML source added in [PR #224](https://github.com/celianunez/2026-ISO2-A1.04/pull/224). All links below are pinned to squash commit [`4d5cb7f`](https://github.com/celianunez/2026-ISO2-A1.04/commit/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0) on `develop`.

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0/docs/diagrams/iter04/cu-24.puml)

**Analysis (robustness)**

[![CU-24 Integrate RIS/PACS analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0/docs/diagrams/iter04/cu-24-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0/docs/diagrams/iter04/cu-24-analysis.png)

**Find studies, open a viewer and inspect PACS status**

[![CU-24-S Find studies, open a viewer and inspect PACS status](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0/docs/diagrams/iter04/cu-24-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0/docs/diagrams/iter04/cu-24-server-sequence.png)

**Design classes**

[![CU-24-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0/docs/diagrams/iter04/cu-24-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/4d5cb7f17f1860cefb27f4c11bd179bf652c81e0/docs/diagrams/iter04/cu-24-server-classes.png)

### CU-25 · View DICOM images from the report design

Drawn from the merged code of [PR #183](https://github.com/celianunez/2026-ISO2-A1.04/pull/183) (server) and [PR #189](https://github.com/celianunez/2026-ISO2-A1.04/pull/189) (client); diagrams and PlantUML source added in [PR #228](https://github.com/celianunez/2026-ISO2-A1.04/pull/228) (#215). All links below are pinned to squash commit [`ed0cf2a`](https://github.com/celianunez/2026-ISO2-A1.04/commit/ed0cf2aa561781e483b4d5b0f204e38d78eee37b) on `develop`.

[PlantUML source](https://github.com/celianunez/2026-ISO2-A1.04/blob/ed0cf2aa561781e483b4d5b0f204e38d78eee37b/docs/diagrams/iter04/cu-25.puml)

**Analysis (robustness)**

[![CU-25 View DICOM images from the report analysis](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/ed0cf2aa561781e483b4d5b0f204e38d78eee37b/docs/diagrams/iter04/cu-25-analysis.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/ed0cf2aa561781e483b4d5b0f204e38d78eee37b/docs/diagrams/iter04/cu-25-analysis.png)

**Open the viewer of a request**

[![CU-25-S Open the viewer of a request](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/ed0cf2aa561781e483b4d5b0f204e38d78eee37b/docs/diagrams/iter04/cu-25-server-sequence.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/ed0cf2aa561781e483b4d5b0f204e38d78eee37b/docs/diagrams/iter04/cu-25-server-sequence.png)

**Design classes**

[![CU-25-S Design classes](https://raw.githubusercontent.com/celianunez/2026-ISO2-A1.04/ed0cf2aa561781e483b4d5b0f204e38d78eee37b/docs/diagrams/iter04/cu-25-server-classes.png)](https://github.com/celianunez/2026-ISO2-A1.04/blob/ed0cf2aa561781e483b4d5b0f204e38d78eee37b/docs/diagrams/iter04/cu-25-server-classes.png)

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-4-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

Code of the iteration: tags [`v0.5.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.5.0) and `cfg-iter04` on `main` (`3aa36f4`, [#191](https://github.com/celianunez/2026-ISO2-A1.04/pull/191)); changes in the [`CHANGELOG.md` `[0.5.0]`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.5.0/CHANGELOG.md). Internal configuration: no `DEPLOY` document and only the physical audit (`scm-plan.md` §4.3).

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 16 | 44 | 22 | ✅ Closed: milestone 4 with its 15 issues closed (07/12/2026), released as [`v0.5.0`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.5.0) |
