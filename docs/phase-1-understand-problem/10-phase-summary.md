# Phase 1 Summary

**Document:** Phase 1 Summary
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-10
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Branch:** `feature/phase-1`
**Status:** Draft - Phase Closure Review

---

## 10.1 Purpose

This document summarizes the results of Phase 1 - Understand the Problem.

The purpose of this phase was to establish a clear engineering baseline before beginning detailed MBSE modeling and implementation.

Phase 1 establishes:

* the project context;
* the problem definition;
* the battery and SOC concepts;
* candidate estimation methods;
* the system boundary;
* project objectives;
* scope and limitations;
* dataset requirements;
* initial requirements and acceptance criteria.

Phase 1 does not include implementation of the final estimators or experimental performance results.

---

# 10.2 Phase 1 Objective

The objective of Phase 1 was to answer the following questions:

1. What problem is the project solving?
2. Why is SOC estimation important?
3. What is the system being developed?
4. Which estimation approaches will be considered?
5. What data does the system require?
6. What are the project objectives?
7. What is inside and outside the project scope?
8. What constraints and limitations exist?
9. What requirements must the system satisfy?
10. What information is required before entering Phase 2?

---

# 10.3 Phase 1 Deliverables

The following documents form the Phase 1 baseline.

| ID     | Document               | Status   |
| ------ | ---------------------- | -------- |
| PH1-01 | Project Overview       | Complete |
| PH1-02 | Problem Statement      | Complete |
| PH1-03 | Lithium-Ion Battery    | Complete |
| PH1-04 | State of Charge        | Complete |
| PH1-05 | SOC Estimation Methods | Complete |
| PH1-06 | System Definition      | Complete |
| PH1-07 | Project Objectives     | Complete |
| PH1-08 | Scope and Limitations  | Complete |
| PH1-09 | Dataset Requirements   | Complete |
| PH1-10 | Phase Summary          | Current  |

Expected repository structure:

```text
docs/
└── phase-1-understand-problem/
    ├── 01-project-overview.md
    ├── 02-problem-statement.md
    ├── 03-lithium-ion-battery.md
    ├── 04-state-of-charge.md
    ├── 05-soc-estimation-methods.md
    ├── 06-system-definition.md
    ├── 07-project-objectives.md
    ├── 08-scope-and-limitations.md
    ├── 09-dataset-requirements.md
    └── 10-phase-summary.md
```

---

# 10.4 Project Baseline

The project baseline established during Phase 1 is:

### Project

**Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle**

### Primary problem

Estimate the State of Charge of a Li-ion battery using a combination of model-based and data-driven methods.

### Model-based estimator

**Extended Kalman Filter (EKF)**

### Data-driven estimators

* KNN
* ANN
* ANFIS
* Decision Tree

### Hybrid approach

A hybrid SOC estimator will be developed after individual estimator evaluation.

The exact hybrid architecture remains open.

### Development environment

* MATLAB
* Simulink
* SysML / MBSE tools

### Verification approach

* Model-in-the-Loop
* Software-in-the-Loop

### Primary target

Battery SOC estimation.

### Excluded primary targets

* SOH
* SOP
* RUL
* complete BMS development
* cell balancing
* thermal management
* vehicle control
* HIL

---

# 10.5 Problem Definition

The project addresses the problem of estimating Li-ion battery SOC from measurable battery information.

SOC is not directly measurable in normal operation and must be estimated using available measurements and models.

The project therefore investigates both:

1. model-based estimation using an EKF;
2. data-driven estimation using machine-learning methods.

The objective is not simply to identify the estimator with the smallest numerical error.

The project also evaluates:

* model suitability;
* data requirements;
* estimator behavior;
* computational considerations;
* traceability;
* verification;
* applicability within the validated operating range.

---

# 10.6 System Boundary

The system boundary established in Phase 1 is:

```text
              Battery Measurements
          ┌────────┬────────┬─────────┐
          │        │        │         │
          ▼        ▼        ▼         ▼
       Current   Voltage  Temp.      Time
          │        │        │         │
          └────────┴────────┴─────────┘
                       │
                       ▼
             ┌───────────────────┐
             │ SOC Estimation     │
             │ System             │
             │                   │
             │ EKF               │
             │ KNN               │
             │ ANN               │
             │ ANFIS             │
             │ Decision Tree     │
             │ Hybrid Estimator  │
             └─────────┬─────────┘
                       │
                       ▼
                Estimated SOC
```

The detailed architecture will be developed during Phase 2.

---

# 10.7 Core Inputs and Outputs

## Inputs

The primary system inputs are:

* battery current;
* battery terminal voltage;
* temperature where required;
* time or sampling information.

## Output

The primary output is:

* estimated SOC.

The exact interfaces will be defined through the SysML model.

---

# 10.8 Estimation Strategy

The planned development sequence is:

```text
Battery Data
     │
     ▼
Data Analysis
     │
     ▼
Battery Model
     │
     ├───────────────┐
     ▼               ▼
    EKF          AI Estimators
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
       KNN         ANN        ANFIS
                    │
                    ▼
               Decision Tree
        │
        └───────────┬───────────┘
                    ▼
             Estimator Evaluation
                    │
                    ▼
             Hybrid Architecture
                    │
                    ▼
             MIL / SIL Verification
```

This sequence is a project plan and does not constitute evidence that any estimator will achieve a particular performance level.

---

# 10.9 Dataset Baseline

The dataset has not yet been selected.

The following requirements have been established:

* current data;
* voltage data;
* time information;
* documented SOC reference or sufficient information to establish one;
* traceable data provenance;
* documented measurement units;
* sufficient data quality;
* suitable operating conditions;
* compatibility with battery model development;
* compatibility with EKF estimation;
* compatibility with AI training and evaluation.

Temperature is strongly preferred.

The final dataset selection will occur during Phase 3.

---

# 10.10 Scope Baseline

The project includes:

* requirements engineering;
* MBSE;
* SysML;
* battery data analysis;
* battery modeling;
* EKF;
* KNN;
* ANN;
* ANFIS;
* Decision Tree;
* hybrid SOC estimation;
* MATLAB/Simulink;
* estimator evaluation;
* MIL;
* SIL;
* traceability.

The project excludes:

* complete BMS;
* battery hardware development;
* cell balancing;
* thermal management;
* vehicle control;
* SOH estimation;
* SOP estimation;
* RUL prediction;
* HIL;
* production BMS firmware.

---

# 10.11 Requirements Baseline

Phase 1 established the initial requirement categories.

```text
Requirements
│
├── System Requirements
│
├── Functional Requirements
│
├── Non-Functional Requirements
│
├── Performance Requirements
│
├── Dataset Requirements
│
├── MBSE Requirements
│
└── Verification Requirements
```

The formal requirements baseline will be consolidated before or during the transition to Phase 2.

Each requirement should receive a unique identifier.

---

# 10.12 Requirement Identification Scheme

The following preliminary prefixes are established:

| Prefix   | Meaning                                 |
| -------- | --------------------------------------- |
| SYS-REQ  | System requirement                      |
| FUNC-REQ | Functional requirement                  |
| NFR-REQ  | Non-functional requirement              |
| PERF-REQ | Performance requirement                 |
| DATA-REQ | Dataset requirement                     |
| MBSE-REQ | MBSE requirement                        |
| VV-REQ   | Verification and validation requirement |
| HYB-REQ  | Hybrid estimator requirement            |
| BAT-REQ  | Battery model requirement               |
| EST-REQ  | Estimator requirement                   |

The numbering structure may be expanded during the formal requirements baseline.

---

# 10.13 Traceability Baseline

The project will maintain the following traceability chain:

```text
Stakeholder Need
       │
       ▼
Project Objective
       │
       ▼
System Requirement
       │
       ▼
Functional Requirement
       │
       ▼
System Function
       │
       ▼
System Element
       │
       ▼
Implementation
       │
       ▼
Verification Test
       │
       ▼
Evidence
```

This structure will be developed further in Phase 2.

---

# 10.14 Key Engineering Decisions

## DEC-PH1-001 - Hybrid Estimation

A hybrid estimator will be investigated after individual estimators have been evaluated.

**Reason:** The project should use experimental evidence to justify the hybrid architecture.

---

## DEC-PH1-002 - EKF

An Extended Kalman Filter will be included as the primary model-based estimator.

**Reason:** EKF provides a suitable model-based framework for estimating battery states from nonlinear battery measurements.

---

## DEC-PH1-003 - AI Methods

The baseline AI methods are:

* KNN;
* ANN;
* ANFIS;
* Decision Tree.

**Reason:** These methods provide different levels of model complexity and learning behavior, allowing meaningful comparison.

---

## DEC-PH1-004 - MATLAB/Simulink

MATLAB/Simulink is the primary development environment.

**Reason:** It supports numerical analysis, battery modeling, machine learning, Kalman filtering, simulation, and Model-Based Design workflows.

---

## DEC-PH1-005 - MBSE

The project will use SysML to represent system requirements, structure, behavior, and traceability.

**Reason:** The project is intended to demonstrate an MBSE development workflow rather than only algorithm implementation.

---

## DEC-PH1-006 - MIL and SIL

MIL and SIL are part of the baseline verification strategy.

**Reason:** These stages provide a structured path from system models to software implementation.

---

## DEC-PH1-007 - Dataset Selection

The dataset will be selected using predefined technical and traceability criteria.

**Reason:** Dataset characteristics directly affect estimator validity.

---

# 10.15 Open Items

The following items remain unresolved at the end of Phase 1.

| ID       | Open Item                        | Planned Phase |
| -------- | -------------------------------- | ------------- |
| OPEN-001 | Final requirements baseline      | Phase 2       |
| OPEN-002 | SysML modeling tool selection    | Phase 2       |
| OPEN-003 | Final system architecture        | Phase 2       |
| OPEN-004 | Dataset selection                | Phase 3       |
| OPEN-005 | Dataset preprocessing method     | Phase 3       |
| OPEN-006 | Battery model structure          | Phase 4       |
| OPEN-007 | Battery parameter identification | Phase 4       |
| OPEN-008 | AI feature set                   | Phase 5       |
| OPEN-009 | AI hyperparameter strategy       | Phase 5       |
| OPEN-010 | EKF configuration                | Phase 5       |
| OPEN-011 | Performance thresholds           | Phase 6       |
| OPEN-012 | Hybrid architecture              | Phase 7       |
| OPEN-013 | MIL test cases                   | Phase 8       |
| OPEN-014 | SIL implementation details       | Phase 9       |

Open items are not project failures.

They represent decisions that depend on information produced in later phases.

---

# 10.16 Items That Must Not Be Assumed

The following have intentionally not been fixed:

* final dataset;
* final battery chemistry;
* battery model order;
* EKF covariance values;
* AI hyperparameters;
* AI feature vector;
* hybrid architecture;
* numerical SOC accuracy;
* final performance threshold;
* final computational performance;
* generalization capability.

These items must be supported by analysis, implementation, or testing before being treated as project results.

---

# 10.17 Phase 1 Risks

| Risk ID   | Risk                                            | Impact | Mitigation                                        |
| --------- | ----------------------------------------------- | ------ | ------------------------------------------------- |
| R-PH1-001 | Dataset lacks suitable SOC reference            | High   | Compare datasets before selection                 |
| R-PH1-002 | Dataset operating range is limited              | High   | Document validation boundary                      |
| R-PH1-003 | Battery model is insufficiently accurate        | High   | Perform model identification and validation       |
| R-PH1-004 | AI model overfits                               | High   | Separate train/validation/test data               |
| R-PH1-005 | Data leakage                                    | High   | Use experiment/cycle-aware partitioning           |
| R-PH1-006 | Hybrid estimator provides no meaningful benefit | Medium | Require evidence before adoption                  |
| R-PH1-007 | Scope expands beyond SOC estimation             | Medium | Apply scope-change control                        |
| R-PH1-008 | Tool limitations                                | Medium | Confirm MATLAB/Simulink capabilities early        |
| R-PH1-009 | Insufficient temperature coverage               | Medium | Select dataset with suitable conditions           |
| R-PH1-010 | Requirements are not traceable                  | High   | Establish requirement IDs and traceability matrix |

---

# 10.18 Phase 1 Exit Criteria

Phase 1 can be considered complete when the following conditions are satisfied.

### EC-PH1-001

The project problem is clearly defined.

### EC-PH1-002

The system boundary is documented.

### EC-PH1-003

Project objectives are established.

### EC-PH1-004

Project scope and exclusions are documented.

### EC-PH1-005

Dataset selection criteria are established.

### EC-PH1-006

The primary estimation methods are identified.

### EC-PH1-007

The verification strategy is defined at a high level.

### EC-PH1-008

Initial requirements are identified.

### EC-PH1-009

Open engineering decisions are documented.

### EC-PH1-010

Phase 2 entry conditions are defined.

---

# 10.19 Phase 2 Entry Criteria

Before beginning detailed Phase 2 work, the following baseline should be accepted:

```text
Phase 1 Baseline
      │
      ├── Problem defined
      ├── Scope defined
      ├── Objectives defined
      ├── System boundary defined
      ├── Estimation methods identified
      ├── Dataset requirements defined
      ├── Initial requirements defined
      └── Open decisions documented
                     │
                     ▼
              PHASE 2 ENTRY
                     │
                     ▼
              MBSE / SysML
```

Phase 2 will transform the Phase 1 textual definition into a structured system model.

---

# 10.20 Phase 2 Planned Activities

Phase 2 will focus on:

1. requirements formalization;
2. stakeholder and system context;
3. SysML requirement modeling;
4. system use cases;
5. system structure;
6. system interfaces;
7. functional decomposition;
8. system behavior;
9. system states;
10. initial parametric relationships;
11. requirements traceability;
12. MBSE baseline review.

The detailed Phase 2 deliverables will be defined when Phase 2 begins.

---

# 10.21 Phase 1 Deliverable Quality Check

| Quality Criterion                     | Status   |
| ------------------------------------- | -------- |
| Problem clearly stated                | Complete |
| Technical context established         | Complete |
| SOC concept defined                   | Complete |
| Estimation methods identified         | Complete |
| System boundary established           | Complete |
| Objectives established                | Complete |
| Scope established                     | Complete |
| Limitations established               | Complete |
| Dataset requirements established      | Complete |
| Traceability concept established      | Complete |
| Requirements categories established   | Complete |
| Experimental results claimed          | No       |
| Unsupported performance claims        | No       |
| Dataset prematurely selected          | No       |
| Hybrid architecture prematurely fixed | No       |

---

# 10.22 Phase 1 Baseline Statement

The Phase 1 baseline establishes the following engineering position:

> The project will develop and evaluate a hybrid Li-ion battery SOC estimation system using an Extended Kalman Filter and selected AI-based estimators within an MBSE and Model-Based Design workflow. The system will be developed using MATLAB/Simulink, evaluated using documented battery data, and verified through MIL and SIL activities. The project scope is limited to SOC estimation and does not include complete BMS development or production hardware.

This statement represents the current project baseline and may only be changed through documented scope or requirements changes.

---

# 10.23 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm)

---

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html)

---

### [DATA-REF-01] NASA Ames Research Center

**Organization:** NASA

[NASA Prognostics Center of Excellence Data Set Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)

---

### [DATA-REF-02] CALCE, University of Maryland

**Organization:** University of Maryland

[CALCE Battery Research Group](https://calce.umd.edu/batteries)

---

### [EST-01] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 1. Background
**Publication:** Journal of Power Sources
**Year:** 2004

DOI: 10.1016/j.jpowsour.2004.02.031

---

### [EST-02] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 2. Modeling and identification
**Publication:** Journal of Power Sources
**Year:** 2004

DOI: 10.1016/j.jpowsour.2004.02.032

---

# 10.24 Phase Status

| Item                 | Status                           |
| -------------------- | -------------------------------- |
| Phase                | Phase 1 - Understand the Problem |
| Release              | v0.1.0 - Requirement Analysis    |
| Branch               | `feature/phase-1`                |
| Problem definition   | Complete                         |
| Project objectives   | Complete                         |
| Scope                | Complete                         |
| Dataset criteria     | Complete                         |
| Initial requirements | Complete                         |
| Phase summary        | Complete                         |
| Dataset selection    | Phase 3                          |
| SysML modeling       | Phase 2                          |
| Implementation       | Later phases                     |
| Experimental results | Not yet available                |
| Phase 1 closure      | Ready for review                 |

---

# 10.25 Phase 1 Conclusion

Phase 1 has established the foundation for the project.

The problem, objectives, system boundary, scope, limitations, estimation methods, dataset criteria, and initial requirements have been defined.

The project can now progress to **Phase 2 - MBSE / SysML**, where these definitions will be transformed into a structured system model.

No estimator performance is claimed at this stage.

The next phase should begin only after the Phase 1 baseline is reviewed and accepted.
