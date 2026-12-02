# Iteration 2 Page

**Elaboration** · **29/11/2026 → 01/12/2026** (re-planned, D-25) · **closed 02/12/2026** with [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1) · planned in v1.0: W46 · Block 2a — Patient data and prescription

**Configuration:** CFG-02 · `0.3.0-alpha.1` · **Alpha 1** — see [Configurations and Releases](Configurations-and-Releases).

## Requirements

First half of block 2: patient data arrives from HCE/admission, admissions can manage it and the physician can prescribe a test.

- **HU-21: Integrate HCE and admission (FHIR/HL7)**  
  **As an** administrator, **I want** to integrate the health record and admission with HL7 and FHIR, **so that** patient data is obtained without duplicating it.

- **HU-12: Manage patient demographic data**  
  **As** admissions staff, **I want** to register, modify and deactivate patients, **so that** their data stays up to date.

- **HU-06: Prescribe a diagnostic test**  
  **As a** physician, **I want** to prescribe a test stating clinical indication, justification and priority, **so that** admissions can book the patient.

Full specification: [01) Requirements](01%29-Requirements).

## Analysis

**Use case diagram** (click to open at full size):

<a href="diagrams/iter02/iter02-use-cases.png"><img src="diagrams/iter02/iter02-use-cases.png" alt="Iteration 2 - use case diagram" width="700"/></a>

Source: [`iter02-use-cases.puml`](diagrams/iter02/iter02-use-cases.puml) · Visual Paradigm import: [`iter02-use-cases.xmi`](diagrams/iter02/iter02-use-cases.xmi) · [how to regenerate and import](diagrams/README.md)

| FR | Spec | Use case | Client part | Server part | Priority | Iteration |
|---|---|---|---|---|---:|---:|
| FR-21 | Sys·4 | CU-21 ([#66](https://github.com/celianunez/2026-ISO2-A1.04/issues/66)) Integrate HCE and admission | CU-21-C [#67](https://github.com/celianunez/2026-ISO2-A1.04/issues/67) | CU-21-S [#68](https://github.com/celianunez/2026-ISO2-A1.04/issues/68) | 2 | 2 |
| FR-12 | Adm·1 | CU-12 ([#69](https://github.com/celianunez/2026-ISO2-A1.04/issues/69)) Manage patient demographic data | CU-12-C [#70](https://github.com/celianunez/2026-ISO2-A1.04/issues/70) | CU-12-S [#71](https://github.com/celianunez/2026-ISO2-A1.04/issues/71) | 2 | 2 |
| FR-06 | Ph·1 | CU-06 ([#72](https://github.com/celianunez/2026-ISO2-A1.04/issues/72)) Prescribe a diagnostic test | CU-06-C [#73](https://github.com/celianunez/2026-ISO2-A1.04/issues/73) | CU-06-S [#74](https://github.com/celianunez/2026-ISO2-A1.04/issues/74) | 2 | 2 |

*CU-06 stays in Iteration 2. On 02/12/2026 it was moved to Iteration 3 and brought back the same day: it was not merged by the code freeze (01/12, 12:00), but its server part ([#123](https://github.com/celianunez/2026-ISO2-A1.04/pull/123)) was merged on 02/12 and its client part ([#124](https://github.com/celianunez/2026-ISO2-A1.04/pull/124)) is in review. #123 uses `findById` and `markScheduled` of the iteration 3 contracts ([#116](https://github.com/celianunez/2026-ISO2-A1.04/pull/116)), so CFG-02 also contains those contracts. Alpha 1 is labelled when #124 is merged and its exit criteria are met, prescription end to end included (D-16). Reason in [#72](https://github.com/celianunez/2026-ISO2-A1.04/issues/72).*

One use case per functional requirement, with a client part and a server part (D-23, D-24). Issues: milestone [0.3.0-alpha.1 · CFG-02 · Iteration 2](https://github.com/celianunez/2026-ISO2-A1.04/milestone/2); the specifications in the issues are drafts, reviewed in each issue before the analysis starts (D-35). Analysis model: one robustness diagram per use case (D-33). The catalogue and the template are in [02) Use Cases](02%29-Use-Cases).

**Owners (D-29):** CU-21 Pablo · CU-12 Carlos (server) and Orhan (client) · CU-06 Alejandro (server) and Orhan (client). Contracts first (D-26): [#65](https://github.com/celianunez/2026-ISO2-A1.04/issues/65) iteration 2 contracts (Alejandro).

- **CU-12 — Manage patient demographic data:** [analysis diagram source (PlantUML)](https://github.com/celianunez/2026-ISO2-A1.04/blob/2a68cda5e6ee33d401df5d0c5a515cd0964384a3/docs/diagrams/iter02/cu-12.puml) · [analysis correction (#94)](https://github.com/celianunez/2026-ISO2-A1.04/pull/94).
- **CU-06 — Prescribe a diagnostic test:** [analysis diagram source (PlantUML)](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter02/cu-06.puml) · [#108](https://github.com/celianunez/2026-ISO2-A1.04/pull/108).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v0.3). Modules created in this iteration:

- **`radio-hce-adapter`** (C16): FHIR/HL7 gateway plus simulator.
- **`radio-patient`** (C4): register, update and deactivate patients; data from HCE/admission.
- **`radio-request`** (C5): prescription and the request status (only this module changes it, D-07).
- **`radio-app`**: composition root, profiles and the UI pages of the iteration's roles. No business logic.

### CU-21 – Integrate HCE and admission

**Analysis / robustness diagram** (click to open at full size):

<a href="diagrams/iter02/cu-21-analysis.png"><img src="diagrams/iter02/cu-21-analysis.png" alt="CU-21 - analysis diagram" width="700"/></a>

**Sequence diagram (main + A1/E1/E2)** (click to open at full size):

<a href="diagrams/iter02/cu-21-sequence.png"><img src="diagrams/iter02/cu-21-sequence.png" alt="CU-21 - sequence diagram" width="700"/></a>

<a href="diagrams/iter02/cu-21-sequence-errors.png"><img src="diagrams/iter02/cu-21-sequence-errors.png" alt="CU-21 - exception flows" width="700"/></a>

**Design class diagram** (click to open at full size):

<a href="diagrams/iter02/cu-21-classes.png"><img src="diagrams/iter02/cu-21-classes.png" alt="CU-21 - design classes" width="700"/></a>

Source: [`cu-21.puml`](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter02/cu-21.puml) · [how to regenerate and import](diagrams/README.md)

### CU-12 – Manage patient demographic data

**Server sequence diagram** (click to open at full size):

<a href="diagrams/iter02/cu-12-server-sequence.png"><img src="diagrams/iter02/cu-12-server-sequence.png" alt="CU-12-S - server sequence diagram" width="700"/></a>

**Server design class diagram** (click to open at full size):

<a href="diagrams/iter02/cu-12-server-classes.png"><img src="diagrams/iter02/cu-12-server-classes.png" alt="CU-12-S - server design classes" width="700"/></a>

Source: [`cu-12.puml`](https://github.com/celianunez/2026-ISO2-A1.04/blob/151cb2c2816f7552b4a36d049f40edb4160fb8ef/docs/diagrams/iter02/cu-12.puml) · [Design PR #110](https://github.com/celianunez/2026-ISO2-A1.04/pull/110).

### CU-06 – Prescribe a diagnostic test

**Analysis / robustness diagram** (click to open at full size):

<a href="diagrams/iter02/cu-06-analysis.png"><img src="diagrams/iter02/cu-06-analysis.png" alt="CU-06 - analysis diagram" width="700"/></a>

**Sequence diagram, client and server (main + A1/E1/E2/E3)** (click to open at full size):

<a href="diagrams/iter02/cu-06-sequence.png"><img src="diagrams/iter02/cu-06-sequence.png" alt="CU-06 - sequence diagram" width="700"/></a>

**Design class diagram** (click to open at full size):

<a href="diagrams/iter02/cu-06-classes.png"><img src="diagrams/iter02/cu-06-classes.png" alt="CU-06 - design classes" width="700"/></a>

Source: [`cu-06.puml`](https://github.com/celianunez/2026-ISO2-A1.04/blob/develop/docs/diagrams/iter02/cu-06.puml) (analysis: #108; design: drawn from the code of #123 and #124, B3 of the [Alpha 1 gate](08%29-Quality-Report#gate-of-cfg-02--030-alpha1--alpha-1)) · [how to regenerate and import](diagrams/README.md)

*Other iteration 2 diagrams: pending (Visual Paradigm project).*

**Created by:** Pablo Caballero (with OpenCode)
## Implementation

Code of the iteration: tags [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1) and `cfg-iter02` on `main` (`70a3d64`, [#128](https://github.com/celianunez/2026-ISO2-A1.04/pull/128)); changes in the [`CHANGELOG.md` `[0.3.0-alpha.1]`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.3.0-alpha.1/CHANGELOG.md), deployment in [`DEPLOY-0.3.0-alpha.1.md`](https://github.com/celianunez/2026-ISO2-A1.04/blob/v0.3.0-alpha.1/docs/releases/DEPLOY-0.3.0-alpha.1.md). One pull request per part (squash merge into `develop`):

| Part | Module | Pull request |
|---|---|---|
| Iteration 2 contracts (#65) | `radio-hce-adapter`, `radio-patient`, `radio-request` | [#106](https://github.com/celianunez/2026-ISO2-A1.04/pull/106) |
| CU-21-S and CU-21-C (#68, #67) | `radio-hce-adapter`, `radio-app` | [#112](https://github.com/celianunez/2026-ISO2-A1.04/pull/112); failure modes [#121](https://github.com/celianunez/2026-ISO2-A1.04/pull/121), [#122](https://github.com/celianunez/2026-ISO2-A1.04/pull/122) (#118, #119) |
| CU-12-S (#71) | `radio-patient` | [#114](https://github.com/celianunez/2026-ISO2-A1.04/pull/114) (design [#110](https://github.com/celianunez/2026-ISO2-A1.04/pull/110)) |
| CU-12-C (#70) | `radio-app` | [#117](https://github.com/celianunez/2026-ISO2-A1.04/pull/117) |
| CU-06-S (#74) | `radio-request` | [#123](https://github.com/celianunez/2026-ISO2-A1.04/pull/123) (analysis [#108](https://github.com/celianunez/2026-ISO2-A1.04/pull/108)) |
| CU-06-C (#73) | `radio-app` | [#124](https://github.com/celianunez/2026-ISO2-A1.04/pull/124) |
| Fixes and gate observations of CFG-01 | several | [#113](https://github.com/celianunez/2026-ISO2-A1.04/pull/113) (#97), [#109](https://github.com/celianunez/2026-ISO2-A1.04/pull/109) (O3, O4), [#107](https://github.com/celianunez/2026-ISO2-A1.04/pull/107) (O4) |

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 18 | 52 | 26 | ✅ Closed: [Alpha 1 gate](08%29-Quality-Report#gate-of-cfg-02--030-alpha1--alpha-1) passed (02/12/2026), released as [`v0.3.0-alpha.1`](https://github.com/celianunez/2026-ISO2-A1.04/releases/tag/v0.3.0-alpha.1) |
