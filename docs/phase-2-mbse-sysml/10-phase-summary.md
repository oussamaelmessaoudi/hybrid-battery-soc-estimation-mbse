# Phase 2 Summary - MBSE / SysML

**Document:** Phase Summary
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-10
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Phase Closure Candidate

---

## 10.1 Purpose

This document provides the formal summary of Phase 2.

The purpose of Phase 2 was to transform the requirements established during Phase 1 into a structured system model using MBSE principles.

The phase established:

* use cases;
* functional decomposition;
* logical architecture;
* physical architecture;
* architecture decisions;
* assumptions;
* constraints;
* open decisions;
* traceability.

Phase 2 establishes the architectural baseline for the subsequent implementation and dataset activities.

---

# 10.2 Phase 2 Objective

The primary objective was:

> Define a traceable system architecture for the Hybrid Battery SOC Estimation System before implementation begins.

The resulting engineering chain is:

```text
Requirements
     ↓
Use Cases
     ↓
Functions
     ↓
Logical Architecture
     ↓
Physical Architecture
     ↓
Architecture Decisions
     ↓
Verification Planning
```

This provides the basis for subsequent implementation work.

---

# 10.3 Phase 2 Deliverables

The Phase 2 deliverables are:

| ID      | Deliverable               | Status  |
| ------- | ------------------------- | ------- |
| PH2-D01 | Use Case Model            | Defined |
| PH2-D02 | Functional Decomposition  | Defined |
| PH2-D03 | Logical Architecture      | Defined |
| PH2-D04 | Physical Architecture     | Defined |
| PH2-D05 | Architecture Decisions    | Defined |
| PH2-D06 | Assumption Register       | Defined |
| PH2-D07 | Constraint Register       | Defined |
| PH2-D08 | Open Decision Register    | Defined |
| PH2-D09 | Functional Traceability   | Defined |
| PH2-D10 | Architecture Traceability | Defined |
| PH2-D11 | Phase Summary             | Current |

---

# 10.4 System Definition

The System of Interest is:

**Hybrid Battery SOC Estimation System**

Its primary purpose is to estimate the State of Charge of a Li-ion battery using model-based and data-driven estimation methods within an MBSE development process.

The baseline estimator set is:

* Extended Kalman Filter;
* KNN;
* ANN;
* ANFIS;
* Decision Tree.

A hybrid estimator will subsequently combine selected estimation information based on evidence from baseline evaluation.

---

# 10.5 System Boundary

The system boundary is defined as:

```text
┌──────────────────────────────────────────────────────────────┐
│              SOC Estimation System                          │
│                                                              │
│  Inputs                                                      │
│  ──────                                                      │
│  • Voltage                                                   │
│  • Current                                                   │
│  • Temperature where applicable                              │
│  • Time / sampling information                               │
│  • Configuration                                             │
│                                                              │
│                 ↓                                            │
│       Data Processing                                        │
│                 ↓                                            │
│       Battery Model                                          │
│                 ↓                                            │
│       SOC Estimators                                         │
│                 ↓                                            │
│       Hybrid Estimator                                       │
│                 ↓                                            │
│       Estimated SOC                                          │
│                                                              │
│  Evaluation and Verification                                 │
│  operate as development and V&V functions.                  │
└──────────────────────────────────────────────────────────────┘
```

Reference SOC belongs to the evaluation context and is not part of the operational estimator input path.

---

# 10.6 Functional Baseline

The principal system function is:

**F-001 - Estimate Battery SOC**

The functional decomposition established:

```text
F-001 Estimate Battery SOC
│
├── F-010 Acquire Input Data
├── F-020 Validate Input Data
├── F-030 Preprocess Measurements
├── F-040 Initialize Estimation
├── F-050 Execute Battery Model
├── F-060 Execute SOC Estimator
│   ├── F-061 EKF
│   ├── F-062 KNN
│   ├── F-063 ANN
│   ├── F-064 ANFIS
│   └── F-065 Decision Tree
├── F-070 Generate SOC Output
├── F-080 Evaluate SOC Estimate
├── F-090 Compare Estimators
├── F-100 Configure Hybrid Estimator
├── F-110 Execute Hybrid Estimator
└── F-120 Generate Verification Evidence
```

---

# 10.7 Logical Architecture Baseline

The logical architecture consists of:

```text
LB-001 SOC Estimation System
│
├── LB-002 Data Processing
├── LB-003 Battery Model
├── LB-004 EKF Estimator
├── LB-005 AI Estimator Suite
├── LB-006 Hybrid Estimator
├── LB-007 SOC Output Interface
├── LB-008 Evaluation System
├── LB-009 Verification System
└── LB-010 Configuration Manager
```

The primary logical data flow is:

```text
Measurements
     ↓
Data Processing
     ↓
Battery Model / AI Estimators
     ↓
EKF / AI Results
     ↓
Hybrid Estimator
     ↓
SOC Output
     ↓
Evaluation
     ↓
Verification
```

---

# 10.8 Physical Architecture Baseline

The physical architecture maps the logical system into the project development environment.

The main physical elements are:

```text
PE-001 Dataset Repository
PE-002 MATLAB Environment
PE-003 Simulink Model
PE-004 Battery Model Implementation
PE-005 EKF Implementation
PE-006 AI Model Repository
PE-007 Hybrid Estimator Implementation
PE-008 Evaluation Scripts
PE-009 MIL Test Environment
PE-010 SIL Test Environment
PE-011 Verification Repository
PE-012 Project Configuration
```

The architecture is intended to support the complete development chain:

```text
Dataset
   ↓
MATLAB / Simulink
   ↓
Model Development
   ↓
Estimator Development
   ↓
Evaluation
   ↓
MIL
   ↓
SIL
   ↓
Verification Evidence
```

---

# 10.9 Architecture Decisions

The major decisions established during Phase 2 are:

| ID      | Decision                                           | Status   |
| ------- | -------------------------------------------------- | -------- |
| ADR-001 | MATLAB/Simulink as primary development environment | Approved |
| ADR-002 | MBSE/SysML for system definition                   | Approved |
| ADR-003 | Separate requirements, functions, and architecture | Approved |
| ADR-004 | Equivalent-circuit model as baseline candidate     | Open     |
| ADR-005 | EKF as model-based estimator                       | Approved |
| ADR-006 | Evaluate KNN, ANN, ANFIS, and Decision Tree        | Approved |
| ADR-007 | Independently evaluate baseline estimators         | Approved |
| ADR-008 | Common evaluation framework                        | Approved |
| ADR-009 | Keep hybrid architecture open initially            | Approved |
| ADR-010 | Isolate reference SOC from operational estimator   | Approved |
| ADR-011 | Separate dataset stages                            | Approved |
| ADR-012 | Git version control                                | Approved |
| ADR-013 | MIL before SIL                                     | Approved |
| ADR-014 | Requirement-to-verification traceability           | Approved |
| ADR-015 | Evidence-based hybrid selection                    | Open     |

---

# 10.10 Assumption Baseline

The main assumptions entering the next phase are:

| ID         | Assumption                                                | Status    |
| ---------- | --------------------------------------------------------- | --------- |
| ASSUMP-001 | A suitable battery dataset can be obtained                | To verify |
| ASSUMP-002 | Required measurement signals are available                | To verify |
| ASSUMP-003 | Dataset quality is sufficient for estimation              | To verify |
| ASSUMP-004 | Battery behavior can be represented by a suitable model   | To verify |
| ASSUMP-005 | AI methods can learn useful SOC relationships             | To verify |
| ASSUMP-006 | Required MATLAB/Simulink functionality is available       | To verify |
| ASSUMP-007 | MIL can be executed on the selected model                 | To verify |
| ASSUMP-008 | SIL can be executed on the selected software architecture | To verify |

These assumptions shall not be treated as verified results.

---

# 10.11 Open Decisions

The following decisions remain open:

### Dataset

* final dataset;
* dataset partition strategy;
* sampling characteristics;
* available measurement signals.

### Battery Model

* model order;
* parameter identification method;
* temperature dependence;
* OCV-SOC representation.

### Estimators

* EKF tuning;
* AI input feature set;
* AI hyperparameters;
* training configuration.

### Hybrid Estimator

* fusion architecture;
* input estimators;
* switching or fusion mechanism;
* final decision criteria.

### Verification

* exact MIL thresholds;
* exact SIL acceptance criteria;
* final test scenarios.

These decisions are intentionally deferred to the phases where appropriate evidence becomes available.

---

# 10.12 Requirements Traceability

The Phase 2 architecture provides the following high-level traceability:

```text
Requirement
    ↓
Use Case
    ↓
Function
    ↓
Logical Block
    ↓
Physical Element
    ↓
Verification Activity
```

Example:

```text
SOC Estimation Requirement
        ↓
SOC Estimation Use Case
        ↓
F-001 Estimate Battery SOC
        ↓
LB-001 SOC Estimation System
        ↓
PE-003 Simulink Model
        ↓
MIL / SIL Verification
```

The complete requirement matrix shall remain the authoritative source for individual requirement IDs.

---

# 10.13 Data Flow Baseline

The system data flow is:

```text
                  Raw Measurements
                         │
                         ▼
                 Data Processing
                         │
                         ▼
                Processed Data
                  │           │
                  │           │
                  ▼           ▼
            Battery Model   AI Models
                  │           │
                  ▼           │
                 EKF          │
                  │           │
                  └─────┬─────┘
                        ▼
                 Hybrid Estimator
                        │
                        ▼
                    SOC Output
                        │
                        ▼
                    Evaluation
                        ▲
                        │
                  Reference SOC
```

This structure prevents reference information from entering the estimator path.

---

# 10.14 Verification Strategy Baseline

The verification chain is:

```text
Requirement
    ↓
Verification Method
    ↓
Test Case
    ↓
Test Configuration
    ↓
Execution
    ↓
Measured Result
    ↓
Evidence
    ↓
Requirement Status
```

The project does not consider a requirement verified merely because an implementation exists.

Verification requires documented evidence.

---

# 10.15 Planned Verification Levels

The project will use multiple verification levels.

### Level 1 - Model Verification

Verify individual model components.

Examples:

* battery model behavior;
* estimator equations;
* preprocessing;
* interfaces.

### Level 2 - MIL

Verify the integrated model.

```text
Requirement
   ↓
Simulink Model
   ↓
MIL
   ↓
Result
```

### Level 3 - SIL

Verify the software realization.

```text
Requirement
   ↓
Software
   ↓
SIL
   ↓
Result
```

The exact tests and acceptance thresholds will be defined in later phases.

---

# 10.16 Phase 2 Acceptance Criteria

| ID          | Acceptance Criterion                        | Status              |
| ----------- | ------------------------------------------- | ------------------- |
| PH2-ACC-001 | System boundary defined                     | Complete            |
| PH2-ACC-002 | Major use cases defined                     | Complete            |
| PH2-ACC-003 | Functional decomposition established        | Complete            |
| PH2-ACC-004 | Logical architecture established            | Complete            |
| PH2-ACC-005 | Physical architecture established           | Complete            |
| PH2-ACC-006 | Architecture decisions documented           | Complete            |
| PH2-ACC-007 | Assumptions documented                      | Complete            |
| PH2-ACC-008 | Constraints documented                      | Complete            |
| PH2-ACC-009 | Open decisions documented                   | Complete            |
| PH2-ACC-010 | Requirement traceability defined            | Complete            |
| PH2-ACC-011 | Verification strategy defined               | Complete            |
| PH2-ACC-012 | No unsupported experimental results claimed | Complete            |
| PH2-ACC-013 | Dataset selected and validated              | Deferred to Phase 3 |
| PH2-ACC-014 | Battery model validated                     | Deferred to Phase 4 |
| PH2-ACC-015 | Estimators implemented and evaluated        | Deferred to Phase 5 |

The deferred items are not Phase 2 failures. They belong to later project phases.

---

# 10.17 Phase 2 Status

### Overall Status

**Architecture baseline established - pending repository/model synchronization.**

The system-level architecture is defined sufficiently to begin the dataset phase.

However, the following implementation artifacts still need to be synchronized with the Git repository:

* SysML model files;
* architecture diagrams;
* requirements matrix;
* traceability matrix;
* final repository directory structure;
* Phase 2 documentation files.

This document therefore represents the engineering baseline, not proof that every repository artifact has already been created or committed.

---

# 10.18 Phase 2 Baseline Statement

The project now has the following baseline:

```text
┌───────────────────────────────────────────────┐
│       HYBRID BATTERY SOC ESTIMATION          │
└───────────────────────┬───────────────────────┘
                        │
                  REQUIREMENTS
                        │
                        ▼
                    USE CASES
                        │
                        ▼
                   FUNCTIONS
                        │
                        ▼
              LOGICAL ARCHITECTURE
                        │
                        ▼
              PHYSICAL ARCHITECTURE
                        │
                        ▼
            ARCHITECTURE DECISIONS
                        │
                        ▼
              VERIFICATION PLAN
                        │
                        ▼
                  PHASE 3
                 DATASET
```

This is the principal output of Phase 2.

---

# 10.19 Phase 3 Entry Criteria

Before officially starting Phase 3, the following should be confirmed:

| ID           | Entry Criterion                                   |
| ------------ | ------------------------------------------------- |
| P3-ENTRY-001 | Phase 2 documents exist in the repository         |
| P3-ENTRY-002 | Phase 2 requirements are traceable                |
| P3-ENTRY-003 | System boundary is approved                       |
| P3-ENTRY-004 | Functional architecture is approved               |
| P3-ENTRY-005 | Logical architecture is approved                  |
| P3-ENTRY-006 | Physical architecture is approved                 |
| P3-ENTRY-007 | Open decisions relevant to Phase 3 are identified |
| P3-ENTRY-008 | Dataset selection criteria are available          |

---

# 10.20 Phase 3 Objectives

The next phase is:

**Phase 3 - Dataset**

The objectives are:

1. identify candidate battery datasets;
2. define dataset selection criteria;
3. evaluate available datasets;
4. select the primary dataset;
5. document dataset provenance;
6. inspect measurement signals;
7. determine sampling characteristics;
8. define data quality requirements;
9. define train/validation/test strategy;
10. prepare the selected dataset for later modeling.

The next engineering chain will be:

```text
Dataset Candidates
       ↓
Dataset Assessment
       ↓
Dataset Selection
       ↓
Data Quality Analysis
       ↓
Dataset Preparation
       ↓
Training / Validation / Test Split
       ↓
Phase 3 Baseline
```

---

# 10.21 Important Transition Rule

The project shall **not** begin battery model implementation using an arbitrary dataset simply because it is convenient.

The dataset must first satisfy the defined project requirements.

The selection shall consider at least:

* battery chemistry;
* cell or pack configuration;
* voltage measurements;
* current measurements;
* temperature measurements where required;
* reference SOC availability;
* sampling rate;
* operating conditions;
* charge/discharge coverage;
* data quality;
* documentation and provenance;
* suitability for model-based estimation;
* suitability for AI training;
* suitability for independent testing.

---

# 10.22 Phase 2 Lessons

The following engineering lessons are established as project rules:

### Lesson 1

Requirements should be defined before implementation.

### Lesson 2

Functions should be separated from implementation.

### Lesson 3

Model-based and data-driven estimators should remain independently testable.

### Lesson 4

Reference data must remain independent from operational estimator inputs.

### Lesson 5

The hybrid estimator should be selected from evidence rather than assumed in advance.

### Lesson 6

Configuration, data, models, code, and test results require traceability.

### Lesson 7

A passing simulation result is not automatically a verified requirement.

---

# 10.23 Phase 2 Final Checklist

### System Definition

* [x] System boundary defined
* [x] System purpose defined
* [x] Major stakeholders and interactions identified
* [x] Main inputs identified
* [x] Main outputs identified

### Functional Model

* [x] Top-level function defined
* [x] Major subfunctions defined
* [x] Estimator functions defined
* [x] Evaluation functions defined
* [x] Verification function defined

### Architecture

* [x] Logical blocks defined
* [x] Logical interfaces defined
* [x] Physical elements defined
* [x] Physical interfaces defined
* [x] Functional allocation defined

### Engineering Control

* [x] Architecture decisions recorded
* [x] Assumptions recorded
* [x] Constraints recorded
* [x] Open decisions recorded
* [x] Traceability defined
* [x] Verification strategy defined

### Deferred Work

* [ ] Dataset selection
* [ ] Battery model implementation
* [ ] EKF implementation
* [ ] AI model training
* [ ] Estimator comparison
* [ ] Hybrid estimator implementation
* [ ] MIL execution
* [ ] SIL execution

---

# 10.24 Phase 2 Conclusion

Phase 2 establishes the MBSE architecture baseline for the Hybrid Battery SOC Estimation System.

The system has been transformed from a collection of project objectives into a structured engineering model:

```text
Problem
  ↓
Requirements
  ↓
Use Cases
  ↓
Functions
  ↓
Logical Architecture
  ↓
Physical Architecture
  ↓
Architecture Decisions
```

The architecture is now sufficiently defined to support the next activity: **dataset selection and assessment**.

No implementation result, estimator performance result, MIL result, or SIL result is claimed at this stage.

---

# 10.25 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm?utm_source=chatgpt.com)

### [MBSE-02] International Council on Systems Engineering

**Organization:** INCOSE

[INCOSE](https://www.incose.org/?utm_source=chatgpt.com)

### [MATLAB-01] MathWorks

**Organization:** MathWorks

[MATLAB and Simulink - MathWorks](https://www.mathworks.com/?utm_source=chatgpt.com)
