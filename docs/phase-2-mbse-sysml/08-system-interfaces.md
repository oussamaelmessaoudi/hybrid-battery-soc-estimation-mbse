# Physical Architecture

**Document:** Physical Architecture
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-08
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 8.1 Purpose

This document defines the physical realization of the Hybrid Battery SOC Estimation System.

The logical architecture defined what the system must contain and how its logical elements interact.

The physical architecture defines where and how those logical elements are realized within the project development environment.

The relationship is:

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
Implementation
```

The physical architecture is based primarily on:

* MATLAB;
* Simulink;
* MATLAB-supported AI and estimation tools;
* battery measurement datasets;
* model files;
* test scripts;
* MIL execution;
* SIL execution;
* project documentation and traceability artifacts.

---

# 8.2 Physical Architecture Boundary

The physical system is defined as a development and verification environment rather than a production Battery Management System.

```text id="2knvda"
┌──────────────────────────────────────────────────────────────┐
│ Hybrid Battery SOC Estimation Development Environment        │
│                                                              │
│  ┌──────────────┐                                            │
│  │ Dataset      │                                            │
│  │ Repository   │                                            │
│  └──────┬───────┘                                            │
│         ↓                                                    │
│  ┌──────────────┐                                            │
│  │ MATLAB       │                                            │
│  │ Environment  │                                            │
│  └──────┬───────┘                                            │
│         ↓                                                    │
│  ┌──────────────────────────────┐                            │
│  │ Simulink System Model        │                            │
│  │                              │                            │
│  │ Battery Model                │                            │
│  │ EKF                          │                            │
│  │ AI Estimators                │                            │
│  │ Hybrid Estimator             │                            │
│  └──────────────┬───────────────┘                            │
│                 ↓                                            │
│        ┌──────────────────┐                                  │
│        │ Evaluation       │                                  │
│        │ Framework        │                                  │
│        └────────┬─────────┘                                  │
│                 ↓                                            │
│        ┌──────────────────┐                                  │
│        │ MIL / SIL        │                                  │
│        │ Verification     │                                  │
│        └──────────────────┘                                  │
└──────────────────────────────────────────────────────────────┘
```

---

# 8.3 Physical Elements

| Element ID | Physical Element                | Purpose                                   |
| ---------- | ------------------------------- | ----------------------------------------- |
| PE-001     | Dataset Repository              | Store source and processed datasets       |
| PE-002     | MATLAB Environment              | Numerical computing and model development |
| PE-003     | Simulink Model                  | System-level dynamic modeling             |
| PE-004     | Battery Model Implementation    | Implement battery electrical model        |
| PE-005     | EKF Implementation              | Implement model-based SOC estimator       |
| PE-006     | AI Model Repository             | Store trained AI estimators               |
| PE-007     | Hybrid Estimator Implementation | Implement selected hybrid method          |
| PE-008     | Evaluation Scripts              | Calculate performance metrics             |
| PE-009     | MIL Test Environment            | Execute Model-in-the-Loop tests           |
| PE-010     | SIL Test Environment            | Execute Software-in-the-Loop tests        |
| PE-011     | Verification Repository         | Store verification evidence               |
| PE-012     | Project Configuration           | Store parameters and configuration        |

---

# 8.4 PE-001 - Dataset Repository

### Responsibility

Store the battery datasets used by the project.

### Contents

Potential contents include:

* raw measurement files;
* processed measurement files;
* metadata;
* reference SOC;
* voltage;
* current;
* temperature;
* timestamps;
* experimental condition information.

### Requirements

The dataset repository shall maintain a clear distinction between:

```text id="7f0r5d"
Raw Data
   ↓
Processed Data
   ↓
Training Data
   ↓
Validation Data
   ↓
Test Data
```

The actual dataset and partition strategy will be defined during Phase 3.

---

# 8.5 PE-002 - MATLAB Environment

### Responsibility

Provide the primary numerical computing and development environment.

### Main Activities

* data processing;
* parameter identification;
* algorithm development;
* AI model training;
* numerical analysis;
* evaluation;
* test automation.

### Main Relationship

```text id="8ry0o6"
Dataset
   ↓
MATLAB
   ↓
Models / Algorithms
   ↓
Evaluation
```

The exact MATLAB release and toolbox versions shall be recorded in the project environment configuration.

---

# 8.6 PE-003 - Simulink Model

### Responsibility

Provide the model-based implementation of the SOC estimation system.

### Potential Contents

```text id="f0e5ps"
Simulink Model
│
├── Input Processing
├── Battery Model
├── EKF
├── AI Estimators
├── Hybrid Estimator
└── Output / Logging
```

### Purpose

The Simulink implementation provides a common environment for:

* dynamic simulation;
* estimator integration;
* MIL;
* later SIL activities.

---

# 8.7 PE-004 - Battery Model Implementation

### Responsibility

Implement the selected battery electrical model.

### Inputs

* current;
* model parameters;
* SOC state;
* temperature where applicable.

### Outputs

* predicted terminal voltage;
* model states.

### Implementation Options

The project may use an equivalent-circuit model.

A possible structure is:

```text id="l9l3yz"
Current
   ↓
┌───────────────┐
│ Battery Model │
│               │
│ OCV(SOC)      │
│ R0            │
│ RC branches   │
└───────┬───────┘
        ↓
Terminal Voltage
```

The exact model order and parameterization are not yet approved.

---

# 8.8 PE-005 - EKF Implementation

### Responsibility

Implement the Extended Kalman Filter using the selected battery model.

### Inputs

* measured voltage;
* current;
* battery model;
* initial state;
* process noise parameters;
* measurement noise parameters.

### Outputs

* SOC estimate;
* state estimate;
* covariance information where required.

### Physical Realization

The EKF may be implemented as:

* MATLAB functions;
* Simulink blocks;
* MATLAB Function blocks;
* supported estimation blocks.

The final implementation decision will be recorded during the battery model and estimator implementation phases.

---

# 8.9 PE-006 - AI Model Repository

### Responsibility

Store trained AI estimator artifacts.

### Models

* KNN;
* ANN;
* ANFIS;
* Decision Tree.

### Stored Information

Each model should be accompanied by:

* model identifier;
* training dataset identifier;
* input feature definition;
* preprocessing configuration;
* training configuration;
* model parameters;
* training date;
* software environment;
* validation results.

### Purpose

This supports reproducibility and traceability.

---

# 8.10 PE-007 - Hybrid Estimator Implementation

### Responsibility

Implement the selected hybrid SOC estimation strategy.

### Inputs

Potential inputs include:

* EKF SOC;
* AI SOC;
* estimator residuals;
* operating condition information.

### Output

* hybrid SOC.

### Constraint

The hybrid mechanism shall not be considered final until baseline estimator evaluation is complete.

---

# 8.11 PE-008 - Evaluation Scripts

### Responsibility

Perform quantitative evaluation of SOC estimation performance.

### Functions

* align signals;
* calculate errors;
* calculate metrics;
* generate plots;
* compare estimators;
* export results.

### Candidate Metrics

[
e_k = SOC_{ref,k} - \widehat{SOC}_k
]

[
MAE =
\frac{1}{N}
\sum_{k=1}^{N}
|e_k|
]

[
RMSE =
\sqrt{
\frac{1}{N}
\sum_{k=1}^{N}
e_k^2
}
]

Additional metrics may be added if justified.

---

# 8.12 PE-009 - MIL Test Environment

### Responsibility

Execute Model-in-the-Loop testing.

### Main Elements

```text id="8r4cif"
Test Input
    ↓
Simulink Model
    ↓
System Output
    ↓
Evaluation
    ↓
MIL Evidence
```

### Purpose

Verify the model behavior against defined requirements and reference behavior.

### Evidence

Potential evidence includes:

* simulation configuration;
* input dataset;
* output signals;
* performance metrics;
* plots;
* pass/fail result;
* test log.

---

# 8.13 PE-010 - SIL Test Environment

### Responsibility

Execute Software-in-the-Loop testing.

### Main Elements

```text id="wl3jyn"
Test Input
    ↓
Software Implementation
    ↓
Software Output
    ↓
Comparison
    ↓
SIL Evidence
```

### Purpose

Assess the behavior of the software implementation under the defined test conditions.

The exact SIL mechanism will depend on the final software implementation and MATLAB/Simulink configuration.

---

# 8.14 PE-011 - Verification Repository

### Responsibility

Store verification evidence.

### Contents

Potential contents:

```text id="j5q4v6"
Verification Repository
│
├── Test Cases
├── Test Results
├── Plots
├── Metrics
├── Logs
├── Requirement Traceability
└── Verification Reports
```

Each result should be traceable to:

* requirement;
* test case;
* model or software version;
* dataset version;
* configuration;
* result.

---

# 8.15 PE-012 - Project Configuration

### Responsibility

Store controlled project configuration.

### Potential Contents

* battery parameters;
* estimator parameters;
* preprocessing parameters;
* training parameters;
* test configuration;
* software versions;
* dataset identifiers.

### Configuration Principle

Configuration should not be hidden inside implementation code when it can reasonably be externalized and version controlled.

---

# 8.16 Physical Data Flow

The primary data flow is:

```text id="y8t1em"
             Dataset
                │
                ▼
        Data Preparation
                │
                ▼
        MATLAB / Simulink
                │
        ┌───────┴────────┐
        │                │
        ▼                ▼
   Battery Model     AI Models
        │                │
        ▼                │
       EKF               │
        │                │
        └───────┬────────┘
                ▼
        Hybrid Estimator
                │
                ▼
            SOC Output
                │
                ▼
            Evaluation
                │
                ▼
        MIL / SIL Testing
                │
                ▼
        Verification Evidence
```

---

# 8.17 Physical Interfaces

| Interface | Source            | Destination      | Main Data                     |
| --------- | ----------------- | ---------------- | ----------------------------- |
| PI-001    | Dataset           | Data Processing  | Battery measurements          |
| PI-002    | Data Processing   | Battery Model    | Processed current, conditions |
| PI-003    | Data Processing   | EKF              | Voltage, current, temperature |
| PI-004    | Data Processing   | AI Models        | Feature vectors               |
| PI-005    | Battery Model     | EKF              | Model predictions and states  |
| PI-006    | EKF               | Hybrid Estimator | EKF SOC                       |
| PI-007    | AI Models         | Hybrid Estimator | AI SOC                        |
| PI-008    | Hybrid Estimator  | Evaluation       | Hybrid SOC                    |
| PI-009    | Reference Dataset | Evaluation       | Reference SOC                 |
| PI-010    | Test Environment  | System           | Test inputs                   |
| PI-011    | System            | Verification     | Test outputs                  |
| PI-012    | Configuration     | System Elements  | Parameters                    |

---

# 8.18 Development Environment

The project development environment is logically organized as:

```text id="q6j8ml"
battery-soc-estimation-mbse/
│
├── docs/
│   ├── phase-1-understand-problem/
│   ├── phase-2-mbse/
│   └── references/
│
├── data/
│   ├── raw/
│   ├── processed/
│   ├── training/
│   ├── validation/
│   └── test/
│
├── matlab/
│   ├── battery-model/
│   ├── estimators/
│   ├── preprocessing/
│   ├── evaluation/
│   └── utilities/
│
├── simulink/
│   ├── battery-model/
│   ├── estimators/
│   ├── hybrid/
│   └── tests/
│
├── tests/
│   ├── mil/
│   ├── sil/
│   └── verification/
│
├── results/
│   ├── evaluation/
│   ├── mil/
│   └── sil/
│
└── README.md
```

This structure is a proposed repository realization and should be synchronized with the actual Git repository before implementation.

---

# 8.19 Physical to Logical Mapping

| Logical Element              | Physical Realization                    |
| ---------------------------- | --------------------------------------- |
| LB-001 SOC Estimation System | Simulink top-level model                |
| LB-002 Data Processing       | MATLAB scripts / Simulink subsystem     |
| LB-003 Battery Model         | MATLAB / Simulink battery model         |
| LB-004 EKF Estimator         | MATLAB / Simulink EKF implementation    |
| LB-005 AI Estimator Suite    | MATLAB-trained models                   |
| LB-006 Hybrid Estimator      | MATLAB / Simulink hybrid subsystem      |
| LB-007 SOC Output            | Simulink output / logged signal         |
| LB-008 Evaluation System     | MATLAB evaluation scripts               |
| LB-009 Verification System   | Test scripts and verification framework |
| LB-010 Configuration Manager | Configuration files / MATLAB structures |

---

# 8.20 Physical Architecture Modes

## Mode 1 - Data Preparation

```text id="8n0g2k"
Raw Dataset
    ↓
MATLAB
    ↓
Validation
    ↓
Preprocessing
    ↓
Processed Dataset
```

## Mode 2 - Estimator Training

```text id="v4m3nj"
Training Dataset
       ↓
Feature Processing
       ↓
AI Training
       ↓
Trained Model
       ↓
Model Storage
```

## Mode 3 - EKF Estimation

```text id="1t8r4q"
Measurement Data
       ↓
Battery Model
       ↓
EKF
       ↓
SOC Estimate
```

## Mode 4 - AI Estimation

```text id="b8n5lc"
Measurement Features
       ↓
AI Model
       ↓
SOC Estimate
```

## Mode 5 - Hybrid Estimation

```text id="2j6m7x"
             EKF
              │
              ▼
        ┌────────────┐
        │   Hybrid   │
        │ Estimator  │
        └─────┬──────┘
              ▲
              │
          AI Models
              │
              ▼
          Hybrid SOC
```

## Mode 6 - MIL

```text id="0a3d5r"
Test Dataset
     ↓
Simulink Model
     ↓
Simulation
     ↓
SOC Output
     ↓
Evaluation
```

## Mode 7 - SIL

```text id="q0m8df"
Test Dataset
     ↓
Software Implementation
     ↓
Execution
     ↓
SOC Output
     ↓
Comparison
```

---

# 8.21 Software Artifact Classification

The project artifacts are classified as:

| Artifact           | Type                 | Purpose                  |
| ------------------ | -------------------- | ------------------------ |
| Dataset            | Data                 | Input/reference          |
| MATLAB script      | Software             | Processing/evaluation    |
| MATLAB function    | Software             | Algorithm implementation |
| Simulink model     | Model                | System simulation        |
| AI model           | Software/Model       | Data-driven estimation   |
| Configuration file | Configuration        | Controlled parameters    |
| Test script        | Verification         | Automated test execution |
| Result file        | Evidence             | Verification/evaluation  |
| Documentation      | Engineering artifact | Traceability             |

---

# 8.22 Version Control

The physical architecture shall be managed through the project Git repository.

The repository branch structure is:

```text id="c7h1x2"
main
 │
 └── develop
       │
       ├── feature/phase-1
       ├── feature/phase-2
       ├── feature/phase-3
       ├── ...
       └── feature/phase-10
```

Phase 2 artifacts shall be developed on:

```text
feature/phase-2
```

The current architecture baseline shall not be merged into `develop` until the Phase 2 acceptance criteria are satisfied.

---

# 8.23 Configuration and Reproducibility

Each major experiment should be reproducible from:

```text id="b1g9e6"
Dataset Version
      +
Configuration Version
      +
Model Version
      +
Code Version
      +
Tool Version
      ↓
Experiment Result
```

The project shall avoid undocumented manual modifications to model parameters or preprocessing.

---

# 8.24 Environment Identification

The following information shall be recorded before formal testing:

* operating system;
* MATLAB version;
* Simulink version;
* installed toolbox versions;
* compiler information where SIL requires it;
* dataset version;
* Git commit;
* model version.

The exact values are intentionally left unspecified until the actual development environment is recorded.

---

# 8.25 Physical Architecture Constraints

### PHY-CON-001

The architecture shall use the approved project repository structure.

### PHY-CON-002

Raw datasets shall not be modified directly.

### PHY-CON-003

Processed datasets shall remain traceable to their source datasets.

### PHY-CON-004

Trained AI models shall retain their training configuration.

### PHY-CON-005

Evaluation results shall identify the model and dataset versions used.

### PHY-CON-006

MIL and SIL results shall identify the tested implementation version.

### PHY-CON-007

Verification evidence shall remain traceable to the corresponding requirement.

---

# 8.26 Physical Architecture Assumptions

### PHY-ASSUMP-001

MATLAB and Simulink are available for project development.

### PHY-ASSUMP-002

The selected AI methods can be implemented in the available MATLAB environment.

### PHY-ASSUMP-003

The selected dataset can be imported into the MATLAB environment.

### PHY-ASSUMP-004

The final software implementation can support the planned SIL activity.

### PHY-ASSUMP-005

Git is used as the project version-control mechanism.

These are project assumptions and must not be treated as verified facts until confirmed.

---

# 8.27 Engineering Decisions

### DEC-PHY-001 - MATLAB/Simulink as Primary Environment

MATLAB and Simulink are the primary implementation and modeling environment.

**Reason:** They support the numerical analysis, battery modeling, estimation algorithms, AI methods, simulation, and planned MIL/SIL workflow.

### DEC-PHY-002 - Separate Raw and Processed Data

Raw and processed datasets are physically separated.

**Reason:** This preserves the original data and makes preprocessing reproducible.

### DEC-PHY-003 - Separate Training and Test Data

Training, validation, and test datasets are treated as separate artifacts.

**Reason:** This reduces the risk of data leakage and supports a meaningful evaluation.

### DEC-PHY-004 - Version Controlled Configuration

Important model and estimator parameters are version controlled.

**Reason:** Experimental results must be reproducible.

### DEC-PHY-005 - Evidence as a Project Artifact

Test results are stored as traceable project artifacts.

**Reason:** A professional verification process requires more than a temporary simulation result.

---

# 8.28 Physical Architecture Acceptance Criteria

| ID          | Criterion                                              |
| ----------- | ------------------------------------------------------ |
| PHY-ACC-001 | Physical elements are identified                       |
| PHY-ACC-002 | Logical elements map to physical realizations          |
| PHY-ACC-003 | Physical interfaces are identified                     |
| PHY-ACC-004 | Dataset handling is defined                            |
| PHY-ACC-005 | MATLAB/Simulink realization is defined                 |
| PHY-ACC-006 | AI model storage is defined                            |
| PHY-ACC-007 | MIL realization is defined                             |
| PHY-ACC-008 | SIL realization is defined                             |
| PHY-ACC-009 | Version-control strategy is defined                    |
| PHY-ACC-010 | Reproducibility requirements are defined               |
| PHY-ACC-011 | Physical architecture does not claim unperformed tests |
| PHY-ACC-012 | Architecture remains traceable to logical architecture |

---

# 8.29 Important Baseline Note

This document defines the **planned physical architecture**.

It does not claim that:

* the dataset has already been selected;
* the battery model has already been implemented;
* the AI models have already been trained;
* the hybrid estimator has already been implemented;
* MIL testing has already passed;
* SIL testing has already passed.

Those statements require evidence from later project phases.

---

# 8.30 Next Activity

The next document is:

**`09-architecture-decisions.md`**

That document will record the major architecture decisions made during Phase 2, including:

* why MATLAB/Simulink is used;
* why EKF is retained as the model-based baseline;
* why multiple AI estimators are evaluated;
* why the hybrid architecture remains open;
* how data and model traceability are controlled;
* which decisions are assumptions versus approved engineering decisions.

After that, the Phase 2 summary will consolidate the MBSE baseline before moving to Phase 3.

---

# 8.31 References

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
