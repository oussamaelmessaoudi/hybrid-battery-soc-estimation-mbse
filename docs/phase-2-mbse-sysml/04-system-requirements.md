# System Requirements

**Document:** System Requirements
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-04
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft - Requirements Baseline

---

## 4.1 Purpose

This document establishes the formal system requirements for the Hybrid Battery SOC Estimation System.

The requirements are derived from:

* Phase 1 project objectives;
* stakeholder needs;
* system context;
* project scope;
* dataset requirements;
* planned verification strategy.

The requirements provide the baseline for:

* SysML requirements modeling;
* functional decomposition;
* logical architecture;
* estimator development;
* battery model development;
* verification and validation.

---

# 4.2 Requirement Principles

Each requirement should be:

* uniquely identifiable;
* clear;
* necessary;
* testable where practical;
* traceable;
* consistent with project scope;
* free from implementation details unless implementation is itself required.

The project shall distinguish between:

**Requirement:** What the system must do or satisfy.

**Implementation decision:** How the system will achieve it.

**Verification:** How compliance will be demonstrated.

**Result:** Evidence obtained after execution of the implementation and tests.

---

# 4.3 Requirement Hierarchy

The requirement hierarchy is:

```text
Project Requirements
│
├── System Requirements
│
├── Functional Requirements
│
├── Non-Functional Requirements
│
├── Performance Requirements
│
├── Battery Model Requirements
│
├── Estimator Requirements
│
├── Hybrid Estimator Requirements
│
├── Dataset Requirements
│
├── MBSE Requirements
│
└── Verification Requirements
```

---

# 4.4 Requirement Verification Methods

The following verification methods will be used.

| Code | Method        | Description                                                      |
| ---- | ------------- | ---------------------------------------------------------------- |
| INS  | Inspection    | Review of documentation, model, configuration, or implementation |
| ANA  | Analysis      | Mathematical or engineering analysis                             |
| SIM  | Simulation    | Verification through MATLAB/Simulink simulation                  |
| TEST | Test          | Execution of a defined test case                                 |
| DEM  | Demonstration | Demonstration of system behavior                                 |

A requirement may have more than one verification method where necessary.

---

# 4.5 System Requirements

## SYS-REQ-001 - SOC Estimation

**Requirement:**
The system shall estimate the State of Charge of the specified Li-ion battery from available battery measurement data.

**Rationale:**
SOC estimation is the primary purpose of the system.

**Verification:** TEST / SIM

**Source:** NEED-001

---

## SYS-REQ-002 - SOC Output

**Requirement:**
The system shall provide an estimated SOC output for each valid estimation sample.

**Rationale:**
The estimator must produce a usable sequential SOC estimate.

**Verification:** TEST

**Source:** NEED-001

---

## SYS-REQ-003 - Measurement-Based Estimation

**Requirement:**
The system shall use available battery measurements as inputs to the SOC estimation process.

**Rationale:**
The estimator must operate from information that can be obtained from battery operation or recorded measurements.

**Verification:** INS / TEST

**Source:** NEED-002

---

## SYS-REQ-004 - Estimator Independence from Reference SOC

**Requirement:**
The SOC reference used for evaluation shall not be required as an input to the SOC estimator.

**Rationale:**
Using the reference SOC directly would invalidate estimator evaluation.

**Verification:** INS

**Source:** NEED-004

---

## SYS-REQ-005 - Defined Operating Conditions

**Requirement:**
The system shall identify the operating conditions under which the SOC estimator is evaluated.

**Rationale:**
Estimator performance is dependent on the conditions represented by the data.

**Verification:** INS

**Source:** NEED-010

---

## SYS-REQ-006 - Scope Limitation

**Requirement:**
The system shall be limited to SOC estimation and shall not claim to implement complete Battery Management System functionality.

**Rationale:**
The project scope is specifically focused on SOC estimation.

**Verification:** INS

**Source:** Project Scope

---

# 4.6 Functional Requirements

## FUNC-REQ-001 - Acquire Measurements

**Requirement:**
The system shall accept battery measurement data required by the selected SOC estimation method.

**Verification:** TEST

---

## FUNC-REQ-002 - Process Measurements

**Requirement:**
The system shall process input measurements into a form suitable for SOC estimation.

**Verification:** TEST / INS

---

## FUNC-REQ-003 - Validate Input Data

**Requirement:**
The system shall identify invalid or unusable input data according to defined data-quality criteria.

**Verification:** TEST

---

## FUNC-REQ-004 - Initialize Estimator

**Requirement:**
The system shall support initialization of estimator states and required parameters before SOC estimation.

**Verification:** TEST

---

## FUNC-REQ-005 - Execute SOC Estimation

**Requirement:**
The system shall execute the configured SOC estimation algorithm using the available input data.

**Verification:** TEST

---

## FUNC-REQ-006 - Generate SOC Output

**Requirement:**
The system shall generate an SOC estimate from the estimator state and available measurements.

**Verification:** TEST

---

## FUNC-REQ-007 - Store Estimation Results

**Requirement:**
The development and evaluation environment shall support recording estimated SOC values for subsequent analysis.

**Verification:** DEM / INS

---

## FUNC-REQ-008 - Support Estimator Comparison

**Requirement:**
The development environment shall support evaluation of multiple SOC estimation methods using comparable test data.

**Verification:** DEM / TEST

---

# 4.7 Non-Functional Requirements

## NFR-REQ-001 - Reproducibility

**Requirement:**
The estimation workflow shall be reproducible using documented data, configuration parameters, model versions, and execution procedures.

**Verification:** INS / DEM

---

## NFR-REQ-002 - Traceability

**Requirement:**
System requirements shall be traceable to relevant system functions, system elements, and verification activities.

**Verification:** INS

---

## NFR-REQ-003 - Documentation

**Requirement:**
Major engineering assumptions, implementation decisions, and limitations shall be documented.

**Verification:** INS

---

## NFR-REQ-004 - Configuration Control

**Requirement:**
The project shall maintain version control for source code, system documentation, and relevant model artifacts.

**Verification:** INS

---

## NFR-REQ-005 - Consistent Units

**Requirement:**
Measurement units shall be explicitly defined and consistently applied throughout the estimation workflow.

**Verification:** INS

---

## NFR-REQ-006 - Data Integrity

**Requirement:**
The estimation workflow shall preserve the correspondence between synchronized measurement channels during preprocessing.

**Verification:** TEST / INS

---

# 4.8 Performance Requirements

Numerical performance thresholds are intentionally not fixed before dataset and estimator evaluation.

This avoids selecting arbitrary values without considering:

* dataset quality;
* battery characteristics;
* SOC reference quality;
* sampling frequency;
* operating conditions;
* estimator type.

The following performance requirements are therefore defined at this stage.

---

## PERF-REQ-001 - Estimation Error Evaluation

**Requirement:**
The project shall quantify SOC estimation error using defined performance metrics.

**Verification:** ANA / TEST

---

## PERF-REQ-002 - Reference Comparison

**Requirement:**
The project shall compare estimated SOC against an independently established reference SOC during evaluation.

**Verification:** TEST

---

## PERF-REQ-003 - Estimator Comparison

**Requirement:**
The project shall compare the performance of the implemented SOC estimation methods using common evaluation conditions.

**Verification:** TEST / ANA

---

## PERF-REQ-004 - Operating Range Reporting

**Requirement:**
SOC estimation performance shall be reported together with the operating conditions represented by the evaluation data.

**Verification:** INS

---

## PERF-REQ-005 - Performance Metrics

**Requirement:**
The project shall define and report appropriate SOC estimation performance metrics before final estimator comparison.

**Verification:** INS

Potential metrics include:

* MAE;
* RMSE;
* maximum absolute error;
* error distribution;
* convergence behavior;
* computational execution time where relevant.

The final metric set shall be established before Phase 6 evaluation.

---

# 4.9 Battery Model Requirements

## BAT-REQ-001 - Battery Model

**Requirement:**
The SOC estimation system shall use a battery model when required by the selected model-based estimation approach.

**Verification:** INS / SIM

---

## BAT-REQ-002 - Model Parameters

**Requirement:**
Battery model parameters used by the estimator shall be documented.

**Verification:** INS

---

## BAT-REQ-003 - Parameter Identification

**Requirement:**
Battery model parameters shall be obtained using a documented identification or parameter-selection procedure.

**Verification:** INS / ANA

---

## BAT-REQ-004 - Model Validation

**Requirement:**
The battery model shall be evaluated against suitable battery measurement data before being used as the basis for final estimator evaluation.

**Verification:** SIM / TEST

---

## BAT-REQ-005 - Model Applicability

**Requirement:**
The applicable operating range and limitations of the battery model shall be documented.

**Verification:** INS

---

# 4.10 Estimator Requirements

## EST-REQ-001 - EKF Implementation

**Requirement:**
The project shall implement an Extended Kalman Filter for model-based SOC estimation.

**Verification:** INS / SIM

---

## EST-REQ-002 - EKF State Definition

**Requirement:**
The EKF implementation shall define the estimated state vector and its relationship to the battery model.

**Verification:** INS / ANA

---

## EST-REQ-003 - EKF Initialization

**Requirement:**
The EKF shall provide defined initial conditions for its estimated states.

**Verification:** INS / TEST

---

## EST-REQ-004 - EKF Tuning Parameters

**Requirement:**
The EKF implementation shall document the parameters used for process and measurement uncertainty.

**Verification:** INS

---

## EST-REQ-005 - KNN Estimator

**Requirement:**
The project shall implement a KNN-based SOC estimation method for evaluation.

**Verification:** INS / TEST

---

## EST-REQ-006 - ANN Estimator

**Requirement:**
The project shall implement an ANN-based SOC estimation method for evaluation.

**Verification:** INS / TEST

---

## EST-REQ-007 - ANFIS Estimator

**Requirement:**
The project shall implement an ANFIS-based SOC estimation method for evaluation.

**Verification:** INS / TEST

---

## EST-REQ-008 - Decision Tree Estimator

**Requirement:**
The project shall implement a Decision Tree-based SOC estimation method for evaluation.

**Verification:** INS / TEST

---

## EST-REQ-009 - Training and Testing Separation

**Requirement:**
Data used to train data-driven estimators shall be separated from data used for final performance evaluation.

**Verification:** INS / TEST

---

## EST-REQ-010 - Data Leakage Prevention

**Requirement:**
The AI estimation workflow shall prevent information from the final evaluation dataset from influencing model training.

**Verification:** INS / TEST

---

## EST-REQ-011 - Model Configuration

**Requirement:**
The configuration of each data-driven estimator shall be documented sufficiently to reproduce the estimator.

**Verification:** INS

---

# 4.11 Hybrid Estimator Requirements

## HYB-REQ-001 - Hybrid Estimator Investigation

**Requirement:**
The project shall investigate a hybrid SOC estimation architecture using information from the model-based and data-driven estimators.

**Verification:** INS / TEST

---

## HYB-REQ-002 - Evidence-Based Architecture

**Requirement:**
The final hybrid estimator architecture shall be selected based on the results of individual estimator evaluation and documented engineering reasoning.

**Verification:** INS / ANA

---

## HYB-REQ-003 - Hybrid Performance Comparison

**Requirement:**
The hybrid estimator shall be evaluated against the individual baseline estimators using comparable test conditions.

**Verification:** TEST / ANA

---

## HYB-REQ-004 - Hybrid Limitations

**Requirement:**
The limitations and applicable operating conditions of the hybrid estimator shall be documented.

**Verification:** INS

---

# 4.12 Dataset Requirements

## DATA-REQ-001 - Current Data

**Requirement:**
The selected dataset shall provide battery current measurements suitable for the intended SOC estimation methods.

**Verification:** INS

---

## DATA-REQ-002 - Voltage Data

**Requirement:**
The selected dataset shall provide battery voltage measurements suitable for the intended SOC estimation methods.

**Verification:** INS

---

## DATA-REQ-003 - Time Information

**Requirement:**
The selected dataset shall provide sufficient time or sampling information to reconstruct the measurement sequence.

**Verification:** INS

---

## DATA-REQ-004 - Temperature Data

**Requirement:**
The selected dataset should provide battery temperature measurements when required by the selected modeling or estimation approach.

**Verification:** INS

---

## DATA-REQ-005 - SOC Reference

**Requirement:**
The selected dataset shall provide, or allow the project to establish, a documented SOC reference suitable for estimator evaluation.

**Verification:** INS / ANA

---

## DATA-REQ-006 - Data Provenance

**Requirement:**
The source, acquisition conditions, and relevant documentation of the selected dataset shall be recorded.

**Verification:** INS

---

## DATA-REQ-007 - Measurement Units

**Requirement:**
The units of all measurement channels used by the project shall be documented.

**Verification:** INS

---

## DATA-REQ-008 - Sampling Information

**Requirement:**
The dataset shall provide sufficient sampling information for the intended battery model and estimator implementation.

**Verification:** INS / ANA

---

## DATA-REQ-009 - Operating Conditions

**Requirement:**
The dataset shall document the relevant battery operating conditions represented in the available measurements.

**Verification:** INS

---

## DATA-REQ-010 - Data Quality Assessment

**Requirement:**
The selected dataset shall undergo a documented data-quality assessment before estimator training or final evaluation.

**Verification:** INS / TEST

---

# 4.13 MBSE Requirements

## MBSE-REQ-001 - System Model

**Requirement:**
The project shall maintain a system model representing the system requirements, structure, behavior, and relevant interfaces.

**Verification:** INS

---

## MBSE-REQ-002 - Requirement Traceability

**Requirement:**
Each formal system requirement shall be traceable to at least one verification activity.

**Verification:** INS

---

## MBSE-REQ-003 - Architecture Traceability

**Requirement:**
Major logical system elements shall be traceable to the functions and requirements they support.

**Verification:** INS

---

## MBSE-REQ-004 - Model Consistency

**Requirement:**
The system model shall remain consistent with the approved system requirements baseline.

**Verification:** INS

---

## MBSE-REQ-005 - Change Control

**Requirement:**
Changes to approved requirements shall be documented and assessed for downstream impact.

**Verification:** INS

---

# 4.14 Verification and Validation Requirements

## VV-REQ-001 - Verification Planning

**Requirement:**
The project shall define verification activities for the approved system requirements.

**Verification:** INS

---

## VV-REQ-002 - MIL Testing

**Requirement:**
The implemented system models shall be evaluated using Model-in-the-Loop testing.

**Verification:** TEST

---

## VV-REQ-003 - SIL Testing

**Requirement:**
The relevant estimator implementation shall be evaluated using Software-in-the-Loop testing.

**Verification:** TEST

---

## VV-REQ-004 - Test Reproducibility

**Requirement:**
Verification tests shall use documented inputs, configurations, procedures, and expected evaluation criteria.

**Verification:** INS / TEST

---

## VV-REQ-005 - Test Evidence

**Requirement:**
Verification results shall be recorded as evidence associated with the corresponding requirement or test case.

**Verification:** INS

---

## VV-REQ-006 - Validation Conditions

**Requirement:**
Estimator validation shall identify the operating conditions represented by the validation data.

**Verification:** INS

---

## VV-REQ-007 - No Unsupported Results

**Requirement:**
The project documentation shall not claim requirement compliance based on unperformed tests or unavailable evidence.

**Verification:** INS

---

# 4.15 Requirement Summary

| Category                  | Number of Requirements |
| ------------------------- | ---------------------: |
| System                    |                      6 |
| Functional                |                      8 |
| Non-functional            |                      6 |
| Performance               |                      5 |
| Battery Model             |                      5 |
| Estimator                 |                     11 |
| Hybrid Estimator          |                      4 |
| Dataset                   |                     10 |
| MBSE                      |                      5 |
| Verification & Validation |                      7 |
| **Total**                 |                 **67** |

This is the initial requirements baseline.

Requirements may be added, removed, merged, or refined through controlled change after review.

---

# 4.16 Requirement Traceability

Initial stakeholder-to-requirement mapping:

| Stakeholder Need | Requirement(s)                          |
| ---------------- | --------------------------------------- |
| NEED-001         | SYS-REQ-001, SYS-REQ-002                |
| NEED-002         | SYS-REQ-003, FUNC-REQ-001               |
| NEED-003         | EST-REQ-001 to EST-REQ-011              |
| NEED-004         | SYS-REQ-004, PERF-REQ-002               |
| NEED-005         | NFR-REQ-001, EST-REQ-011                |
| NEED-006         | MBSE-REQ-001                            |
| NEED-007         | NFR-REQ-002, MBSE-REQ-002, MBSE-REQ-003 |
| NEED-008         | DATA-REQ-006                            |
| NEED-009         | NFR-REQ-003, BAT-REQ-005, HYB-REQ-004   |
| NEED-010         | SYS-REQ-005, PERF-REQ-004, VV-REQ-006   |

---

# 4.17 Requirement Quality Review

The requirements have been reviewed against the following criteria:

| Criterion                        | Status                  |
| -------------------------------- | ----------------------- |
| Unique identifiers               | Complete                |
| Requirement categories           | Complete                |
| Rationale                        | Included where relevant |
| Verification method              | Defined                 |
| Stakeholder traceability         | Preliminary             |
| Implementation independence      | Mostly complete         |
| Numerical performance thresholds | Intentionally open      |
| Dataset-specific assumptions     | Documented              |
| Unsupported experimental claims  | None                    |
| Scope consistency                | Complete                |

---

# 4.18 Requirements That Remain Open

The following values shall not be fixed until later engineering activities provide evidence:

* maximum SOC estimation error;
* target RMSE;
* target MAE;
* maximum execution time;
* sampling frequency;
* battery model order;
* AI architecture size;
* AI hyperparameters;
* EKF covariance values;
* hybrid decision logic.

These are controlled engineering decisions rather than missing documentation.

---

# 4.19 Requirement Change Control

Any change to a baseline requirement shall identify:

1. requirement ID;
2. reason for change;
3. affected stakeholders;
4. affected system functions;
5. affected architecture elements;
6. affected implementation;
7. affected verification activities;
8. approval status.

Example:

```text id="6g7yzt"
Requirement Change
       │
       ▼
Impact Analysis
       │
       ├── Requirements
       ├── SysML Model
       ├── Architecture
       ├── MATLAB/Simulink
       └── Verification
       │
       ▼
Approval
       │
       ▼
Baseline Update
```

---

# 4.20 Requirement Baseline Status

| Item                        | Status         |
| --------------------------- | -------------- |
| Requirement hierarchy       | Complete       |
| System requirements         | Draft          |
| Functional requirements     | Draft          |
| Non-functional requirements | Draft          |
| Performance requirements    | Draft          |
| Battery model requirements  | Draft          |
| Estimator requirements      | Draft          |
| Hybrid requirements         | Draft          |
| Dataset requirements        | Draft          |
| MBSE requirements           | Draft          |
| V&V requirements            | Draft          |
| Traceability                | Preliminary    |
| Formal approval             | Pending review |

---

# 4.21 Next Activity

The next document is:

**`05-use-cases.md`**

The use-case model will describe how the system is expected to be used by its external actors.

The main use cases are expected to include:

* configure SOC estimation;
* prepare measurement data;
* initialize estimator;
* execute SOC estimation;
* evaluate estimator;
* compare estimators;
* configure hybrid estimation;
* execute MIL testing;
* execute SIL testing;
* generate verification evidence.

These use cases will be traced back to the requirements established in this document.

---

# 4.22 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm)

### [MBSE-02] International Council on Systems Engineering

**Organization:** INCOSE

[INCOSE](https://www.incose.org/)

### [MATLAB-01] MathWorks

**Organization:** MathWorks

[MathWorks](https://www.mathworks.com/)
