# Iteration 1 Page

**Elaboration** · Week W45 (02/11/2026 → 08/11/2026) · Block 1 — Cross-cutting base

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

*Use case diagram: pending.*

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

Layered modular monolith (see [Architecture](Architecture)). Components touched in this iteration:

- **C1 · UI client**: Screens for each role. No business logic.
- **C2 · API / controllers**: Entry point, validation, permissions checked on the server.
- **C3 · Identity & access**: SSO login, users, roles and permissions.
- **C4 · Configuration**: Room schedules, booking policies, priority levels, reminder lead time.
- **C5 · Catalogue & guides**: Test types with all their attributes and the clinical guides.
- **C15 · Audit**: Append-only audit of every access to clinical data.
- **C17 · Persistence**: Repository implementations (JPA/JDBC).
- **C18 · SSO adapter**: SSO gateway plus simulator.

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
