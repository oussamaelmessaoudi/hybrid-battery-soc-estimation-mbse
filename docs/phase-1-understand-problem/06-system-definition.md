# System Definition

**Document:** System Definition
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-06
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 6.1 Purpose

This document defines the system boundary, external interfaces, major functions, internal logical components, inputs, outputs, and operating context of the proposed SOC estimation system.

The definition established here will serve as the basis for the SysML models developed during the MBSE phase.

The system being defined is the **Hybrid Battery SOC Estimation System**.

The system is not a complete Battery Management System. It is a focused estimation subsystem intended to receive battery measurements and produce an estimated State of Charge.

---

# 6.2 System Name

**System:** Hybrid Battery SOC Estimation System

**System abbreviation:** HB-SOC-ES

The abbreviation may be used in diagrams and internal project documentation.

---

# 6.3 System Purpose

The purpose of the HB-SOC-ES is to:

1. acquire or receive battery measurement data;
2. process the available measurements;
3. estimate battery SOC using candidate estimation methods;
4. compare candidate estimators;
5. support a hybrid SOC estimation architecture;
6. provide an estimated SOC output;
7. support model-based verification and software verification.

At the project level, the system must also maintain traceability between requirements, models, estimators, and verification activities.

---

# 6.4 System Context

The system operates within a larger battery monitoring context.

```text id="s2k3f9"
┌───────────────────────────────────────────────┐
│              External Environment             │
│                                               │
│   Battery / Test Dataset / Measurement System │
│                       │                       │
│                       ▼                       │
│          ┌─────────────────────────┐          │
│          │ Hybrid Battery SOC      │          │
│          │ Estimation System       │          │
│          │                         │          │
│          │ HB-SOC-ES               │          │
│          └────────────┬────────────┘          │
│                       │                       │
│                       ▼                       │
│                Estimated SOC                  │
│                       │                       │
│                       ▼                       │
│            Monitoring / Evaluation             │
└───────────────────────────────────────────────┘
```

The external environment provides battery measurements or recorded experimental data.

The HB-SOC-ES processes these inputs and produces an SOC estimate.

During development, the reference SOC is used externally for evaluation and is not treated as a real-time estimator input.

---

# 6.5 System Boundary

## Inside the system boundary

The following are considered part of the SOC estimation system:

* input data handling
* signal preprocessing
* feature preparation
* battery model interface
* EKF estimator
* AI estimators
* hybrid estimation logic
* SOC output generation
* estimation performance calculation
* estimator configuration
* logging of estimation results

## Outside the system boundary

The following are outside the primary system:

* physical battery cell manufacturing
* battery thermal management
* battery charging control
* cell balancing
* electric motor control
* complete BMS hardware
* vehicle-level energy management
* physical sensor hardware development

The physical battery may provide the source of the measured signals, but the battery itself is treated as an external system element for this estimation project.

---

# 6.6 External Actors and Entities

The initial system context includes the following external entities.

| ID     | Entity                      | Interaction                                         |
| ------ | --------------------------- | --------------------------------------------------- |
| EXT-01 | Battery                     | Provides physical electrical behavior               |
| EXT-02 | Measurement System          | Provides measured voltage, current, and temperature |
| EXT-03 | Dataset                     | Provides recorded battery measurements              |
| EXT-04 | Reference SOC Source        | Provides reference SOC for evaluation               |
| EXT-05 | Engineer / Developer        | Configures and evaluates the estimation system      |
| EXT-06 | MATLAB/Simulink Environment | Executes models and simulations                     |
| EXT-07 | Verification Environment    | Executes MIL/SIL tests                              |

The exact implementation of these interfaces will depend on the selected dataset and development environment.

---

# 6.7 Primary Inputs

The system initially defines the following inputs.

| ID    | Input           | Symbol | Unit    | Source                       |
| ----- | --------------- | ------ | ------- | ---------------------------- |
| IN-01 | Battery current | (I)    | A       | Battery / dataset            |
| IN-02 | Battery voltage | (V)    | V       | Battery / dataset            |
| IN-03 | Temperature     | (T)    | °C or K | Battery / dataset            |
| IN-04 | Time            | (t)    | s       | Dataset / measurement system |

The exact units and sampling rate will be defined after dataset selection.

---

# 6.8 Primary Output

The main output is:

| ID     | Output                    | Symbol          | Unit |
| ------ | ------------------------- | --------------- | ---- |
| OUT-01 | Estimated State of Charge | (\widehat{SOC}) | %    |

The output should remain within the defined SOC representation:

[
0% \leq \widehat{SOC} \leq 100%
]

unless an intermediate algorithm intentionally operates outside this range before a defined output constraint is applied.

---

# 6.9 Evaluation Inputs

Reference SOC is considered an evaluation input rather than a normal estimator input.

| ID     | Input         | Purpose                   |
| ------ | ------------- | ------------------------- |
| REF-01 | Reference SOC | Evaluate estimation error |

The system architecture should prevent accidental use of reference SOC as an estimator feature during normal estimation.

This distinction is especially important for AI training and testing because using reference SOC as an input would create data leakage.

---

# 6.10 Top-Level Functional Decomposition

The system is decomposed into the following main functions:

```text id="srmx5a"
F-01 Acquire Battery Data
        │
        ▼
F-02 Validate and Preprocess Data
        │
        ▼
F-03 Prepare Estimator Inputs
        │
        ├───────────────┐
        ▼               ▼
F-04 AI Estimation    F-05 EKF Estimation
        │               │
        └───────┬───────┘
                ▼
        F-06 Estimator Evaluation
                │
                ▼
        F-07 Hybrid Estimation
                │
                ▼
        F-08 Generate SOC Output
                │
                ▼
        F-09 Verify Estimator
```

Not every function must execute simultaneously in the final implementation.

For example, individual AI estimators may be evaluated separately before the hybrid architecture is developed.

---

# 6.11 Function F-01 - Acquire Battery Data

### Purpose

Receive the battery signals required by the estimator.

### Inputs

* voltage
* current
* temperature
* time

### Outputs

* synchronized measurement data

### Requirements

The acquisition process shall preserve the relationship between measurements and their corresponding timestamps.

---

# 6.12 Function F-02 - Validate and Preprocess Data

### Purpose

Prepare raw battery measurements for estimation.

Potential operations include:

* missing-data detection
* invalid-value detection
* signal synchronization
* unit conversion
* filtering where justified
* normalization for AI models
* outlier handling

Preprocessing must be documented because preprocessing decisions can affect estimator performance.

The exact preprocessing pipeline will be established after the dataset is selected.

---

# 6.13 Function F-03 - Prepare Estimator Inputs

The system converts the available measurements into the inputs required by each estimator.

For AI estimators, this may include:

[
X=
[V,I,T]
]

Additional features may be introduced if experimentally justified.

For the EKF, the input structure is determined by the selected battery model and state equations.

---

# 6.14 Function F-04 - AI-Based SOC Estimation

This function represents the data-driven estimation branch.

The initial candidate implementations are:

```text id="fbx9ib"
                AI SOC Estimation
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
       KNN             ANN           ANFIS
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
                 Decision Tree
```

Each estimator receives defined input features and produces an SOC estimate.

The estimators will initially be evaluated independently.

---

# 6.15 Function F-05 - EKF SOC Estimation

This function estimates SOC using:

* battery state-space model
* battery measurements
* state prediction
* measurement update

The EKF interface can be represented as:

```text id="j7l6eu"
Current ────────────────┐
                        │
Voltage ────────────────┼──► EKF ───► Estimated SOC
                        │
Temperature ────────────┘
                        ▲
                        │
                 Battery Model
```

The exact model structure and state vector will be defined during the battery model phase.

---

# 6.16 Function F-06 - Estimator Evaluation

The evaluation function compares estimated SOC with reference SOC.

The error is:

[
e_{SOC}(k)
==========

## \widehat{SOC}(k)

SOC_{ref}(k)
]

The initial evaluation metrics are:

* MAE
* RMSE
* maximum absolute error

The evaluation function may also record:

* execution time
* convergence behavior
* error by SOC range
* error by temperature condition
* error by current profile

These additional analyses depend on the available dataset.

---

# 6.17 Function F-07 - Hybrid Estimation

The hybrid function combines information from selected estimators.

A generic representation is:

```text id="gn7p4h"
             AI Estimate
                  │
                  │
                  ▼
             ┌─────────┐
             │ Hybrid  │
             │ Logic   │
             └────┬────┘
                  ▲
                  │
             EKF Estimate
                  │
                  ▼
            Hybrid SOC
```

The hybrid function is deliberately abstract at this stage.

Possible implementations include:

* weighted fusion
* residual correction
* state-dependent estimator selection
* AI correction of EKF output
* EKF correction of AI output

The final approach must be supported by experimental evidence.

---

# 6.18 Function F-08 - Generate SOC Output

The system shall produce the final estimated SOC.

The output shall include, where appropriate:

* estimated SOC
* timestamp
* estimator identification
* test condition identification

Logging these values supports later performance analysis and traceability.

---

# 6.19 Function F-09 - Verify Estimator

Verification activities will assess whether the implementation satisfies defined requirements.

The verification hierarchy is:

```text id="qsvqsy"
Requirement
    │
    ▼
Model
    │
    ▼
Implementation
    │
    ▼
MIL
    │
    ▼
SIL
    │
    ▼
Verification Evidence
```

A requirement should not be marked as verified without corresponding evidence.

---

# 6.20 Logical Architecture

The initial logical architecture is:

```text id="i8l7lc"
┌─────────────────────────────────────────────────────┐
│             Hybrid SOC Estimation System            │
│                                                     │
│  ┌──────────────┐                                   │
│  │ Input Data   │                                   │
│  │ Management   │                                   │
│  └──────┬───────┘                                   │
│         │                                           │
│         ▼                                           │
│  ┌──────────────┐                                   │
│  │ Preprocessing│                                   │
│  └──────┬───────┘                                   │
│         │                                           │
│    ┌────┴───────────────┐                           │
│    │                    │                           │
│    ▼                    ▼                           │
│ ┌────────────┐      ┌────────────┐                  │
│ │ AI Branch  │      │ EKF Branch │                  │
│ │            │      │            │                  │
│ │ KNN        │      │ Battery    │                  │
│ │ ANN        │      │ Model      │                  │
│ │ ANFIS      │      │ + EKF      │                  │
│ │ Tree       │      │            │                  │
│ └─────┬──────┘      └─────┬──────┘                  │
│       │                   │                         │
│       └─────────┬─────────┘                         │
│                 ▼                                   │
│         ┌──────────────┐                            │
│         │ Hybrid Logic │                            │
│         └──────┬───────┘                            │
│                │                                    │
│                ▼                                    │
│         ┌──────────────┐                            │
│         │ SOC Output   │                            │
│         └──────────────┘                            │
└─────────────────────────────────────────────────────┘
```

This is a logical architecture, not yet a detailed implementation architecture.

---

# 6.21 Data Flow

The principal data flow is:

```text id="j7z2e5"
Battery Measurements
        │
        ▼
Data Validation
        │
        ▼
Preprocessing
        │
        ▼
Feature / State Preparation
        │
   ┌────┴─────┐
   ▼          ▼
 AI Models   EKF
   │          │
   └────┬─────┘
        ▼
  Estimator Outputs
        │
        ▼
 Hybrid Estimation
        │
        ▼
 Estimated SOC
        │
        ▼
 Performance Evaluation
```

---

# 6.22 Interfaces

The main interfaces are:

| Interface | From              | To               | Information                         |
| --------- | ----------------- | ---------------- | ----------------------------------- |
| IF-01     | Battery / Dataset | Input Management | Voltage, current, temperature, time |
| IF-02     | Input Management  | Preprocessing    | Raw measurement data                |
| IF-03     | Preprocessing     | AI Branch        | Prepared feature data               |
| IF-04     | Preprocessing     | EKF              | Prepared measurements               |
| IF-05     | AI Branch         | Hybrid Logic     | AI SOC estimate                     |
| IF-06     | EKF Branch        | Hybrid Logic     | EKF SOC estimate                    |
| IF-07     | Hybrid Logic      | SOC Output       | Hybrid SOC estimate                 |
| IF-08     | Reference Data    | Evaluation       | Reference SOC                       |
| IF-09     | SOC Output        | Evaluation       | Estimated SOC                       |

---

# 6.23 Operating Modes

The system will initially support the following logical modes.

### Mode 1 - Data Preparation

Data is loaded, checked, synchronized, and prepared.

### Mode 2 - Individual Estimator Evaluation

Each estimator is evaluated independently.

### Mode 3 - Hybrid Estimation

The selected hybrid architecture is executed.

### Mode 4 - MIL Verification

The estimator is executed in the model environment.

### Mode 5 - SIL Verification

The software implementation is executed and compared against the reference model.

---

# 6.24 System-Level Requirements

The following preliminary requirements are derived from the system definition.

| ID          | Requirement                                                                                                                | Type           |
| ----------- | -------------------------------------------------------------------------------------------------------------------------- | -------------- |
| SYS-REQ-001 | The system shall accept battery voltage, current, temperature, and time information when provided by the selected dataset. | Functional     |
| SYS-REQ-002 | The system shall preprocess input data according to a documented procedure.                                                | Functional     |
| SYS-REQ-003 | The system shall provide an AI-based SOC estimation branch.                                                                | Functional     |
| SYS-REQ-004 | The system shall provide an EKF-based SOC estimation branch.                                                               | Functional     |
| SYS-REQ-005 | The system shall provide a mechanism for evaluating individual estimator outputs.                                          | Functional     |
| SYS-REQ-006 | The system shall provide a hybrid estimation function after individual estimator evaluation.                               | Functional     |
| SYS-REQ-007 | The system shall produce an estimated SOC output.                                                                          | Functional     |
| SYS-REQ-008 | The system shall maintain separation between estimator inputs and reference SOC data used for evaluation.                  | Data Integrity |
| SYS-REQ-009 | The system shall support traceability between requirements and verification evidence.                                      | Non-functional |
| SYS-REQ-010 | The system shall support execution in a MATLAB/Simulink-based development environment.                                     | Environment    |
| SYS-REQ-011 | The estimation architecture shall support MIL verification.                                                                | Verification   |
| SYS-REQ-012 | The software implementation shall support SIL verification.                                                                | Verification   |

---

# 6.25 MBSE and SysML Mapping

This system definition provides the starting point for the SysML model.

The planned mapping is:

| SysML Element            | Phase 1 Definition                          |
| ------------------------ | ------------------------------------------- |
| Requirement Diagram      | System and estimator requirements           |
| Block Definition Diagram | System and subsystem structure              |
| Internal Block Diagram   | Data and signal interfaces                  |
| Activity Diagram         | Estimation workflow                         |
| State Machine            | Operating modes                             |
| Parametric Diagram       | Performance and error relationships         |
| Use Case Diagram         | Engineer and estimation-system interactions |

The actual SysML diagrams will be developed in the MBSE phase.

---

# 6.26 Traceability Concept

The system definition establishes the following traceability chain:

```text id="0prr3q"
Project Objective
       ↓
System Requirement
       ↓
System Function
       ↓
Logical Component
       ↓
Implementation
       ↓
Verification Test
       ↓
Evidence
```

Example:

```text id="xv7r5k"
OBJ-001
  ↓
SYS-REQ-007
  ↓
F-08 Generate SOC Output
  ↓
SOC Output Component
  ↓
MATLAB/Simulink Implementation
  ↓
MIL/SIL Test
  ↓
Test Evidence
```

This traceability will become more detailed as the project progresses.

---

# 6.27 System Assumptions

The current system definition assumes:

1. Battery measurement data are available.
2. Voltage, current, and temperature measurements are sufficiently synchronized for the intended analysis.
3. A documented reference SOC is available or can be established.
4. MATLAB/Simulink will be used as the principal modeling and simulation environment.
5. The selected battery model is suitable for the intended EKF application.
6. AI estimators can be trained using the selected dataset.
7. MIL and SIL testing can be performed for the selected implementation.

These assumptions must be reviewed when the dataset and implementation environment are finalized.

---

# 6.28 Items Deferred to the MBSE and Implementation Phases

The following are intentionally not fixed:

* detailed SysML block structure
* physical battery configuration
* exact sensor interfaces
* exact data sampling rate
* detailed battery model
* EKF state vector
* AI feature vector
* hybrid algorithm
* real-time execution constraints
* embedded processor
* production BMS interface

These decisions belong to later phases and should not be treated as established requirements at this point.

---

# 6.29 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

Official SysML information and specification resources.

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm)

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

Official documentation for battery SOC estimation using battery models and Kalman filtering.

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html)

### [MATLAB-02] MathWorks

**Title:** Battery State of Charge Estimation Using Deep Learning
**Organization:** MathWorks

Official documentation covering data-driven battery SOC estimation and MATLAB/Simulink integration.

[MathWorks - Battery State of Charge Estimation Using Deep Learning](https://www.mathworks.com/help/deeplearning/ug/battery-state-of-charge-estimation-using-deep-learning.html)

---

# 6.30 Status

| Item                                 | Status           |
| ------------------------------------ | ---------------- |
| System purpose                       | Established      |
| System boundary                      | Established      |
| External entities                    | Established      |
| Inputs                               | Preliminary      |
| Output                               | Established      |
| Functional decomposition             | Established      |
| Logical architecture                 | Preliminary      |
| Interfaces                           | Preliminary      |
| Operating modes                      | Preliminary      |
| System requirements                  | Initial baseline |
| SysML mapping                        | Established      |
| Detailed SysML model                 | Pending Phase 2  |
| Physical architecture                | Pending          |
| Detailed implementation architecture | Pending          |
| Hybrid architecture                  | Pending          |
