# Logical Architecture

**Document:** Logical Architecture
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-07
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 7.1 Purpose

This document defines the logical architecture of the Hybrid Battery SOC Estimation System.

The logical architecture allocates the functions defined in `06-functional-decomposition.md` to logical system elements.

The architecture answers:

> What logical elements perform the required functions, and how do they interact?

The architecture remains independent from specific implementation files, MATLAB scripts, Simulink subsystems, and hardware.

---

# 7.2 Architecture Principles

The architecture follows these principles:

1. Separate data processing from estimation.
2. Separate the battery model from the estimation algorithms.
3. Keep model-based and data-driven estimators as distinct logical elements.
4. Keep evaluation separate from estimation.
5. Keep verification functions separate from estimator execution.
6. Maintain traceability between requirements, functions, and architecture.
7. Avoid fixing implementation details before the relevant engineering activity.

---

# 7.3 Top-Level Logical Architecture

The System of Interest is decomposed into the following logical blocks:

```text id="8t7f0w"
┌──────────────────────────────────────────────────────────────┐
│              Hybrid Battery SOC Estimation System            │
│                                                              │
│  ┌────────────────┐                                          │
│  │ Data Processing│                                          │
│  └───────┬────────┘                                          │
│          │                                                   │
│          ▼                                                   │
│  ┌────────────────┐       ┌─────────────────┐               │
│  │ Battery Model  │──────►│ EKF Estimator   │               │
│  └────────────────┘       └────────┬────────┘               │
│                                    │                         │
│  ┌────────────────┐                │                         │
│  │ AI Estimators  │────────────────┤                         │
│  └────────────────┘                │                         │
│                                    ▼                         │
│                         ┌────────────────────┐                │
│                         │ Hybrid Estimator   │                │
│                         └─────────┬──────────┘                │
│                                   │                           │
│                                   ▼                           │
│                         ┌────────────────────┐                │
│                         │ SOC Output         │                │
│                         └─────────┬──────────┘                │
│                                   │                           │
│                                   ▼                           │
│                         ┌────────────────────┐                │
│                         │ Evaluation System  │                │
│                         └────────────────────┘                │
└──────────────────────────────────────────────────────────────┘
```

Verification functions interact with the system across the relevant execution stages.

---

# 7.4 Logical Blocks

| Block ID | Logical Block         | Primary Responsibility                 |
| -------- | --------------------- | -------------------------------------- |
| LB-001   | SOC Estimation System | Top-level system                       |
| LB-002   | Data Processing       | Validate and preprocess measurements   |
| LB-003   | Battery Model         | Represent battery electrical behavior  |
| LB-004   | EKF Estimator         | Model-based SOC estimation             |
| LB-005   | AI Estimator Suite    | Data-driven SOC estimation             |
| LB-006   | Hybrid Estimator      | Combine selected estimator information |
| LB-007   | SOC Output Interface  | Provide estimated SOC                  |
| LB-008   | Evaluation System     | Evaluate estimator performance         |
| LB-009   | Verification System   | Execute and record verification        |
| LB-010   | Configuration Manager | Manage parameters and initialization   |

---

# 7.5 LB-001 - SOC Estimation System

### Responsibility

The top-level logical block representing the System of Interest.

### Inputs

* battery measurement data;
* configuration;
* estimator parameters;
* battery model parameters.

### Outputs

* estimated SOC;
* diagnostic information where implemented;
* evaluation outputs through the development environment.

### Contains

* Data Processing;
* Battery Model;
* EKF Estimator;
* AI Estimator Suite;
* Hybrid Estimator;
* SOC Output Interface;
* Configuration Manager.

---

# 7.6 LB-002 - Data Processing

### Responsibility

Process battery measurement data before they are supplied to the estimation algorithms.

### Functions

* F-010 Acquire Input Data;
* F-020 Validate Input Data;
* F-030 Preprocess Measurements.

### Inputs

* voltage;
* current;
* temperature where required;
* time information.

### Outputs

* validated measurements;
* processed measurements;
* data-quality status.

### Interfaces

```text id="5x4g6r"
Raw Measurements
      ↓
Data Processing
      ↓
Processed Measurements
```

---

# 7.7 LB-003 - Battery Model

### Responsibility

Represent the relevant electrical behavior required for model-based SOC estimation.

### Functions

* F-050 Execute Battery Model.

### Inputs

* current;
* SOC state;
* battery parameters;
* model state.

### Outputs

* predicted voltage;
* model state;
* model-related information.

### Notes

The exact battery model structure is not fixed at this stage.

The model selection will be performed during the battery model development phase.

---

# 7.8 LB-004 - EKF Estimator

### Responsibility

Estimate SOC using the Extended Kalman Filter.

### Functions

* F-061 Execute EKF.

### Inputs

* processed current;
* measured voltage;
* battery model information;
* estimator state;
* covariance parameters.

### Outputs

* estimated SOC;
* updated state;
* covariance information where implemented.

### Logical Interaction

```text id="b9tq4j"
Processed Measurements
          │
          ▼
     ┌─────────┐
     │   EKF   │◄──── Battery Model
     └────┬────┘
          │
          ▼
      EKF SOC
```

---

# 7.9 LB-005 - AI Estimator Suite

### Responsibility

Provide data-driven SOC estimation methods.

### Internal Elements

```text id="6w8z3f"
AI Estimator Suite
│
├── KNN Estimator
├── ANN Estimator
├── ANFIS Estimator
└── Decision Tree Estimator
```

### Functions

* F-062 Execute KNN;
* F-063 Execute ANN;
* F-064 Execute ANFIS;
* F-065 Execute Decision Tree.

### Inputs

* processed measurement features;
* trained estimator models.

### Outputs

* individual SOC estimates.

---

# 7.10 KNN Estimator

### Responsibility

Generate SOC estimates using a trained KNN model.

### Inputs

* selected input features;
* trained KNN model.

### Output

* KNN SOC estimate.

---

# 7.11 ANN Estimator

### Responsibility

Generate SOC estimates using a trained Artificial Neural Network.

### Inputs

* selected input features;
* trained ANN model.

### Output

* ANN SOC estimate.

---

# 7.12 ANFIS Estimator

### Responsibility

Generate SOC estimates using a trained ANFIS model.

### Inputs

* selected input features;
* trained ANFIS model.

### Output

* ANFIS SOC estimate.

---

# 7.13 Decision Tree Estimator

### Responsibility

Generate SOC estimates using a trained Decision Tree model.

### Inputs

* selected input features;
* trained Decision Tree model.

### Output

* Decision Tree SOC estimate.

---

# 7.14 LB-006 - Hybrid Estimator

### Responsibility

Combine information from selected baseline estimators to produce a hybrid SOC estimate.

### Functions

* F-100 Configure Hybrid Estimator;
* F-110 Execute Hybrid Estimator.

### Inputs

Potential inputs include:

* EKF SOC;
* AI estimator SOC;
* residual or error information;
* hybrid configuration.

### Output

* hybrid SOC estimate.

### Architecture

```text id="o7u9a8"
       EKF SOC ───────────┐
                          │
                          ▼
                   ┌──────────────┐
                   │    Hybrid    │
                   │   Estimator  │
                   └──────┬───────┘
                          ▲
                          │
       AI SOC ────────────┘
                          │
                          ▼
                    Hybrid SOC
```

The exact fusion strategy remains open.

---

# 7.15 LB-007 - SOC Output Interface

### Responsibility

Provide the final estimated SOC to downstream functions.

### Input

* selected SOC estimate.

### Output

[
\widehat{SOC}
]

### Possible Additional Outputs

* estimator status;
* validity flag;
* timestamp;
* diagnostic information.

Only SOC is mandatory for the baseline system.

---

# 7.16 LB-008 - Evaluation System

### Responsibility

Evaluate SOC estimation performance using an independent reference.

### Functions

* F-080 Evaluate SOC Estimate;
* F-090 Compare Estimators.

### Inputs

* estimated SOC;
* reference SOC;
* operating condition metadata.

### Outputs

* error;
* MAE;
* RMSE;
* maximum absolute error;
* comparison results;
* plots and reports.

### Boundary

The Evaluation System is not part of the estimator's operational calculation.

It is a development and verification element.

---

# 7.17 LB-009 - Verification System

### Responsibility

Execute verification activities and retain traceable evidence.

### Functions

* F-120 Generate Verification Evidence.

### Inputs

* requirements;
* test cases;
* test inputs;
* test outputs;
* evaluation results.

### Outputs

* verification status;
* test evidence;
* traceability records.

---

# 7.18 LB-010 - Configuration Manager

### Responsibility

Provide controlled configuration and initialization information.

### Inputs

* engineer configuration;
* estimator parameters;
* battery model parameters;
* initial conditions.

### Outputs

* validated configuration;
* estimator configuration;
* model configuration.

### Related Functions

* F-040 Initialize Estimation;
* configuration-related parts of F-100.

---

# 7.19 Logical Interfaces

The main logical interfaces are:

| Interface ID | Interface                       | Main Information                           |
| ------------ | ------------------------------- | ------------------------------------------ |
| IF-001       | Measurement Interface           | Voltage, current, temperature, time        |
| IF-002       | Processed Measurement Interface | Validated and processed measurements       |
| IF-003       | Battery Model Interface         | Model state, parameters, predicted voltage |
| IF-004       | EKF Interface                   | State, measurements, SOC                   |
| IF-005       | AI Estimator Interface          | Features, models, SOC                      |
| IF-006       | Hybrid Estimator Interface      | Baseline SOC outputs and fusion data       |
| IF-007       | SOC Output Interface            | Estimated SOC                              |
| IF-008       | Evaluation Interface            | Estimated SOC, reference SOC               |
| IF-009       | Verification Interface          | Tests, results, evidence                   |
| IF-010       | Configuration Interface         | Parameters and initial conditions          |

---

# 7.20 IF-001 - Measurement Interface

### Direction

External measurement source → Data Processing

### Information

* voltage (V);
* current (I);
* temperature (T), where applicable;
* timestamp (t).

### Constraints

Units and sampling information shall be documented.

---

# 7.21 IF-002 - Processed Measurement Interface

### Direction

Data Processing → Estimators

### Information

* processed voltage;
* processed current;
* processed temperature where applicable;
* synchronized timestamp;
* validity status.

---

# 7.22 IF-003 - Battery Model Interface

### Direction

Battery Model ↔ EKF

### Information

* model state;
* predicted voltage;
* battery parameters;
* state transition information.

The exact interface content will be refined after the battery model is selected.

---

# 7.23 IF-004 - EKF Interface

### Direction

Measurements ↔ EKF

### Information

* measured voltage;
* current;
* model state;
* estimator state;
* covariance information;
* SOC estimate.

---

# 7.24 IF-005 - AI Estimator Interface

### Direction

Data Processing → AI Estimator Suite

### Information

* selected features;
* normalized features where applicable;
* trained model.

### Output

* SOC estimate.

---

# 7.25 IF-006 - Hybrid Estimator Interface

### Direction

EKF / AI Estimator Suite → Hybrid Estimator

### Information

* EKF SOC;
* KNN SOC;
* ANN SOC;
* ANFIS SOC;
* Decision Tree SOC;
* selected diagnostic information.

Not every signal must be used by the final hybrid architecture.

---

# 7.26 IF-007 - SOC Output Interface

### Direction

Estimator → Evaluation / External Consumer

### Information

[
\widehat{SOC}
]

Potential metadata:

* timestamp;
* validity;
* estimator ID.

---

# 7.27 IF-008 - Evaluation Interface

### Direction

SOC Output → Evaluation System

### Information

* estimated SOC;
* reference SOC;
* timestamps;
* test condition metadata.

---

# 7.28 IF-009 - Verification Interface

### Direction

Verification System ↔ System of Interest

### Information

* test inputs;
* configuration;
* system outputs;
* expected results;
* verification evidence.

---

# 7.29 IF-010 - Configuration Interface

### Direction

Configuration Manager → System Elements

### Information

* initial SOC;
* battery model parameters;
* estimator parameters;
* preprocessing parameters;
* test configuration.

---

# 7.30 Logical Data Flow

The principal data flow is:

```text id="bq2c76"
              Measurements
                   │
                   ▼
          ┌─────────────────┐
          │ Data Processing │
          └────────┬────────┘
                   │
             Processed Data
                   │
          ┌────────┴────────┐
          │                 │
          ▼                 ▼
  ┌──────────────┐   ┌──────────────┐
  │ Battery Model│   │ AI Estimators│
  └──────┬───────┘   └──────┬───────┘
         │                  │
         ▼                  │
    ┌─────────┐             │
    │   EKF   │             │
    └────┬────┘             │
         │                  │
         └────────┬─────────┘
                  ▼
          ┌──────────────┐
          │Hybrid Est.   │
          └──────┬───────┘
                 │
                 ▼
             SOC Output
                 │
                 ▼
             Evaluation
```

---

# 7.31 Logical Control Flow

The logical control sequence is:

```text id="wz5z2m"
Configure
   ↓
Initialize
   ↓
Acquire Data
   ↓
Validate Data
   ↓
Preprocess
   ↓
Estimate
   ↓
Generate SOC
   ↓
Evaluate
   ↓
Compare
   ↓
Hybrid Estimation
   ↓
Verify
```

Not every execution mode will require every step.

For example, a single estimator evaluation may stop after SOC generation and evaluation.

---

# 7.32 Architecture Modes

The architecture supports several logical modes.

### Mode 1 - EKF

```text
Data Processing
      ↓
Battery Model
      ↓
EKF
      ↓
SOC
```

### Mode 2 - AI

```text
Data Processing
      ↓
AI Estimator
      ↓
SOC
```

### Mode 3 - Estimator Comparison

```text
Data Processing
      │
      ├── EKF
      ├── KNN
      ├── ANN
      ├── ANFIS
      └── Decision Tree
              ↓
          Evaluation
```

### Mode 4 - Hybrid

```text
Data Processing
      │
      ├── EKF
      └── AI Estimator
              ↓
       Hybrid Estimator
              ↓
             SOC
```

### Mode 5 - Verification

```text
Test Configuration
       ↓
System Under Test
       ↓
Test Output
       ↓
Evaluation
       ↓
Verification Evidence
```

---

# 7.33 Functional Allocation

| Function                             | Logical Block |
| ------------------------------------ | ------------- |
| F-001 Estimate Battery SOC           | LB-001        |
| F-010 Acquire Input Data             | LB-002        |
| F-020 Validate Input Data            | LB-002        |
| F-030 Preprocess Measurements        | LB-002        |
| F-040 Initialize Estimation          | LB-010        |
| F-050 Execute Battery Model          | LB-003        |
| F-061 Execute EKF                    | LB-004        |
| F-062 Execute KNN                    | LB-005        |
| F-063 Execute ANN                    | LB-005        |
| F-064 Execute ANFIS                  | LB-005        |
| F-065 Execute Decision Tree          | LB-005        |
| F-070 Generate SOC Output            | LB-007        |
| F-080 Evaluate SOC Estimate          | LB-008        |
| F-090 Compare Estimators             | LB-008        |
| F-100 Configure Hybrid Estimator     | LB-006        |
| F-110 Execute Hybrid Estimator       | LB-006        |
| F-120 Generate Verification Evidence | LB-009        |

---

# 7.34 Requirement to Architecture Traceability

| Requirement Group | Logical Element                                |
| ----------------- | ---------------------------------------------- |
| SYS-REQ           | LB-001                                         |
| FUNC-REQ          | LB-002, LB-003, LB-004, LB-005, LB-006, LB-007 |
| NFR-REQ           | LB-001, LB-009, LB-010                         |
| PERF-REQ          | LB-008                                         |
| BAT-REQ           | LB-003                                         |
| EST-REQ           | LB-004, LB-005                                 |
| HYB-REQ           | LB-006                                         |
| DATA-REQ          | LB-002                                         |
| MBSE-REQ          | LB-009                                         |
| VV-REQ            | LB-008, LB-009                                 |

---

# 7.35 Preliminary SysML Block Structure

The logical architecture can be represented as:

```text id="x4xwzo"
block HybridBatterySOCEstimationSystem

    parts:
        dataProcessing : DataProcessing
        batteryModel : BatteryModel
        ekfEstimator : EKFEstimator
        aiEstimators : AIEstimatorSuite
        hybridEstimator : HybridEstimator
        socOutput : SOCOutputInterface
        evaluation : EvaluationSystem
        verification : VerificationSystem
        configuration : ConfigurationManager
```

The internal block relationships will be represented in a SysML Internal Block Diagram.

---

# 7.36 Preliminary SysML Ports

The top-level system may expose:

```text id="r6u6cy"
input ports:
    measurementInput
    configurationInput
    referenceSOCInput

output ports:
    estimatedSOC
    evaluationOutput
    verificationOutput
```

The reference SOC input belongs to the evaluation context and shall not be connected to the operational estimator path.

---

# 7.37 Architecture Constraints

### ARCH-CON-001

The reference SOC shall not directly feed the operational SOC estimator.

### ARCH-CON-002

The evaluation system shall remain logically separated from the estimator.

### ARCH-CON-003

The hybrid estimator shall not be treated as the only estimator before baseline comparison is completed.

### ARCH-CON-004

AI estimators shall be independently evaluable.

### ARCH-CON-005

The battery model shall remain independently identifiable and testable.

### ARCH-CON-006

Logical architecture shall not assume specific physical hardware.

---

# 7.38 Architecture Assumptions

### ARCH-ASSUMP-001

The selected dataset provides sufficient signals for at least one estimator architecture.

### ARCH-ASSUMP-002

The battery model can expose the information required by the EKF.

### ARCH-ASSUMP-003

AI estimators can be trained using the available dataset.

### ARCH-ASSUMP-004

The evaluation framework can align estimated SOC and reference SOC.

### ARCH-ASSUMP-005

The selected implementation environment can execute the required estimation models.

---

# 7.39 Engineering Decisions

### DEC-ARCH-001 - Logical Separation of Estimators

The EKF and AI estimator suite are separate logical blocks.

**Reason:** This supports independent development, comparison, verification, and traceability.

### DEC-ARCH-002 - Dedicated Evaluation Block

Evaluation is modeled as a separate logical block.

**Reason:** Evaluation depends on reference information that must remain independent of the estimator.

### DEC-ARCH-003 - Dedicated Hybrid Block

The hybrid estimator is a separate logical block.

**Reason:** It represents a distinct system function and allows its architecture to change without modifying the baseline estimators.

### DEC-ARCH-004 - Configuration Manager

Configuration is represented as a logical function rather than embedded in every estimator.

**Reason:** Centralized configuration improves consistency and traceability.

### DEC-ARCH-005 - Hardware Independence

The logical architecture does not contain physical hardware elements.

**Reason:** Physical implementation belongs to the later realization stage.

---

# 7.40 Architecture Acceptance Criteria

| ID           | Criterion                                          |
| ------------ | -------------------------------------------------- |
| ARCH-ACC-001 | Major logical blocks are identified                |
| ARCH-ACC-002 | Functions are allocated to logical blocks          |
| ARCH-ACC-003 | Major interfaces are identified                    |
| ARCH-ACC-004 | Data flow is documented                            |
| ARCH-ACC-005 | Control flow is documented                         |
| ARCH-ACC-006 | Architecture modes are defined                     |
| ARCH-ACC-007 | Requirements trace to architecture                 |
| ARCH-ACC-008 | Evaluation is separated from estimation            |
| ARCH-ACC-009 | Reference SOC is isolated from estimator execution |
| ARCH-ACC-010 | Architecture remains implementation-independent    |

---

# 7.41 Next Activity

The next document is:

**`08-physical-architecture.md`**

The logical architecture answers:

> What logical elements perform the functions?

The physical architecture will define the realization environment, including the relationship between:

* MATLAB;
* Simulink;
* dataset storage;
* model execution;
* AI models;
* EKF implementation;
* MIL;
* SIL;
* software artifacts.

At this point, we will begin connecting the MBSE model to the actual engineering toolchain.

---

# 7.42 References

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
