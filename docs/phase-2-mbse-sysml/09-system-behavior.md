# Architecture Decisions

**Document:** Architecture Decisions
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-09
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 9.1 Purpose

This document records the engineering decisions that define the architecture of the Hybrid Battery SOC Estimation System.

Architecture decisions are recorded explicitly so that the project can distinguish between:

* established requirements;
* engineering decisions;
* assumptions;
* constraints;
* open decisions;
* experimental results.

No experimental result is claimed in this document.

---

# 9.2 Decision Classification

The project uses the following classification:

| Classification | Meaning                                         |
| -------------- | ----------------------------------------------- |
| Requirement    | Something the system must satisfy               |
| Decision       | An approved engineering choice                  |
| Assumption     | A condition accepted temporarily until verified |
| Constraint     | A condition limiting the solution space         |
| Open Decision  | A decision requiring future evidence            |
| Result         | Evidence obtained from an experiment or test    |

The distinction is important for maintaining engineering traceability.

---

# 9.3 Architecture Decision Summary

| ID      | Decision                                                          | Status   |
| ------- | ----------------------------------------------------------------- | -------- |
| ADR-001 | Use MATLAB/Simulink as primary development environment            | Approved |
| ADR-002 | Use MBSE/SysML as the system-definition framework                 | Approved |
| ADR-003 | Separate requirements, functions, and architecture                | Approved |
| ADR-004 | Use an equivalent-circuit battery model as the baseline candidate | Open     |
| ADR-005 | Use EKF as the model-based SOC estimator                          | Approved |
| ADR-006 | Evaluate multiple AI estimators                                   | Approved |
| ADR-007 | Keep AI estimators independently evaluable                        | Approved |
| ADR-008 | Use a common evaluation framework                                 | Approved |
| ADR-009 | Keep the hybrid architecture open until baseline evaluation       | Approved |
| ADR-010 | Separate reference SOC from operational estimator inputs          | Approved |
| ADR-011 | Separate raw, processed, training, validation, and test data      | Approved |
| ADR-012 | Use Git for version control                                       | Approved |
| ADR-013 | Perform MIL before SIL                                            | Approved |
| ADR-014 | Maintain traceability between requirements and verification       | Approved |
| ADR-015 | Define final hybrid method from experimental evidence             | Open     |

---

# 9.4 ADR-001 - MATLAB/Simulink as Primary Development Environment

### Decision

MATLAB and Simulink are the primary development environment for the project.

### Status

**Approved**

### Reason

The project requires:

* numerical computation;
* battery model development;
* parameter estimation;
* EKF implementation;
* AI model development;
* simulation;
* performance evaluation;
* MIL;
* SIL.

MATLAB and Simulink provide an integrated environment suitable for these activities.

### Consequence

The project implementation and model artifacts should remain compatible with the selected MATLAB/Simulink environment.

### Verification

The actual MATLAB and toolbox versions shall be recorded before formal testing.

### Reference

[MATLAB-01] MathWorks, MATLAB and Simulink.

[MathWorks - MATLAB and Simulink](https://www.mathworks.com/?utm_source=chatgpt.com)

---

# 9.5 ADR-002 - MBSE/SysML as System Definition Framework

### Decision

The project uses MBSE principles and SysML-based modeling to define system requirements, functions, architecture, and traceability.

### Status

**Approved**

### Reason

The project is intended to demonstrate a structured engineering process rather than only algorithm implementation.

MBSE provides a method for connecting:

```text id="x6z8qt"
Requirements
    ↓
Use Cases
    ↓
Functions
    ↓
Architecture
    ↓
Implementation
    ↓
Verification
```

### Consequence

The repository shall maintain MBSE documentation alongside implementation artifacts.

### Reference

[MBSE-01] Object Management Group, Systems Modeling Language.

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm?utm_source=chatgpt.com)

---

# 9.6 ADR-003 - Separation of Requirements, Functions, and Architecture

### Decision

Requirements, functional decomposition, logical architecture, and physical architecture shall remain separate engineering artifacts.

### Status

**Approved**

### Reason

This prevents implementation details from being treated as requirements.

The project structure is:

```text id="t8k7p1"
Requirements
    ↓
Functions
    ↓
Logical Architecture
    ↓
Physical Architecture
```

### Consequence

A change to an implementation detail should not automatically change the requirement unless the requirement itself changes.

---

# 9.7 ADR-004 - Equivalent-Circuit Battery Model

### Decision

An equivalent-circuit battery model is selected as the baseline candidate for model-based SOC estimation.

### Status

**Open**

### Reason

An equivalent-circuit model can provide a practical relationship between:

* current;
* SOC;
* terminal voltage;
* internal electrical dynamics.

This makes it suitable for model-based estimation methods such as EKF.

### Open Parameters

The following remain to be determined:

* model order;
* number of RC branches;
* parameter identification method;
* temperature dependency;
* OCV-SOC relationship;
* parameter variation with SOC;
* parameter variation with temperature.

### Consequence

The final battery model cannot be considered approved until model identification and validation are completed.

---

# 9.8 ADR-005 - EKF as Model-Based Baseline

### Decision

The Extended Kalman Filter is the baseline model-based SOC estimator.

### Status

**Approved**

### Reason

The EKF provides a state-estimation framework suitable for nonlinear battery models.

The estimator can combine:

* model prediction;
* measured voltage;
* current;
* uncertainty information.

### Consequence

The battery model shall provide the state and measurement relationships required by the EKF.

### Open Parameters

The following require later identification or tuning:

* initial SOC;
* initial covariance;
* process noise covariance;
* measurement noise covariance;
* state-transition model;
* measurement model.

---

# 9.9 ADR-006 - Multiple AI Estimators

### Decision

The project shall evaluate:

* KNN;
* ANN;
* ANFIS;
* Decision Tree.

### Status

**Approved**

### Reason

The project objective is not only to implement one AI method but to evaluate different data-driven approaches under common conditions.

### Consequence

Each AI method must be independently trainable and evaluable.

---

# 9.10 ADR-007 - Independent AI Evaluation

### Decision

Each AI estimator shall produce an independently measurable SOC estimate.

### Status

**Approved**

### Reason

Independent evaluation is required for a fair comparison.

The architecture therefore follows:

```text id="d0c4jm"
Same Test Data
      │
 ┌────┼────┬────┬────┐
 ↓    ↓    ↓    ↓    ↓
EKF  KNN  ANN ANFIS DT
 │    │    │    │    │
 └────┴────┴────┴────┘
           ↓
       Evaluation
```

### Consequence

Estimator-specific results must remain traceable.

---

# 9.11 ADR-008 - Common Evaluation Framework

### Decision

All baseline estimators shall be evaluated using the same evaluation framework and common test conditions.

### Status

**Approved**

### Reason

Using different evaluation procedures could make the comparison invalid.

### Evaluation Inputs

* estimated SOC;
* reference SOC;
* synchronized timestamps;
* test condition metadata.

### Candidate Metrics

[
MAE =
\frac{1}{N}
\sum_{k=1}^{N}|SOC_{ref,k}-\widehat{SOC}_k|
]

[
RMSE =
\sqrt{
\frac{1}{N}
\sum_{k=1}^{N}
(SOC_{ref,k}-\widehat{SOC}_k)^2
}
]

The final metric set shall be approved before formal comparison.

---

# 9.12 ADR-009 - Hybrid Architecture Remains Open

### Decision

The final hybrid architecture shall not be fixed before evaluating the baseline estimators.

### Status

**Approved**

### Reason

The project should use experimental evidence to determine which estimator outputs or characteristics are useful for hybridization.

### Possible Future Strategies

Potential strategies include:

* weighted fusion;
* estimator switching;
* residual correction;
* rule-based fusion;
* learned fusion.

These are candidate approaches, not approved implementation decisions.

### Consequence

The hybrid subsystem remains architecturally flexible during the baseline estimator phase.

---

# 9.13 ADR-010 - Reference SOC Isolation

### Decision

Reference SOC shall be used by the evaluation and verification framework and shall not directly drive the operational estimator.

### Status

**Approved**

### Reason

Using reference SOC as an estimator input would invalidate the evaluation.

### Architecture

```text id="d6m9yz"
             Measurements
                  │
                  ▼
              Estimator
                  │
                  ▼
             Estimated SOC
                  │
                  ▼
              Evaluation
                  ▲
                  │
             Reference SOC
```

The reference SOC and estimated SOC meet only within the evaluation context.

---

# 9.14 ADR-011 - Dataset Separation

### Decision

The project shall distinguish between:

* raw data;
* processed data;
* training data;
* validation data;
* test data.

### Status

**Approved**

### Reason

This provides data lineage and reduces the risk of accidental data leakage.

### Data Flow

```text id="m4h8w2"
Raw Data
   ↓
Processing
   ↓
Processed Data
   ├── Training
   ├── Validation
   └── Test
```

### Consequence

The exact split strategy shall be defined during Phase 3.

---

# 9.15 ADR-012 - Git Version Control

### Decision

Git is the version-control mechanism for source code, models, documentation, configuration, and appropriate project artifacts.

### Status

**Approved**

### Branch Structure

```text id="3r8z1n"
main
  │
  └── develop
       │
       ├── feature/phase-1
       ├── feature/phase-2
       ├── feature/phase-3
       └── ...
```

### Current Phase

```text id="8n1d4c"
feature/phase-2
```

### Reason

Version control provides:

* history;
* controlled changes;
* collaboration;
* traceability;
* rollback;
* release management.

---

# 9.16 ADR-013 - MIL Before SIL

### Decision

Model-in-the-Loop testing shall precede Software-in-the-Loop testing.

### Status

**Approved**

### Reason

MIL provides an earlier verification stage for the system model.

Potential progression:

```text id="5b7w2a"
Requirements
    ↓
Model
    ↓
MIL
    ↓
Software Implementation
    ↓
SIL
```

### Consequence

A stable and verified model baseline should exist before the SIL activity.

---

# 9.17 ADR-014 - Requirement Verification Traceability

### Decision

Every verifiable requirement shall be associated with a verification method and evidence.

### Status

**Approved**

### Verification Chain

```text id="q3n8hf"
Requirement
    ↓
Verification Method
    ↓
Test Case
    ↓
Execution
    ↓
Evidence
    ↓
Requirement Status
```

### Verification Methods

The project may use:

* inspection;
* analysis;
* simulation;
* test;
* comparison.

The method shall be selected according to the requirement.

---

# 9.18 ADR-015 - Evidence-Based Hybrid Selection

### Decision

The final hybrid estimator architecture shall be selected based on experimental evaluation of the baseline estimators.

### Status

**Open**

### Reason

Selecting a hybrid architecture before measuring the baseline methods would introduce an unsupported design assumption.

### Required Evidence

Before the decision is closed, the project should have:

* baseline estimator results;
* common test conditions;
* error metrics;
* robustness analysis;
* computational considerations;
* clear justification for the selected hybrid method.

---

# 9.19 Decision Dependencies

The major dependencies are:

```text id="y4k9pc"
Dataset Selection
       ↓
Battery Model Selection
       ↓
EKF Configuration
       ↓
AI Training
       ↓
Baseline Evaluation
       ↓
Hybrid Architecture Selection
       ↓
MIL
       ↓
SIL
```

A decision at a later stage shall not be treated as final before its prerequisite evidence exists.

---

# 9.20 Open Decision Register

| ID      | Open Decision                           | Required Evidence       | Planned Phase |
| ------- | --------------------------------------- | ----------------------- | ------------- |
| ODR-001 | Final dataset                           | Dataset assessment      | Phase 3       |
| ODR-002 | Dataset partition strategy              | Dataset characteristics | Phase 3       |
| ODR-003 | Battery model order                     | Model validation        | Phase 4       |
| ODR-004 | Battery parameter identification method | Identification study    | Phase 4       |
| ODR-005 | EKF tuning                              | Estimator evaluation    | Phase 5       |
| ODR-006 | AI feature set                          | Feature analysis        | Phase 5       |
| ODR-007 | AI hyperparameters                      | Validation results      | Phase 5       |
| ODR-008 | Final evaluation metrics                | Evaluation plan         | Phase 6       |
| ODR-009 | Hybrid strategy                         | Baseline results        | Phase 7       |
| ODR-010 | MIL test thresholds                     | Verification analysis   | Phase 8       |
| ODR-011 | SIL implementation strategy             | Software architecture   | Phase 9       |

---

# 9.21 Assumption Register

| ID         | Assumption                                                             | Verification Activity |
| ---------- | ---------------------------------------------------------------------- | --------------------- |
| ASSUMP-001 | Suitable battery dataset can be obtained                               | Phase 3               |
| ASSUMP-002 | Dataset contains sufficient measurement information                    | Phase 3               |
| ASSUMP-003 | Battery behavior can be represented sufficiently by the selected model | Phase 4               |
| ASSUMP-004 | EKF can estimate SOC using the selected model                          | Phase 5               |
| ASSUMP-005 | AI estimators can learn useful SOC relationships                       | Phase 5               |
| ASSUMP-006 | MATLAB/Simulink environment supports the required implementation       | Phase 2/5             |
| ASSUMP-007 | MIL can be executed using the selected model                           | Phase 8               |
| ASSUMP-008 | SIL can be executed using the selected software architecture           | Phase 9               |

---

# 9.22 Architecture Constraints Register

| ID      | Constraint                                                             |
| ------- | ---------------------------------------------------------------------- |
| CON-001 | Requirements must remain traceable                                     |
| CON-002 | Reference SOC must remain outside the operational estimator path       |
| CON-003 | Training and test data must remain separated                           |
| CON-004 | Baseline estimators must be independently evaluable                    |
| CON-005 | Experimental results must not be fabricated                            |
| CON-006 | Project artifacts must remain version controlled where appropriate     |
| CON-007 | Architecture decisions must be documented                              |
| CON-008 | Later implementation choices must remain traceable to the architecture |

---

# 9.23 Decision Traceability

| Decision | Requirement / Objective | Architecture Artifact             |
| -------- | ----------------------- | --------------------------------- |
| ADR-001  | Toolchain requirement   | Physical Architecture             |
| ADR-002  | MBSE methodology        | Requirements + SysML Model        |
| ADR-003  | Traceability            | Functional + Logical Architecture |
| ADR-004  | Battery modeling        | Battery Model                     |
| ADR-005  | Model-based estimator   | EKF Block                         |
| ADR-006  | AI comparison           | AI Estimator Suite                |
| ADR-007  | Fair comparison         | Evaluation Architecture           |
| ADR-008  | Performance evaluation  | Evaluation System                 |
| ADR-009  | Hybrid estimation       | Hybrid Estimator                  |
| ADR-010  | Evaluation integrity    | Evaluation System                 |
| ADR-011  | Dataset management      | Physical Architecture             |
| ADR-012  | Configuration control   | Repository                        |
| ADR-013  | Verification strategy   | MIL/SIL Architecture              |
| ADR-014  | V&V traceability        | Verification System               |
| ADR-015  | Hybrid selection        | Phase 7 Architecture              |

---

# 9.24 Decision Review Rules

An architecture decision may be considered closed only when:

1. its required evidence exists;
2. the evidence is documented;
3. the decision is traceable;
4. the consequences are understood;
5. the decision is reflected in the relevant architecture artifacts.

An open decision shall not be presented as a completed project result.

---

# 9.25 Phase 2 Architecture Baseline

The current baseline can be summarized as:

```text id="9k7v2r"
                 SYSTEM
                    │
          ┌─────────┴─────────┐
          │                   │
   Data Processing       Configuration
          │
          ▼
     Battery Model
          │
          ▼
         EKF
          │
          ├──────────────┐
          │              │
          ▼              ▼
      AI Suite       Hybrid Estimator
          │              │
          └───────┬──────┘
                  ▼
              SOC Output
                  │
                  ▼
              Evaluation
                  │
                  ▼
            Verification
```

This is the approved architectural direction at the end of the current Phase 2 baseline.

It does not represent final implementation.

---

# 9.26 Acceptance Criteria

| ID          | Criterion                                            |
| ----------- | ---------------------------------------------------- |
| ADR-ACC-001 | Major architecture decisions are documented          |
| ADR-ACC-002 | Decision status is identified                        |
| ADR-ACC-003 | Open decisions are explicitly recorded               |
| ADR-ACC-004 | Assumptions are separated from decisions             |
| ADR-ACC-005 | Constraints are recorded                             |
| ADR-ACC-006 | Decisions have engineering reasons                   |
| ADR-ACC-007 | Decisions are traceable to architecture              |
| ADR-ACC-008 | Future decision dependencies are documented          |
| ADR-ACC-009 | No experimental results are claimed without evidence |
| ADR-ACC-010 | Phase 2 architectural baseline is clearly defined    |

---

# 9.27 Next Activity

The final Phase 2 document is:

**`10-phase-summary.md`**

That document will consolidate:

* requirements;
* use cases;
* functional decomposition;
* logical architecture;
* physical architecture;
* architecture decisions;
* assumptions;
* constraints;
* open decisions;
* traceability;
* Phase 2 acceptance status.

After the Phase 2 summary is accepted, the project can move to **Phase 3 - Dataset**.

---

# 9.28 References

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
