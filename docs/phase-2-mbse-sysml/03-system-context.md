# System Context

**Document:** System Context
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-03
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 3.1 Purpose

This document defines the system context for the Hybrid Battery SOC Estimation System.

The system context establishes:

* the System of Interest;
* the system boundary;
* external entities;
* external interfaces;
* information flows;
* operational context;
* development and evaluation context;
* assumptions and constraints.

The context defined here provides the foundation for the formal system requirements and SysML structural models.

---

# 3.2 System of Interest

The System of Interest is:

**Hybrid Battery SOC Estimation System**

Its primary function is to estimate the State of Charge of a Li-ion battery using measured battery information and estimation algorithms.

The system contains model-based and data-driven estimation functions.

---

# 3.3 System Context Definition

At the highest level:

```text
                         ENGINEERING / DEVELOPMENT CONTEXT

     ┌───────────────────────┐
     │ Project Engineer      │
     │ / Systems Engineer    │
     └───────────┬───────────┘
                 │
          Configuration /
          Model Parameters
                 │
                 ▼
┌─────────────────────────────────────────────────────┐
│                                                     │
│          HYBRID BATTERY SOC ESTIMATION SYSTEM       │
│                                                     │
│  ┌──────────────┐       ┌───────────────────────┐   │
│  │ Measurement  │──────►│ Data / Signal         │   │
│  │ Processing   │       │ Processing            │   │
│  └──────────────┘       └───────────┬───────────┘   │
│                                     │               │
│                      ┌──────────────┼────────────┐  │
│                      ▼              ▼            ▼  │
│                    EKF         AI Estimators   Other│
│                                                 │   │
│                      └──────────────┬────────────┘  │
│                                     ▼               │
│                              Hybrid Estimator       │
│                                     │               │
│                                     ▼               │
│                              Estimated SOC          │
│                                                     │
└───────────────────────┬─────────────────────────────┘
                        │
                        │ Estimated SOC
                        ▼
              ┌────────────────────┐
              │ Verification /     │
              │ Evaluation System  │
              └────────────────────┘
```

This is a logical context representation.

The internal elements will be formally decomposed later.

---

# 3.4 System Boundary

The system boundary includes the SOC estimation logic and the processing required to provide its inputs to the estimators.

### Inside the boundary

* measurement processing;
* data preprocessing;
* battery model;
* EKF;
* AI estimators;
* estimator coordination;
* hybrid estimation;
* SOC output generation;
* estimator diagnostics where required.

### Outside the boundary

* physical battery;
* physical sensors;
* data acquisition hardware;
* dataset generation;
* reference SOC generation;
* vehicle control;
* thermal management;
* cell balancing;
* complete BMS functions.

---

# 3.5 Context Entities

| ID      | Entity                   | Boundary                | Role                                  |
| ------- | ------------------------ | ----------------------- | ------------------------------------- |
| CTX-001 | Li-ion Battery           | External                | Physical source of battery behavior   |
| CTX-002 | Measurement System       | External                | Provides measured signals             |
| CTX-003 | Dataset                  | External                | Provides recorded test data           |
| CTX-004 | Reference SOC            | External                | Provides evaluation reference         |
| CTX-005 | Engineer                 | External                | Provides configuration and parameters |
| CTX-006 | MATLAB/Simulink          | Development Environment | Executes models                       |
| CTX-007 | Verification Environment | External                | Evaluates estimator behavior          |
| CTX-008 | SOC Estimation System    | System of Interest      | Produces estimated SOC                |

---

# 3.6 Operational Context

The conceptual operational context is:

```text
Li-ion Battery
      │
      ▼
Measurement System
      │
      ├── Voltage
      ├── Current
      ├── Temperature
      └── Time
             │
             ▼
      SOC Estimation System
             │
             ▼
        Estimated SOC
```

The estimator operates sequentially over measurement samples.

At sample (k), the system receives the available measurement vector:

[
y_k =
\begin{bmatrix}
V_k \
I_k \
T_k
\end{bmatrix}
]

where temperature is included only when required by the selected estimator architecture.

The system produces:

[
\widehat{SOC}_k
]

---

# 3.7 Development Context

During development, recorded data replace live sensor signals.

```text
                  Offline Development

┌───────────────┐
│ Battery       │
│ Dataset       │
└───────┬───────┘
        │
        │ Recorded Measurements
        ▼
┌──────────────────────────┐
│ SOC Estimation System    │
│                          │
│ MATLAB / Simulink        │
└────────────┬─────────────┘
             │
             │ Estimated SOC
             ▼
      ┌──────────────┐
      │ Evaluation    │
      │ Framework     │
      └──────┬───────┘
             ▲
             │
       Reference SOC
```

This context supports:

* AI training;
* AI validation;
* AI testing;
* battery model identification;
* EKF development;
* estimator comparison;
* MIL;
* SIL.

---

# 3.8 Reference Context

The reference SOC is used only for evaluation.

```text
                   ┌───────────────────┐
                   │ SOC Estimation     │
                   │ System             │
                   └─────────┬─────────┘
                             │
                      Estimated SOC
                             │
                             ▼
                     ┌──────────────┐
                     │ Evaluation   │
                     │ Framework    │
                     └──────┬───────┘
                            ▲
                            │
                      Reference SOC
```

The reference SOC shall not be provided as an input to the deployed estimator.

---

# 3.9 External Information Flows

The main external flows are:

| Flow ID  | Source               | Destination          | Flow                        |
| -------- | -------------------- | -------------------- | --------------------------- |
| FLOW-001 | Battery              | Measurement System   | Physical battery state      |
| FLOW-002 | Measurement System   | SoI                  | Voltage                     |
| FLOW-003 | Measurement System   | SoI                  | Current                     |
| FLOW-004 | Measurement System   | SoI                  | Temperature                 |
| FLOW-005 | Measurement System   | SoI                  | Time / sampling information |
| FLOW-006 | Dataset              | SoI                  | Recorded measurements       |
| FLOW-007 | Engineer             | SoI                  | Configuration               |
| FLOW-008 | Engineer             | SoI                  | Model parameters            |
| FLOW-009 | SoI                  | Evaluation Framework | Estimated SOC               |
| FLOW-010 | Reference SOC        | Evaluation Framework | Reference SOC               |
| FLOW-011 | Evaluation Framework | Engineer             | Performance results         |
| FLOW-012 | MATLAB/Simulink      | SoI                  | Model execution support     |

---

# 3.10 Measurement Interface

The measurement interface represents the information required by the estimator.

Candidate measurement vector:

[
u_k =
\begin{bmatrix}
I_k
\end{bmatrix}
]

and measurement vector:

[
y_k =
\begin{bmatrix}
V_k
\end{bmatrix}
]

Temperature may be included as an additional input:

[
T_k
]

depending on the final battery model and estimator architecture.

The distinction between model input and measurement output will be formalized during the battery model and EKF definition.

---

# 3.11 Data Interface

For offline development, the dataset interface shall contain sufficient information to reconstruct the measurement sequence.

Expected fields include:

```text
timestamp
current
voltage
temperature
reference_SOC
cycle
```

Not all fields are mandatory for every dataset.

The final schema will be defined after the dataset is selected in Phase 3.

---

# 3.12 Configuration Interface

The engineer may provide:

* estimator selection;
* estimator parameters;
* battery model parameters;
* initial conditions;
* preprocessing configuration;
* test configuration.

Configuration values shall be separated from measured data.

---

# 3.13 Output Interface

The primary output is:

[
\widehat{SOC}
]

Potential diagnostic outputs may include:

* estimator status;
* validity flag;
* confidence information;
* innovation or residual;
* error metrics during offline testing.

Diagnostic outputs are not part of the mandatory baseline output unless later requirements justify them.

---

# 3.14 System Context by Development Stage

The context changes as the project progresses.

### Stage 1 - Data Preparation

```text
Dataset
   ↓
Data Processing
   ↓
Prepared Dataset
```

### Stage 2 - Battery Model

```text
Prepared Dataset
   ↓
Battery Model Identification
   ↓
Battery Model
```

### Stage 3 - Estimator Development

```text
Measurements
      ↓
┌─────┴─────┐
▼           ▼
EKF       AI Models
└─────┬─────┘
      ▼
Estimator Outputs
```

### Stage 4 - Hybrid Estimator

```text
EKF Output
    │
    ├──────┐
    │      │
    ▼      ▼
AI Outputs
    │
    └──────┬──────
           ▼
    Hybrid Estimator
           │
           ▼
      Estimated SOC
```

### Stage 5 - Verification

```text
Test Input
    ↓
Estimator
    ↓
Estimated SOC
    ↓
Comparison
    ↑
Reference SOC
    ↓
Test Result
```

---

# 3.15 System Context Constraints

The following constraints apply:

### CTX-CON-001

The estimator is dependent on the quality of its input measurements.

### CTX-CON-002

The estimator shall not be evaluated outside the documented operating range without additional evidence.

### CTX-CON-003

Reference SOC shall be independent from the estimator output.

### CTX-CON-004

Dataset limitations shall be considered when interpreting performance.

### CTX-CON-005

The physical battery is not modeled at the electrochemical level unless later project decisions require it.

### CTX-CON-006

The project is limited to SOC estimation.

---

# 3.16 Context Assumptions

### CTX-ASSUMP-001

Voltage and current measurements are synchronized or can be synchronized during preprocessing.

### CTX-ASSUMP-002

Measurement units are documented or can be reliably determined.

### CTX-ASSUMP-003

The selected dataset provides sufficient information for the intended estimation methods.

### CTX-ASSUMP-004

The selected battery model can represent the relevant battery behavior within the intended operating range.

### CTX-ASSUMP-005

Initial conditions required by the estimator can be defined.

---

# 3.17 Context Scenarios

## Scenario CTX-SC-001 - Offline SOC Estimation

1. Load recorded battery data.
2. Validate data format.
3. Preprocess measurements.
4. Provide measurements to the estimator.
5. Execute the SOC estimator.
6. Produce estimated SOC.
7. Compare estimated SOC with reference SOC.
8. Calculate evaluation metrics.
9. Store results.

---

## Scenario CTX-SC-002 - Sequential Estimation

1. Initialize the estimator.
2. Receive sample (k).
3. Process current and voltage measurements.
4. Update the battery model state.
5. Estimate SOC.
6. Produce (\widehat{SOC}_k).
7. Receive sample (k+1).
8. Repeat.

---

## Scenario CTX-SC-003 - Estimator Comparison

1. Prepare identical test data.
2. Execute EKF.
3. Execute KNN.
4. Execute ANN.
5. Execute ANFIS.
6. Execute Decision Tree.
7. Compare estimator outputs.
8. Evaluate performance.
9. Document results.

---

# 3.18 Context Traceability

| Context Element        | Related Requirement Category |
| ---------------------- | ---------------------------- |
| Battery measurements   | DATA-REQ                     |
| SOC output             | SYS-REQ                      |
| Measurement processing | FUNC-REQ                     |
| Battery model          | BAT-REQ                      |
| EKF                    | EST-REQ                      |
| AI estimators          | EST-REQ                      |
| Hybrid estimator       | HYB-REQ                      |
| Dataset                | DATA-REQ                     |
| Evaluation             | VV-REQ                       |
| Operating range        | PERF-REQ                     |
| Configuration          | NFR-REQ                      |
| Traceability           | MBSE-REQ                     |

---

# 3.19 Engineering Decisions

### DEC-CTX-003-01 - Separate Operational and Development Contexts

The project will explicitly distinguish real-time conceptual operation from offline development.

**Reason:** The project uses recorded datasets for training and evaluation, while the intended estimator represents a sequential real-time function.

### DEC-CTX-003-02 - Reference SOC Is Evaluation-Only

Reference SOC will not be an input to the estimator.

**Reason:** It is required to evaluate the estimator rather than generate the estimate.

### DEC-CTX-003-03 - Temperature Is Conditional

Temperature will be modeled as an input when required by the selected battery model or estimator.

**Reason:** The project should avoid forcing temperature into every architecture without evidence that it is required.

### DEC-CTX-003-04 - Dataset Schema Remains Preliminary

The final dataset fields will not be fixed until Phase 3.

**Reason:** The available signals depend on the selected dataset.

---

# 3.20 Context Acceptance Criteria

The system context is acceptable when:

| ID          | Criterion                                      |
| ----------- | ---------------------------------------------- |
| CTX-ACC-001 | System of Interest is clearly defined          |
| CTX-ACC-002 | System boundary is documented                  |
| CTX-ACC-003 | External entities are identified               |
| CTX-ACC-004 | Main information flows are identified          |
| CTX-ACC-005 | Operational context is defined                 |
| CTX-ACC-006 | Development context is defined                 |
| CTX-ACC-007 | Reference SOC role is defined                  |
| CTX-ACC-008 | Major assumptions are documented               |
| CTX-ACC-009 | Major constraints are documented               |
| CTX-ACC-010 | Context elements can be traced to requirements |

---

# 3.21 Relationship to SysML

The content of this document will be represented primarily through:

* SysML Block Definition Diagram;
* SysML Internal Block Diagram;
* SysML Use Case Diagram;
* SysML Activity Diagram where required.

The context model should show the system boundary and its interaction with external entities before internal implementation details are introduced.

---

# 3.22 Next Activity

The next document is:

**`04-system-requirements.md`**

This is an important transition point.

The stakeholder needs from `02-stakeholders-and-context.md` and the context established here will be transformed into **formal, uniquely identified, testable requirements**.

The requirements baseline will distinguish:

* functional requirements;
* non-functional requirements;
* performance requirements;
* dataset requirements;
* estimator requirements;
* battery model requirements;
* verification requirements;
* MBSE requirements.

---

# 3.23 References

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
