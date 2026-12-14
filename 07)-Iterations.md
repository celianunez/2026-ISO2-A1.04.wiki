# Iterations Overview

Welcome to the **Iterations** section of our project wiki. This page is the guide to the progress
of the SESCAM Radiodiagnostics project. The 26 user stories are grouped into **blocks** following
their build order and dependencies, and each iteration delivers one block (or half of one). Since the re-plan of 24/11/2026 (D-25,
proposed) iterations 1–7 last 2–3 days instead of one week; the blocks and their order did not change. Each iteration page contains the requirements, analysis, design and implementation of that
iteration, and the authors of each part.

## 🔗 Iteration Links

### 🚀 Inception Phase

- **[Iteration 0](Iteration-00)** — Skeleton, CI and configuration test

### 🅰️ Elaboration Phase (alpha)

- **[Iteration 1](Iteration-01)** — Block 1 · Cross-cutting base
- **[Iteration 2](Iteration-02)** — Block 2a · Patient data and prescription
- **[Iteration 3](Iteration-03)** — Block 2b · Appointments

### 🅱️ Construction Phase (beta)

- **[Iteration 4](Iteration-04)** — Block 3a · Execution, reports and images
- **[Iteration 5](Iteration-05)** — Block 3b · Follow-up and lists
- **[Iteration 6](Iteration-06)** — Block 4 · Exploitation

### 🏁 Transition Phase

- **[Iteration 7](Iteration-07)** — Integration, packaging and delivery

## Summary

| Iteration | Phase | Dates (D-25) | Block | User stories | SP | Hours without AI | Configuration | Version · label |
|---|---|---|---|---|---:|---:|---|---|
| [Iteration 0](Iteration-00) | Inception | W44 (done) | — | Skeleton, CI, configuration test | – | 40 | CFG-00 | `0.1.0` · functional baseline |
| [Iteration 1](Iteration-01) | Elaboration | 25–28/11 | 1 · Cross-cutting base | HU-18, HU-20, HU-19, HU-17, HU-23 | 25 | 70 | CFG-01 | `0.2.0` · internal · ✅ `cfg-iter01` |
| [Iteration 2](Iteration-02) | Elaboration | 29/11–01/12 | 2a · Patient data and prescription | HU-21, HU-12, HU-06 | 18 | 52 | CFG-02 | `0.3.0-alpha.1` · **Alpha 1** · ✅ `v0.3.0-alpha.1` |
| [Iteration 3](Iteration-03) | Elaboration | 02–04/12 | 2b · Appointments | HU-13, HU-01, HU-26, HU-02 | 18 | 50 | CFG-03 | `0.4.0-alpha.2` · **Alpha 2** (architecture baseline) · ✅ `v0.4.0-alpha.2` |
| [Iteration 4](Iteration-04) | Construction | 05–07/12 | 3a · Execution, reports, images | HU-10, HU-09, HU-24, HU-25 | 16 | 44 | CFG-04 | `0.5.0` · internal |
| [Iteration 5](Iteration-05) | Construction | 08–09/12 | 3b · Follow-up and lists | HU-07, HU-08, HU-14, HU-15, HU-03 | 19 | 52 | CFG-05 | `0.6.0` · internal · ✅ `v0.6.0` / `cfg-iter05` |
| [Iteration 6](Iteration-06) | Construction | 13/12 (D-62) | 4 · Exploitation | HU-04, HU-05, HU-11, HU-16, HU-22 | 20 | 54 | CFG-06 | `0.7.0-beta.1` · **Beta** · ✅ `v0.7.0-beta.1` / `cfg-iter06` |
| [Iteration 7](Iteration-07) | Transition | 14–15/12 (D-62, D-70) | — | Integration, packaging, delivery | – | 20 | CFG-07 | `1.0.0-rc.1` → `1.0.0` · **Final** · 🔄 plan D-70, issues #294–#304; CU-17 fix merged (#308), RC coverage tests merged (#307, #304 closed), regression of the 26 use cases green on the RC `5da63e2` (#295); RC gate PASS (#298); ✅ `v1.0.0-rc.1` pre-release on `ba6162b` (#310) |
| **Total** | | | | **26 stories** | **116** | **382** | | |

Each story HU-nn is use case CU-nn (D-23), with its client and server parts (D-24); its diagram is on the iteration page.
Every story is delivered in exactly one iteration, and no story depends on a story of a later
iteration. Blocks 2 and 3 are split in two halves (a/b) to keep a similar load every week (D-21).
Every iteration ends with an identified minimum configuration `CFG-0N` (tag `cfg-iter0N`); the
modules of each configuration and the exit criteria of each label are in
[Configurations and Releases](Configurations-and-Releases).
