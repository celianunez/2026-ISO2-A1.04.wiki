# Iteration 1 Page

**Elaboration** · Week W45 (02/11/2026 → 08/11/2026) · Block 1 — Cross-cutting base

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

| **FR#** | **USE CASE** | **PRIORITY** | **ITERATION** | **DEFINITION** |
|---|---|---|---|---|
| FR-18 | CU-37 | 1 | 1 | Manage roles and permissions |
| FR-20 | CU-40 | 1 | 1 | Authenticate with SSO |
| FR-19 | CU-38 | 1 | 1 | Record access to clinical data |
| FR-19 | CU-39 | 1 | 1 | Consult the audit log |
| FR-17 | CU-36 | 1 | 1 | Configure system parameters |
| FR-23 | CU-45 | 1 | 1 | Manage the catalogue of test types |

Use cases follow the template of [02) Use Cases](02%29-Use-Cases).

**Created by:** to be assigned

## Design

Modular monolith (see [Architecture](Architecture), proposal v0.3). Modules created in this iteration:

- **`radio-auth`** (C1): SSO login, users, roles and permissions; configures Spring Security.
- **`radio-sso-adapter`** (C15): `ISsoGateway` plus simulator.
- **`radio-audit`** (C13): append-only audit of every access to clinical data.
- **`radio-configuration`** (C2): room schedules, booking policies, priority levels, reminder lead time.
- **`radio-catalogue`** (C3): test types with all their attributes and the clinical guides.
- **`radio-app`**: created in this iteration (D-19): composition root, profiles and the first UI pages. No business logic.

*Diagrams: pending (Visual Paradigm project).*

**Created by:** to be assigned

## Implementation

*Link to the code: pending (branch `feature/it-1-...` from `develop`).*

**Created by:** to be assigned

### Documentation of the iteration

*Pending.*

| Story points | Hours without AI | Hours with AI | Status |
|---:|---:|---:|---|
| 25 | 70 | 35 | Not started |
