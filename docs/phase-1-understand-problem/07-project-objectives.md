# Project Objectives

**Document:** Project Objectives
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-07
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 7.1 Purpose

This document defines the objectives of the Hybrid Battery SOC Estimation project.

The objectives establish what the project intends to achieve. They are distinct from:

* requirements, which define what the system shall do;
* assumptions, which describe conditions accepted for the current project stage;
* implementation decisions, which define how the objectives will be achieved;
* verification activities, which determine whether requirements have been satisfied;
* experimental results, which will only be recorded after testing.

No performance result is claimed in this document.

---

# 7.2 Primary Objective

The primary objective of the project is:

> **To develop and evaluate a hybrid Li-ion battery State of Charge estimation system that combines data-driven AI estimation methods with an Extended Kalman Filter within an MBSE and Model-Based Design workflow.**

The system shall be developed and evaluated using MATLAB/Simulink and shall support a structured progression from requirements engineering through modeling, estimation, verification, and validation.

---

# 7.3 Secondary Objectives

The primary objective is divided into the following secondary objectives:

1. Define the SOC estimation problem and system context.
2. Establish system requirements using an MBSE approach.
3. Develop a SysML representation of the system.
4. Select and characterize a suitable Li-ion battery dataset.
5. Develop an appropriate battery model for SOC estimation.
6. Implement an EKF-based SOC estimator.
7. Implement multiple AI-based SOC estimators.
8. Evaluate the individual estimators under common test conditions.
9. Develop a hybrid estimation approach based on evaluation evidence.
10. Verify the estimation system using MIL testing.
11. Implement and evaluate the software estimator using SIL testing.
12. Maintain traceability between requirements, models, implementation, and verification evidence.

---

# 7.4 Technical Objectives

## OBJ-TECH-001 - Battery Modeling

Develop a battery representation suitable for SOC estimation.

The model should represent the electrical behavior required by the selected estimation approach while maintaining a reasonable level of complexity.

The exact model structure will be selected after battery data analysis.

---

## OBJ-TECH-002 - EKF Estimation

Develop an Extended Kalman Filter capable of estimating battery SOC using the selected battery model and available measurements.

The EKF implementation shall define:

* state variables
* system equations
* measurement equations
* initial state
* covariance matrices
* process-noise assumptions
* measurement-noise assumptions

These parameters will be established during implementation and identification.

---

## OBJ-TECH-003 - AI-Based Estimation

Implement and evaluate the following data-driven methods:

* KNN
* ANN
* ANFIS
* Decision Tree

Each method shall be trained and evaluated using a documented procedure.

---

## OBJ-TECH-004 - Estimator Comparison

Compare the candidate estimators under common evaluation conditions.

The comparison shall consider, where supported by the dataset:

* SOC estimation accuracy
* maximum error
* behavior across SOC range
* temperature dependence
* response to current profiles
* computational requirements
* implementation complexity

The final evaluation criteria will be defined before formal testing.

---

## OBJ-TECH-005 - Hybrid Estimation

Develop a hybrid SOC estimation architecture using selected estimator outputs.

The hybrid architecture shall be selected based on evidence from the individual estimator evaluation rather than being fixed in advance.

---

# 7.5 MBSE Objectives

## OBJ-MBSE-001 - Requirements Engineering

Establish a structured set of:

* stakeholder needs
* system requirements
* functional requirements
* non-functional requirements
* performance requirements
* acceptance criteria

The requirements shall have unique identifiers and traceable relationships.

---

## OBJ-MBSE-002 - System Modeling

Develop a SysML-based representation of the SOC estimation system.

The model should represent:

* system context
* requirements
* system structure
* interfaces
* functions
* activities
* operating states
* relevant constraints

---

## OBJ-MBSE-003 - Traceability

Maintain traceability from project objectives to verification evidence.

The intended relationship is:

```text id="a5v6u0"
Objective
   │
   ▼
Requirement
   │
   ▼
Function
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

This traceability is a core project objective.

---

# 7.6 Dataset Objectives

## OBJ-DATA-001 - Dataset Selection

Select a Li-ion battery dataset that provides sufficient information for the planned SOC estimation work.

The dataset should preferably include:

* current
* voltage
* temperature
* time
* battery operating conditions
* reference SOC or sufficient information to establish it

---

## OBJ-DATA-002 - Dataset Quality

Assess the selected dataset for:

* missing values
* measurement anomalies
* sampling consistency
* sensor ranges
* operating conditions
* battery condition
* SOC coverage
* temperature coverage
* current-profile diversity

The analysis must be documented before training the AI estimators.

---

## OBJ-DATA-003 - Data Partitioning

Define a data partitioning strategy that prevents information leakage between training, validation, and testing.

The final test data shall remain independent from estimator training.

---

# 7.7 Verification Objectives

## OBJ-VV-001 - MIL Verification

Use Model-in-the-Loop testing to verify the behavior of the developed estimation models.

MIL testing shall compare model behavior against defined requirements and expected behavior.

---

## OBJ-VV-002 - SIL Verification

Use Software-in-the-Loop testing to evaluate the implemented estimator software.

The SIL implementation shall be compared with the corresponding reference model where applicable.

---

## OBJ-VV-003 - Requirement Verification

Each verifiable requirement shall have a defined verification method.

The project will use verification methods such as:

* inspection
* analysis
* simulation
* test

The exact method will be recorded in the requirements baseline.

---

# 7.8 Performance Objectives

The project shall establish quantitative performance objectives for SOC estimation.

Candidate metrics include:

[
MAE=
\frac{1}{N}
\sum_{k=1}^{N}|e_k|
]

[
RMSE=
\sqrt{
\frac{1}{N}
\sum_{k=1}^{N}e_k^2
}
]

and:

[
E_{max}=
\max_k|e_k|
]

The project shall not define arbitrary numerical thresholds at this stage.

Performance thresholds will be established after:

1. dataset selection;
2. baseline analysis;
3. review of relevant technical literature;
4. estimator implementation;
5. understanding of the expected measurement and modeling limitations.

---

# 7.9 Professional Engineering Objectives

The project is intended to follow a professional engineering workflow rather than being limited to algorithm development.

The project therefore aims to demonstrate:

* requirements engineering
* MBSE
* system modeling
* model-based design
* data-driven modeling
* algorithm development
* verification
* validation
* traceability
* version-controlled development
* documented engineering decisions

The final repository should provide evidence of the complete engineering process.

---

# 7.10 Repository Objectives

The Git repository shall remain aligned with the project lifecycle.

The repository shall contain, as appropriate:

```text id="x8v2pj"
battery-soc-estimation-mbse/
│
├── docs/
├── models/
├── data/
├── src/
├── tests/
├── scripts/
├── results/
└── README.md
```

The exact directory structure may evolve as the project develops.

Documentation, source code, models, tests, and results shall use consistent naming and versioning.

---

# 7.11 Project Lifecycle Objective

The project follows the following development sequence:

```text id="7u5b8c"
Phase 1
Understand the Problem
        │
        ▼
Phase 2
MBSE / SysML
        │
        ▼
Phase 3
Dataset
        │
        ▼
Phase 4
Battery Model
        │
        ▼
Phase 5
SOC Estimators
        │
        ▼
Phase 6
Evaluation
        │
        ▼
Phase 7
Hybrid Model
        │
        ▼
Phase 8
MIL Testing
        │
        ▼
Phase 9
SIL
        │
        ▼
Phase 10
Final Report
```

The project will not claim completion of a later phase before its defined deliverables have been produced.

---

# 7.12 Objective-to-Phase Mapping

| Objective                       | Primary Phase |
| ------------------------------- | ------------- |
| Problem definition              | Phase 1       |
| Requirements baseline           | Phase 1       |
| System definition               | Phase 1       |
| SysML model                     | Phase 2       |
| Dataset selection               | Phase 3       |
| Dataset analysis                | Phase 3       |
| Battery model                   | Phase 4       |
| EKF implementation              | Phase 5       |
| AI estimator implementation     | Phase 5       |
| Individual estimator evaluation | Phase 6       |
| Hybrid architecture             | Phase 7       |
| MIL verification                | Phase 8       |
| SIL verification                | Phase 9       |
| Final engineering documentation | Phase 10      |

Some objectives span multiple phases, particularly traceability and verification.

---

# 7.13 Objective Priorities

The objectives are prioritized as follows.

### Priority 1 - System Definition

The project must first establish:

* the problem
* the system boundary
* requirements
* objectives
* scope

### Priority 2 - Valid Data and Battery Model

Estimator development depends on a suitable dataset and battery representation.

### Priority 3 - Individual Estimators

AI methods and EKF must be implemented and evaluated independently before hybridization.

### Priority 4 - Hybrid Estimator

The hybrid architecture should be based on measured performance and engineering analysis.

### Priority 5 - Verification

MIL and SIL verification should be performed after the corresponding models and software are sufficiently mature.

---

# 7.14 Success Definition

At the project level, success means that the project produces a documented and traceable SOC estimation system rather than simply obtaining a low numerical error.

A successful project should provide:

1. a complete Phase 1 requirements baseline;
2. a SysML system representation;
3. a documented battery dataset;
4. a justified battery model;
5. implemented SOC estimators;
6. quantitative estimator comparison;
7. a justified hybrid architecture;
8. MIL verification evidence;
9. SIL verification evidence;
10. traceable engineering documentation.

The project shall distinguish between successful completion of engineering activities and estimator performance.

For example, an estimator may fail to meet a predefined accuracy target while the verification process itself is still considered correctly executed.

---

# 7.15 Constraints on Objectives

The objectives are subject to the following project constraints:

* availability and quality of public battery datasets;
* computational resources;
* MATLAB/Simulink environment;
* time available for implementation and verification;
* availability of suitable battery models;
* availability of reference SOC data;
* limitations of the selected dataset;
* complexity of the selected AI algorithms.

These constraints may influence the final system architecture.

---

# 7.16 Assumptions

The following assumptions apply to the current objective baseline:

1. The project will use Li-ion battery data.
2. MATLAB/Simulink will be the primary development environment.
3. The selected dataset will provide sufficient information for the planned estimation methods.
4. A meaningful reference SOC can be obtained.
5. The selected AI methods can be implemented using available MATLAB tools.
6. An EKF can be formulated for the selected battery model.
7. MIL and SIL workflows can be established for the implemented system.

These assumptions must be revisited if project conditions change.

---

# 7.17 Objective Traceability

The initial traceability structure is:

| Objective ID | Objective                | Related Requirement Group | Verification          |
| ------------ | ------------------------ | ------------------------- | --------------------- |
| OBJ-TECH-001 | Develop battery model    | BAT-REQ                   | Analysis / Test       |
| OBJ-TECH-002 | Develop EKF estimator    | EST-REQ                   | Simulation / Test     |
| OBJ-TECH-003 | Implement AI estimators  | EST-REQ                   | Test                  |
| OBJ-TECH-004 | Compare estimators       | PERF-REQ                  | Test / Analysis       |
| OBJ-TECH-005 | Develop hybrid estimator | HYB-REQ                   | Test                  |
| OBJ-MBSE-001 | Establish requirements   | SYS-REQ                   | Inspection            |
| OBJ-MBSE-002 | Develop SysML model      | MBSE-REQ                  | Inspection            |
| OBJ-MBSE-003 | Maintain traceability    | MBSE-REQ                  | Inspection            |
| OBJ-DATA-001 | Select dataset           | DATA-REQ                  | Inspection / Analysis |
| OBJ-DATA-002 | Assess dataset quality   | DATA-REQ                  | Analysis              |
| OBJ-DATA-003 | Prevent data leakage     | DATA-REQ                  | Inspection / Test     |
| OBJ-VV-001   | Perform MIL verification | VV-REQ                    | Test                  |
| OBJ-VV-002   | Perform SIL verification | VV-REQ                    | Test                  |
| OBJ-VV-003   | Verify requirements      | VV-REQ                    | Inspection / Test     |

The requirement identifiers shown here are preliminary placeholders and will be consolidated in the formal requirements baseline.

---

# 7.18 Engineering Decisions

### Decision OBJ-D-001

The project objectives will cover both technical performance and engineering process quality.

**Rationale:** The project is intended to demonstrate an MBSE and Model-Based Design workflow, not only an SOC prediction algorithm.

### Decision OBJ-D-002

Estimator performance targets will not be arbitrarily fixed during the initial problem-definition stage.

**Rationale:** Numerical targets should be supported by dataset characteristics, technical literature, and engineering constraints.

### Decision OBJ-D-003

Individual estimator evaluation will precede hybrid architecture selection.

**Rationale:** The hybrid approach should be based on evidence from the individual estimator results.

### Decision OBJ-D-004

Traceability will remain a project-level objective throughout all phases.

**Rationale:** Requirements, implementation, verification, and results must remain connected.

---

# 7.19 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

Official information and specifications for SysML.

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm)

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

Official MATLAB/Simulink documentation for battery SOC estimation.

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html)

### [EST-01] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 1. Background
**Publication:** Journal of Power Sources
**Year:** 2004

DOI: 10.1016/j.jpowsour.2004.02.031

### [EST-02] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 2. Modeling and identification
**Publication:** Journal of Power Sources
**Year:** 2004

DOI: 10.1016/j.jpowsour.2004.02.032

---

# 7.20 Status

| Item                         | Status                        |
| ---------------------------- | ----------------------------- |
| Primary objective            | Established                   |
| Secondary objectives         | Established                   |
| Technical objectives         | Established                   |
| MBSE objectives              | Established                   |
| Dataset objectives           | Established                   |
| Verification objectives      | Established                   |
| Performance objectives       | Established conceptually      |
| Numerical performance target | Pending                       |
| Objective traceability       | Initial baseline              |
| Project success definition   | Established                   |
| Final acceptance criteria    | Pending requirements baseline |
