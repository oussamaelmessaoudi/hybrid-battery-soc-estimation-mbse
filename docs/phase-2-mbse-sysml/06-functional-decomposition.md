# Functional Decomposition

**Document:** Functional Decomposition
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-06
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 6.1 Purpose

This document defines the functional decomposition of the Hybrid Battery SOC Estimation System.

The functional model translates the previously defined use cases into system functions.

The central question is:

> What must the system do?

The functional decomposition intentionally avoids premature implementation decisions.

The relationship is:

```text
Requirements
     ↓
Use Cases
     ↓
System Function
     ↓
Subfunctions
     ↓
Logical Architecture
     ↓
Implementation
```

---

# 6.2 Top-Level System Function

The primary system function is:

**F-001 - Estimate Battery State of Charge**

The function shall transform available battery measurement information into an SOC estimate.

Conceptually:

```text
Battery Measurements
        │
        ▼
┌──────────────────────────────┐
│ F-001 Estimate Battery SOC   │
└──────────────┬───────────────┘
               │
               ▼
          Estimated SOC
```

---

# 6.3 Functional Hierarchy

The top-level function is decomposed as follows:

```text
F-001 Estimate Battery SOC
│
├── F-010 Acquire Input Data
│
├── F-020 Validate Input Data
│
├── F-030 Preprocess Measurements
│
├── F-040 Initialize Estimation
│
├── F-050 Execute Battery Model
│
├── F-060 Execute SOC Estimator
│   │
│   ├── F-061 Execute EKF
│   ├── F-062 Execute KNN
│   ├── F-063 Execute ANN
│   ├── F-064 Execute ANFIS
│   └── F-065 Execute Decision Tree
│
├── F-070 Generate SOC Output
│
├── F-080 Evaluate SOC Estimate
│
├── F-090 Compare Estimators
│
├── F-100 Configure Hybrid Estimator
│
├── F-110 Execute Hybrid Estimator
│
└── F-120 Generate Verification Evidence
```

---

# 6.4 F-001 - Estimate Battery SOC

### Purpose

Estimate the State of Charge of the battery from available measurement information.

### Inputs

* voltage;
* current;
* temperature when required;
* time or sampling information;
* estimator configuration;
* initial conditions;
* battery model parameters where required.

### Outputs

* estimated SOC;
* estimator status;
* diagnostic information where implemented.

### Main Behavior

```text
Receive Measurements
        ↓
Validate Data
        ↓
Preprocess Data
        ↓
Initialize / Update State
        ↓
Execute Estimation
        ↓
Generate SOC
        ↓
Output SOC
```

### Related Requirements

* SYS-REQ-001
* SYS-REQ-002
* SYS-REQ-003
* FUNC-REQ-001
* FUNC-REQ-002
* FUNC-REQ-005
* FUNC-REQ-006

---

# 6.5 F-010 - Acquire Input Data

### Purpose

Receive the measurements required by the selected estimation method.

### Inputs

* battery voltage;
* battery current;
* battery temperature where applicable;
* timestamp or sampling information.

### Output

Validated input data candidate.

### Subfunctions

```text
F-011 Receive Voltage
F-012 Receive Current
F-013 Receive Temperature
F-014 Receive Time Information
```

Temperature is conditional because not every estimator architecture necessarily requires it.

### Related Requirements

* FUNC-REQ-001
* DATA-REQ-001
* DATA-REQ-002
* DATA-REQ-003
* DATA-REQ-004

---

# 6.6 F-020 - Validate Input Data

### Purpose

Determine whether the received measurement data are suitable for processing.

### Inputs

* raw measurements.

### Outputs

* valid measurements;
* invalid-data indication.

### Checks

Potential checks include:

* missing values;
* invalid numerical values;
* unexpected units;
* timestamp consistency;
* signal synchronization;
* physically unreasonable measurements.

The exact numerical limits shall be defined during Phase 3 after the dataset is selected.

### Related Requirements

* FUNC-REQ-003
* NFR-REQ-005
* NFR-REQ-006
* DATA-REQ-010

---

# 6.7 F-030 - Preprocess Measurements

### Purpose

Transform validated measurement data into the format required by the estimation algorithms.

### Inputs

* validated voltage;
* validated current;
* validated temperature where applicable;
* timing information.

### Outputs

* processed measurements.

### Possible Operations

* unit conversion;
* synchronization;
* resampling where justified;
* normalization;
* filtering;
* scaling;
* removal or handling of invalid samples.

Not all operations are mandatory.

The final preprocessing chain shall be determined after dataset inspection.

### Related Requirements

* FUNC-REQ-002
* DATA-REQ-007
* DATA-REQ-008
* NFR-REQ-005
* NFR-REQ-006

---

# 6.8 F-040 - Initialize Estimation

### Purpose

Prepare the estimation process before the first estimation sample.

### Inputs

* initial SOC;
* estimator parameters;
* battery model parameters;
* initial state;
* uncertainty parameters.

### Outputs

* initialized estimator state.

### Subfunctions

```text
F-041 Set Initial SOC
F-042 Set Initial State
F-043 Load Model Parameters
F-044 Load Estimator Parameters
F-045 Validate Initialization
```

### Related Requirements

* FUNC-REQ-004
* EST-REQ-002
* EST-REQ-003
* EST-REQ-004

---

# 6.9 F-050 - Execute Battery Model

### Purpose

Represent the relevant electrical behavior of the battery for model-based SOC estimation.

### Inputs

* current;
* SOC state;
* battery model parameters;
* previous model state.

### Outputs

* predicted battery state;
* predicted voltage;
* model state information.

### Conceptual Function

```text
Current
   │
   ▼
Battery Model
   │
   ├── SOC State
   ├── Internal State
   └── Predicted Voltage
```

The specific model structure is intentionally not fixed here.

The model may later use an equivalent-circuit representation suitable for EKF implementation.

### Related Requirements

* BAT-REQ-001
* BAT-REQ-002
* BAT-REQ-003
* BAT-REQ-004
* BAT-REQ-005

---

# 6.10 F-060 - Execute SOC Estimator

### Purpose

Execute the selected SOC estimation algorithm.

### Inputs

* processed measurements;
* estimator parameters;
* battery model information where required;
* estimator state.

### Outputs

* SOC estimate;
* updated estimator state.

### Subfunctions

```text
F-061 Execute EKF
F-062 Execute KNN
F-063 Execute ANN
F-064 Execute ANFIS
F-065 Execute Decision Tree
```

---

# 6.11 F-061 - Execute EKF

### Purpose

Estimate SOC using an Extended Kalman Filter.

### Inputs

* battery model;
* current;
* measured voltage;
* temperature where required;
* previous state;
* process noise information;
* measurement noise information.

### Outputs

* estimated state;
* estimated SOC;
* covariance information where implemented.

### Conceptual Flow

```text
Previous State
      │
      ▼
Prediction
      │
      ▼
Predicted State
      │
Measured Voltage
      │
      ▼
Measurement Update
      │
      ▼
Updated State
      │
      ▼
Estimated SOC
```

### Related Requirements

* EST-REQ-001
* EST-REQ-002
* EST-REQ-003
* EST-REQ-004

---

# 6.12 F-062 - Execute KNN

### Purpose

Estimate SOC using a trained KNN model.

### Inputs

* selected measurement features;
* trained KNN model.

### Outputs

* estimated SOC.

### Main Flow

```text
Measurement Features
        ↓
Feature Processing
        ↓
KNN Model
        ↓
SOC Estimate
```

### Related Requirements

* EST-REQ-005
* EST-REQ-009
* EST-REQ-010
* EST-REQ-011

---

# 6.13 F-063 - Execute ANN

### Purpose

Estimate SOC using a trained Artificial Neural Network.

### Inputs

* selected measurement features;
* trained ANN model.

### Outputs

* estimated SOC.

### Main Flow

```text
Measurement Features
        ↓
Feature Processing
        ↓
ANN
        ↓
SOC Estimate
```

### Related Requirements

* EST-REQ-006
* EST-REQ-009
* EST-REQ-010
* EST-REQ-011

---

# 6.14 F-064 - Execute ANFIS

### Purpose

Estimate SOC using an Adaptive Neuro-Fuzzy Inference System.

### Inputs

* selected measurement features;
* trained ANFIS model.

### Outputs

* estimated SOC.

### Main Flow

```text
Measurement Features
        ↓
ANFIS
        ↓
SOC Estimate
```

### Related Requirements

* EST-REQ-007
* EST-REQ-009
* EST-REQ-010
* EST-REQ-011

---

# 6.15 F-065 - Execute Decision Tree

### Purpose

Estimate SOC using a trained Decision Tree model.

### Inputs

* selected measurement features;
* trained Decision Tree model.

### Outputs

* estimated SOC.

### Main Flow

```text
Measurement Features
        ↓
Decision Tree
        ↓
SOC Estimate
```

### Related Requirements

* EST-REQ-008
* EST-REQ-009
* EST-REQ-010
* EST-REQ-011

---

# 6.16 F-070 - Generate SOC Output

### Purpose

Produce the SOC estimate in the defined output format.

### Inputs

* estimator output.

### Outputs

[
\widehat{SOC}_k
]

### Functional Requirements

The function shall:

1. receive the estimator output;
2. associate it with the corresponding sample;
3. apply output validity rules where defined;
4. provide the estimated SOC to downstream evaluation or system functions.

### Related Requirements

* SYS-REQ-002
* FUNC-REQ-006

---

# 6.17 F-080 - Evaluate SOC Estimate

### Purpose

Quantify the performance of an SOC estimator.

### Inputs

* estimated SOC;
* reference SOC.

### Outputs

* estimation error;
* performance metrics;
* evaluation result.

### Error

[
e_k = SOC_{ref,k} - \widehat{SOC}_k
]

### Candidate Metrics

Mean Absolute Error:

[
MAE =
\frac{1}{N}
\sum_{k=1}^{N}
|e_k|
]

Root Mean Square Error:

[
RMSE =
\sqrt{
\frac{1}{N}
\sum_{k=1}^{N}
e_k^2
}
]

Maximum Absolute Error:

[
E_{max} =
\max_k |e_k|
]

The final metric set will be established before the formal estimator comparison.

### Related Requirements

* PERF-REQ-001
* PERF-REQ-002
* PERF-REQ-005

---

# 6.18 F-090 - Compare Estimators

### Purpose

Compare the performance of the implemented SOC estimators under common conditions.

### Inputs

* EKF results;
* KNN results;
* ANN results;
* ANFIS results;
* Decision Tree results;
* common evaluation data.

### Outputs

* comparison metrics;
* comparative plots;
* evaluation summary.

### Functional Flow

```text
             ┌── EKF
             ├── KNN
Common Data ├── ANN
             ├── ANFIS
             └── Decision Tree
                    │
                    ▼
              Evaluation
                    │
                    ▼
             Comparison Results
```

### Related Requirements

* PERF-REQ-003
* EST-REQ-009
* EST-REQ-010

---

# 6.19 F-100 - Configure Hybrid Estimator

### Purpose

Define the architecture and parameters of the hybrid SOC estimator.

### Inputs

* individual estimator results;
* selected architecture;
* hybrid parameters.

### Outputs

* hybrid estimator configuration.

### Functional Flow

```text
Individual Estimator Results
            ↓
Performance Analysis
            ↓
Architecture Selection
            ↓
Hybrid Configuration
```

### Related Requirements

* HYB-REQ-001
* HYB-REQ-002
* HYB-REQ-004

---

# 6.20 F-110 - Execute Hybrid Estimator

### Purpose

Generate an SOC estimate using the selected hybrid architecture.

### Inputs

* model-based estimator output;
* AI estimator output;
* hybrid configuration.

### Outputs

* hybrid SOC estimate.

### Conceptual Flow

```text
              EKF
               │
               ▼
        ┌──────────────┐
        │              │
        │    Hybrid    │
        │  Estimation  │
        │              │
        └──────┬───────┘
               ▲
               │
          AI Estimator
               │
               ▼
        Hybrid SOC Output
```

The exact fusion mechanism shall be selected after individual estimator evaluation.

Possible future mechanisms include:

* weighted fusion;
* error-based selection;
* rule-based switching;
* residual-based correction;
* learned fusion.

No specific mechanism is considered approved at this stage.

### Related Requirements

* HYB-REQ-001
* HYB-REQ-002
* HYB-REQ-003
* HYB-REQ-004

---

# 6.21 F-120 - Generate Verification Evidence

### Purpose

Produce traceable evidence for requirement verification.

### Inputs

* requirement;
* test case;
* test configuration;
* test inputs;
* test outputs;
* evaluation metrics.

### Outputs

* verification record;
* pass/fail status where applicable;
* supporting evidence.

### Functional Flow

```text
Requirement
    ↓
Verification Method
    ↓
Test / Analysis / Inspection
    ↓
Evidence
    ↓
Requirement Status
```

### Related Requirements

* MBSE-REQ-002
* VV-REQ-004
* VV-REQ-005
* VV-REQ-007

---

# 6.22 End-to-End Functional Flow

The overall functional sequence is:

```text
                 ┌────────────────────┐
                 │ Battery Measurement│
                 └─────────┬──────────┘
                           ↓
                 F-010 Acquire Data
                           ↓
                 F-020 Validate Data
                           ↓
                 F-030 Preprocess
                           ↓
                 F-040 Initialize
                           ↓
                 F-050 Battery Model
                           ↓
                 F-060 SOC Estimator
                           │
          ┌────────────────┼─────────────────┐
          ↓                ↓                 ↓
        EKF               AI             Other
          │                │
          └────────────────┘
                   ↓
            F-070 SOC Output
                   ↓
          F-080 Evaluation
                   ↓
          F-090 Comparison
                   ↓
          F-100 Hybrid Config
                   ↓
          F-110 Hybrid Estimate
                   ↓
          F-120 Verification
```

This represents the logical functional flow, not the final software architecture.

---

# 6.23 Functional Inputs and Outputs

| Function | Main Inputs              | Main Outputs            |
| -------- | ------------------------ | ----------------------- |
| F-010    | Measurements             | Input data              |
| F-020    | Input data               | Validated data          |
| F-030    | Validated data           | Processed data          |
| F-040    | Initial conditions       | Initial estimator state |
| F-050    | Current, SOC, parameters | Model state, voltage    |
| F-061    | Measurements, model      | EKF SOC                 |
| F-062    | Features, KNN model      | KNN SOC                 |
| F-063    | Features, ANN model      | ANN SOC                 |
| F-064    | Features, ANFIS model    | ANFIS SOC               |
| F-065    | Features, DT model       | DT SOC                  |
| F-070    | Estimator output         | SOC                     |
| F-080    | SOC, reference           | Metrics                 |
| F-090    | Estimator results        | Comparison              |
| F-100    | Estimator results        | Hybrid configuration    |
| F-110    | Estimator outputs        | Hybrid SOC              |
| F-120    | Test data                | Verification evidence   |

---

# 6.24 Functional Dependencies

The principal dependencies are:

```text
F-010
  ↓
F-020
  ↓
F-030
  ↓
F-040
  ↓
F-050
  ↓
F-060
  ↓
F-070
  ↓
F-080
  ↓
F-090
  ↓
F-100
  ↓
F-110
```

Verification functions operate across this chain.

---

# 6.25 Functional Interfaces

The major functional interfaces are:

### IF-FUNC-001 - Measurement Interface

Carries:

* voltage;
* current;
* temperature where required;
* time.

### IF-FUNC-002 - Model Interface

Carries:

* battery state;
* model parameters;
* predicted electrical behavior.

### IF-FUNC-003 - Estimator Interface

Carries:

* processed measurements;
* estimator state;
* model information;
* SOC estimate.

### IF-FUNC-004 - Evaluation Interface

Carries:

* estimated SOC;
* reference SOC.

### IF-FUNC-005 - Verification Interface

Carries:

* test inputs;
* test outputs;
* evaluation metrics;
* requirement IDs.

---

# 6.26 Functional States

The estimation process can be represented by the following high-level states:

```text
[Idle]
   ↓
[Configured]
   ↓
[Initialized]
   ↓
[Processing]
   ↓
[Estimating]
   ↓
[Output Available]
   ↓
[Evaluation]
   ↓
[Complete]
```

Possible exception states:

```text
[Invalid Configuration]
[Invalid Input]
[Initialization Failure]
[Estimation Failure]
[Test Failure]
```

The formal state machine will be defined later if required.

---

# 6.27 Functional Allocation Principle

Functions shall be allocated to logical system elements based on their purpose rather than implementation convenience.

For example:

```text
Function                  Logical Element

Acquire Data              Data Interface
Validate Data             Data Processing
Preprocess Data           Signal Processing
Battery Model             Battery Model
Execute EKF               EKF Estimator
Execute KNN               AI Estimator
Execute ANN               AI Estimator
Execute ANFIS             AI Estimator
Execute Decision Tree     AI Estimator
Hybrid Estimation         Hybrid Estimator
Evaluation                Evaluation System
Verification              V&V System
```

This allocation is preliminary and will be formalized in the logical architecture.

---

# 6.28 Functional Traceability

| Function | Related Requirements                       | Related Use Cases |
| -------- | ------------------------------------------ | ----------------- |
| F-001    | SYS-REQ-001, SYS-REQ-002                   | UC-005            |
| F-010    | FUNC-REQ-001, DATA-REQ-001 to DATA-REQ-004 | UC-004            |
| F-020    | FUNC-REQ-003, DATA-REQ-010                 | UC-002, UC-004    |
| F-030    | FUNC-REQ-002                               | UC-002, UC-005    |
| F-040    | FUNC-REQ-004, EST-REQ-003                  | UC-003            |
| F-050    | BAT-REQ-001 to BAT-REQ-005                 | UC-003, UC-005    |
| F-061    | EST-REQ-001 to EST-REQ-004                 | UC-005            |
| F-062    | EST-REQ-005                                | UC-005            |
| F-063    | EST-REQ-006                                | UC-005            |
| F-064    | EST-REQ-007                                | UC-005            |
| F-065    | EST-REQ-008                                | UC-005            |
| F-070    | SYS-REQ-002, FUNC-REQ-006                  | UC-005            |
| F-080    | PERF-REQ-001, PERF-REQ-002                 | UC-006            |
| F-090    | PERF-REQ-003                               | UC-007            |
| F-100    | HYB-REQ-001, HYB-REQ-002                   | UC-008            |
| F-110    | HYB-REQ-003                                | UC-008            |
| F-120    | VV-REQ-004, VV-REQ-005                     | UC-011            |

---

# 6.29 Engineering Decisions

### DEC-FUNC-001 - Separate Data Processing from Estimation

Data validation and preprocessing are separate functions from SOC estimation.

**Reason:** This makes data-quality handling explicit and allows preprocessing to be tested independently.

### DEC-FUNC-002 - Separate Battery Model from EKF

The battery model is modeled as an independent function rather than embedding all model behavior inside the EKF.

**Reason:** The battery model can then be independently identified, validated, reused, and tested.

### DEC-FUNC-003 - Keep AI Estimators as Separate Functions

KNN, ANN, ANFIS, and Decision Tree are represented as separate estimator functions.

**Reason:** This allows fair comparison and clear traceability of each method.

### DEC-FUNC-004 - Hybrid Function Remains Open

The internal mechanism of the hybrid estimator is not fixed.

**Reason:** The architecture should be selected using evidence from the baseline estimator evaluation.

### DEC-FUNC-005 - Evaluation Is Outside Estimation

Performance evaluation is modeled separately from the estimator.

**Reason:** The estimator should produce SOC independently of the reference used to judge its performance.

---

# 6.30 Functional Acceptance Criteria

The functional decomposition is acceptable when:

| ID           | Criterion                                         |
| ------------ | ------------------------------------------------- |
| FUNC-ACC-001 | Top-level system function is defined              |
| FUNC-ACC-002 | Major functions are identified                    |
| FUNC-ACC-003 | Functions have defined inputs and outputs         |
| FUNC-ACC-004 | Functional dependencies are documented            |
| FUNC-ACC-005 | Functions trace to requirements                   |
| FUNC-ACC-006 | Functions trace to use cases                      |
| FUNC-ACC-007 | Estimation methods are represented                |
| FUNC-ACC-008 | Evaluation functions are represented              |
| FUNC-ACC-009 | Verification functions are represented            |
| FUNC-ACC-010 | No unsupported implementation details are imposed |

---

# 6.31 Next Activity

The next document is:

**`07-logical-architecture.md`**

The functional model answers:

> What must the system do?

The logical architecture will answer:

> What logical elements perform those functions, and how do they interact?

The first major architecture decomposition will therefore be:

```text
Hybrid Battery SOC Estimation System
│
├── Data Processing
├── Battery Model
├── EKF Estimator
├── AI Estimators
├── Hybrid Estimator
├── Evaluation
└── Verification
```

These elements will then be represented using SysML blocks and interfaces.

---

# 6.32 References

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
