# Use Cases

**Document:** Use Cases
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-05
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 5.1 Purpose

This document defines the primary use cases for the Hybrid Battery SOC Estimation System.

The use-case model describes how external actors interact with the System of Interest and what outcomes the system is expected to provide.

The use cases provide a bridge between:

```text id="c2y7m0"
Stakeholder Needs
       ↓
System Requirements
       ↓
Use Cases
       ↓
Functions
       ↓
Logical Architecture
       ↓
Implementation
```

---

# 5.2 System of Interest

The System of Interest is:

**Hybrid Battery SOC Estimation System**

Its primary purpose is to estimate Li-ion battery SOC from available battery measurement data.

---

# 5.3 Actors

The main actors are:

| Actor ID | Actor                 | Role                                           |
| -------- | --------------------- | ---------------------------------------------- |
| ACT-001  | Project Engineer      | Configures and operates the development system |
| ACT-002  | Systems Engineer      | Defines requirements and system configuration  |
| ACT-003  | Dataset Provider      | Provides battery measurement data              |
| ACT-004  | Measurement System    | Provides battery measurements                  |
| ACT-005  | Verification Engineer | Defines and executes verification activities   |
| ACT-006  | Evaluation Framework  | Performs automated evaluation and comparison   |
| ACT-007  | Reference SOC Source  | Provides reference SOC information             |
| ACT-008  | MATLAB/Simulink       | Provides the execution environment             |

Some actors represent systems rather than human users.

---

# 5.4 Use-Case Diagram

The conceptual SysML use-case model is:

```text id="h0x2f3"
                    ┌──────────────────────────────────────┐
                    │ Hybrid Battery SOC Estimation       │
                    │ System                               │
                    │                                      │
 ACT-001 ──────────►│ UC-001 Configure System              │
 ACT-002 ──────────►│                                      │
                    │ UC-002 Prepare Measurement Data      │◄──── ACT-003
                    │                                      │
 ACT-001 ──────────►│ UC-003 Initialize Estimator         │
                    │                                      │
 ACT-004 ──────────►│ UC-004 Acquire Measurements         │
                    │                                      │
 ACT-001 ──────────►│ UC-005 Execute SOC Estimation       │
 ACT-008 ──────────►│                                      │
                    │ UC-006 Evaluate SOC Estimate         │◄──── ACT-006
                    │                                      │
 ACT-001 ──────────►│ UC-007 Compare Estimators            │
 ACT-006 ──────────►│                                      │
                    │ UC-008 Configure Hybrid Estimator    │
                    │                                      │
 ACT-005 ──────────►│ UC-009 Execute MIL Test              │
                    │                                      │
 ACT-005 ──────────►│ UC-010 Execute SIL Test              │
                    │                                      │
                    │ UC-011 Generate Verification Evidence│
                    └──────────────────────────────────────┘
                                      ▲
                                      │
                              ACT-007 Reference SOC
```

The diagram is conceptual and will be converted into the selected SysML modeling tool.

---

# 5.5 Use-Case Classification

The use cases are grouped into:

### Configuration

* UC-001 Configure System
* UC-003 Initialize Estimator
* UC-008 Configure Hybrid Estimator

### Data

* UC-002 Prepare Measurement Data
* UC-004 Acquire Measurements

### Estimation

* UC-005 Execute SOC Estimation

### Evaluation

* UC-006 Evaluate SOC Estimate
* UC-007 Compare Estimators

### Verification

* UC-009 Execute MIL Test
* UC-010 Execute SIL Test
* UC-011 Generate Verification Evidence

---

# 5.6 UC-001 - Configure System

### Objective

Configure the SOC estimation system before execution.

### Primary Actor

ACT-001 - Project Engineer

### Supporting Actor

ACT-002 - Systems Engineer

### Preconditions

* System model exists.
* Required configuration parameters are available.
* Required estimator implementation exists.

### Main Flow

1. Engineer selects the estimator.
2. Engineer selects the battery model configuration.
3. Engineer provides required model parameters.
4. Engineer provides estimator parameters.
5. Engineer specifies initial conditions.
6. System validates the configuration.
7. System stores the configuration.

### Alternative Flow

If required configuration information is missing:

1. System identifies the missing parameter.
2. Configuration is rejected.
3. Engineer updates the configuration.
4. Configuration validation is repeated.

### Postconditions

A valid estimator configuration is available for execution.

### Related Requirements

* SYS-REQ-003
* FUNC-REQ-005
* FUNC-REQ-008
* NFR-REQ-001
* NFR-REQ-004

---

# 5.7 UC-002 - Prepare Measurement Data

### Objective

Prepare recorded battery data for use by the estimation system.

### Primary Actor

ACT-003 - Dataset Provider

### Supporting Actor

ACT-001 - Project Engineer

### Preconditions

* Dataset is available.
* Dataset documentation is available.

### Main Flow

1. Load dataset.
2. Identify measurement channels.
3. Verify units.
4. Verify timestamps or sampling information.
5. Check missing values.
6. Check invalid values.
7. Check synchronization.
8. Apply documented preprocessing.
9. Produce prepared measurement data.

### Alternative Flow

If data quality is insufficient:

1. Identify the data issue.
2. Record the issue.
3. Correct the issue if correction is justified.
4. Otherwise reject the affected data.

### Postconditions

A documented and prepared measurement dataset is available.

### Related Requirements

* FUNC-REQ-002
* FUNC-REQ-003
* DATA-REQ-001
* DATA-REQ-002
* DATA-REQ-003
* DATA-REQ-006
* DATA-REQ-007
* DATA-REQ-008
* DATA-REQ-010

---

# 5.8 UC-003 - Initialize Estimator

### Objective

Initialize the estimator before sequential SOC estimation.

### Primary Actor

ACT-001 - Project Engineer

### Preconditions

* Estimator is configured.
* Required battery model parameters are available.
* Initial conditions are defined.

### Main Flow

1. Load estimator configuration.
2. Load battery model parameters.
3. Set initial SOC.
4. Set estimator state variables.
5. Set uncertainty parameters.
6. Validate initialization.
7. Start estimation.

### Alternative Flow

If initialization is invalid:

1. System reports the initialization issue.
2. Estimation does not begin.
3. Engineer corrects the configuration.

### Postconditions

The estimator is ready for execution.

### Related Requirements

* FUNC-REQ-004
* EST-REQ-002
* EST-REQ-003
* EST-REQ-004

---

# 5.9 UC-004 - Acquire Measurements

### Objective

Provide battery measurements to the estimation system.

### Primary Actor

ACT-004 - Measurement System

### Preconditions

* Measurement source is available.
* Measurement channels are defined.

### Main Flow

1. Measurement system provides a sample.
2. System receives voltage.
3. System receives current.
4. System receives temperature when required.
5. System associates the sample with timing information.
6. System validates the sample.
7. Valid data are passed to the estimator.

### Alternative Flow

If a sample is invalid:

1. System identifies the invalid sample.
2. The sample is marked according to the data-quality rules.
3. The system applies the defined handling strategy.

### Postconditions

A valid measurement sample is available to the estimator.

### Related Requirements

* SYS-REQ-003
* FUNC-REQ-001
* FUNC-REQ-003
* NFR-REQ-005
* NFR-REQ-006

---

# 5.10 UC-005 - Execute SOC Estimation

### Objective

Estimate SOC using the configured estimator.

### Primary Actor

ACT-001 - Project Engineer

### Supporting Actor

ACT-008 - MATLAB/Simulink

### Preconditions

* Data are available.
* Estimator is initialized.
* Configuration is valid.

### Main Flow

1. Receive measurement sample (k).
2. Process the input.
3. Execute the selected estimator.
4. Update estimator states.
5. Generate SOC estimate.
6. Store the estimate.
7. Process sample (k+1).
8. Repeat until the selected dataset or test sequence is complete.

### Output

[
\widehat{SOC}_k
]

### Postconditions

A sequence of SOC estimates is available.

### Related Requirements

* SYS-REQ-001
* SYS-REQ-002
* FUNC-REQ-005
* FUNC-REQ-006
* EST-REQ-001
* EST-REQ-005
* EST-REQ-006
* EST-REQ-007
* EST-REQ-008

---

# 5.11 UC-006 - Evaluate SOC Estimate

### Objective

Evaluate the estimated SOC against an independent reference.

### Primary Actor

ACT-006 - Evaluation Framework

### Supporting Actor

ACT-007 - Reference SOC Source

### Preconditions

* SOC estimates are available.
* Reference SOC is available.
* Evaluation conditions are documented.

### Main Flow

1. Load estimated SOC.
2. Load reference SOC.
3. Align the signals.
4. Calculate error.
5. Calculate defined performance metrics.
6. Generate evaluation results.
7. Store the results.

### Example Error

[
e_k = SOC_{ref,k} - \widehat{SOC}_k
]

### Postconditions

Quantitative SOC estimation performance is available.

### Related Requirements

* PERF-REQ-001
* PERF-REQ-002
* PERF-REQ-005
* VV-REQ-006

---

# 5.12 UC-007 - Compare Estimators

### Objective

Compare the individual SOC estimation methods under common evaluation conditions.

### Primary Actor

ACT-001 - Project Engineer

### Supporting Actor

ACT-006 - Evaluation Framework

### Preconditions

* Candidate estimators are implemented.
* Common evaluation data are available.
* Evaluation metrics are defined.

### Main Flow

1. Prepare common test data.
2. Execute EKF.
3. Execute KNN.
4. Execute ANN.
5. Execute ANFIS.
6. Execute Decision Tree.
7. Collect estimator outputs.
8. Calculate common metrics.
9. Compare results.
10. Document observations.

### Postconditions

A comparable estimator evaluation dataset is available.

### Related Requirements

* FUNC-REQ-008
* PERF-REQ-003
* EST-REQ-005
* EST-REQ-006
* EST-REQ-007
* EST-REQ-008
* EST-REQ-009
* EST-REQ-010

---

# 5.13 UC-008 - Configure Hybrid Estimator

### Objective

Define the configuration of the hybrid SOC estimation architecture.

### Primary Actor

ACT-001 - Project Engineer

### Preconditions

* Individual estimator results are available.
* Hybrid architecture has been selected.

### Main Flow

1. Review individual estimator performance.
2. Identify complementary estimator characteristics.
3. Select hybrid architecture.
4. Define required inputs.
5. Configure hybrid parameters.
6. Validate configuration.
7. Store the configuration.

### Postconditions

A documented hybrid estimator configuration is available.

### Related Requirements

* HYB-REQ-001
* HYB-REQ-002
* HYB-REQ-004

---

# 5.14 UC-009 - Execute MIL Test

### Objective

Verify the SOC estimation model through Model-in-the-Loop testing.

### Primary Actor

ACT-005 - Verification Engineer

### Supporting Actor

ACT-008 - MATLAB/Simulink

### Preconditions

* Model is available.
* Test inputs are defined.
* Expected evaluation criteria are defined.

### Main Flow

1. Load the model.
2. Load test inputs.
3. Configure simulation.
4. Execute simulation.
5. Record outputs.
6. Compare outputs against expected behavior or reference.
7. Evaluate the corresponding requirements.
8. Store evidence.

### Postconditions

MIL test results are available.

### Related Requirements

* VV-REQ-001
* VV-REQ-002
* VV-REQ-004
* VV-REQ-005

---

# 5.15 UC-010 - Execute SIL Test

### Objective

Verify the relevant software implementation through Software-in-the-Loop testing.

### Primary Actor

ACT-005 - Verification Engineer

### Supporting Actor

ACT-008 - MATLAB/Simulink

### Preconditions

* Software implementation is available.
* SIL configuration is available.
* Test inputs are defined.

### Main Flow

1. Configure SIL environment.
2. Load test inputs.
3. Execute software implementation.
4. Record outputs.
5. Compare outputs with the model or expected results.
6. Evaluate requirements.
7. Store evidence.

### Postconditions

SIL test results are available.

### Related Requirements

* VV-REQ-001
* VV-REQ-003
* VV-REQ-004
* VV-REQ-005

---

# 5.16 UC-011 - Generate Verification Evidence

### Objective

Create traceable evidence demonstrating the result of a verification activity.

### Primary Actor

ACT-005 - Verification Engineer

### Supporting Actor

ACT-006 - Evaluation Framework

### Preconditions

* Verification test has been executed.
* Test results are available.

### Main Flow

1. Identify the requirement under verification.
2. Identify the test case.
3. Record test configuration.
4. Record test inputs.
5. Record test output.
6. Calculate required metrics.
7. Record pass/fail status where applicable.
8. Store the evidence.
9. Link the evidence to the requirement.

### Postconditions

Traceable verification evidence is available.

### Related Requirements

* MBSE-REQ-002
* VV-REQ-004
* VV-REQ-005
* VV-REQ-007

---

# 5.17 Use-Case Relationships

The main relationships are:

```text id="n0nq8f"
UC-001 Configure System
          │
          ▼
UC-003 Initialize Estimator
          │
          ▼
UC-004 Acquire Measurements
          │
          ▼
UC-005 Execute SOC Estimation
          │
          ├───────────────┐
          ▼               ▼
UC-006 Evaluate       UC-007 Compare
SOC Estimate          Estimators
          │               │
          └───────┬───────┘
                  ▼
        UC-008 Configure
        Hybrid Estimator
                  │
                  ▼
          UC-005 Execute
          SOC Estimation
                  │
                  ▼
        UC-009 / UC-010
          MIL / SIL
                  │
                  ▼
        UC-011 Generate
      Verification Evidence
```

---

# 5.18 Use-Case Dependency Summary

| Use Case | Depends On                 |
| -------- | -------------------------- |
| UC-001   | System definition          |
| UC-002   | Dataset availability       |
| UC-003   | UC-001                     |
| UC-004   | Measurement source         |
| UC-005   | UC-003, UC-004             |
| UC-006   | UC-005                     |
| UC-007   | UC-005, UC-006             |
| UC-008   | UC-007                     |
| UC-009   | UC-005, test configuration |
| UC-010   | Software implementation    |
| UC-011   | UC-009 or UC-010           |

---

# 5.19 Use-Case to Requirement Traceability

| Use Case | Primary Requirements                                     |
| -------- | -------------------------------------------------------- |
| UC-001   | SYS-REQ-003, FUNC-REQ-005, NFR-REQ-004                   |
| UC-002   | FUNC-REQ-002, FUNC-REQ-003, DATA-REQ-001 to DATA-REQ-010 |
| UC-003   | FUNC-REQ-004, EST-REQ-002 to EST-REQ-004                 |
| UC-004   | FUNC-REQ-001, FUNC-REQ-003, NFR-REQ-005, NFR-REQ-006     |
| UC-005   | SYS-REQ-001, SYS-REQ-002, FUNC-REQ-005, FUNC-REQ-006     |
| UC-006   | PERF-REQ-001, PERF-REQ-002, PERF-REQ-005                 |
| UC-007   | PERF-REQ-003, EST-REQ-005 to EST-REQ-010                 |
| UC-008   | HYB-REQ-001 to HYB-REQ-004                               |
| UC-009   | VV-REQ-001, VV-REQ-002, VV-REQ-004, VV-REQ-005           |
| UC-010   | VV-REQ-001, VV-REQ-003, VV-REQ-004, VV-REQ-005           |
| UC-011   | MBSE-REQ-002, VV-REQ-004, VV-REQ-005, VV-REQ-007         |

---

# 5.20 Use-Case Preconditions

The overall SOC estimation workflow requires:

* valid project configuration;
* available measurement data;
* documented measurement units;
* defined estimator;
* defined initial conditions;
* available battery model where required;
* valid estimator parameters;
* defined evaluation conditions.

---

# 5.21 Use-Case Postconditions

Successful execution should produce one or more of:

* estimated SOC;
* stored estimator output;
* performance metrics;
* estimator comparison results;
* hybrid estimator output;
* MIL evidence;
* SIL evidence.

The actual production of these outputs must be demonstrated through later implementation and testing.

---

# 5.22 Error and Exception Cases

The following generic error conditions are recognized:

| ID         | Condition                   | Expected Handling                    |
| ---------- | --------------------------- | ------------------------------------ |
| UC-ERR-001 | Missing input data          | Reject or flag data                  |
| UC-ERR-002 | Invalid measurement         | Apply defined data-quality handling  |
| UC-ERR-003 | Missing configuration       | Prevent execution                    |
| UC-ERR-004 | Invalid initial condition   | Prevent estimator start              |
| UC-ERR-005 | Missing reference SOC       | Prevent final performance evaluation |
| UC-ERR-006 | Estimator execution failure | Record failure                       |
| UC-ERR-007 | Test configuration failure  | Prevent test execution               |
| UC-ERR-008 | Traceability missing        | Mark verification incomplete         |

---

# 5.23 Use-Case Boundary

The use-case model does not include:

* physical battery design;
* sensor hardware development;
* battery thermal management;
* cell balancing;
* vehicle control;
* production BMS implementation;
* SOH estimation;
* SOP estimation;
* RUL estimation.

These remain outside the project scope.

---

# 5.24 Engineering Decisions

### DEC-UC-001 - Evaluation Is a Separate Use Case

SOC estimation and SOC evaluation are modeled as separate activities.

**Reason:** Estimation produces the output, while evaluation uses an independent reference to judge the output.

### DEC-UC-002 - Estimator Comparison Is Explicit

Estimator comparison is treated as a separate use case.

**Reason:** Comparing KNN, ANN, ANFIS, Decision Tree, and EKF requires controlled common evaluation conditions.

### DEC-UC-003 - Hybrid Selection Follows Comparison

The hybrid configuration follows individual estimator evaluation.

**Reason:** The hybrid architecture should be supported by evidence rather than being fixed before the baseline estimators are evaluated.

### DEC-UC-004 - Verification Evidence Is Explicit

Verification evidence generation is represented as a system-level activity.

**Reason:** Requirements compliance must be supported by traceable evidence.

---

# 5.25 Use-Case Acceptance Criteria

The use-case model is acceptable when:

| ID         | Criterion                                        |
| ---------- | ------------------------------------------------ |
| UC-ACC-001 | Primary actors are identified                    |
| UC-ACC-002 | Main system interactions are defined             |
| UC-ACC-003 | Preconditions are documented                     |
| UC-ACC-004 | Main flows are documented                        |
| UC-ACC-005 | Relevant alternative flows are identified        |
| UC-ACC-006 | Postconditions are documented                    |
| UC-ACC-007 | Requirements are traceable to use cases          |
| UC-ACC-008 | Project scope is respected                       |
| UC-ACC-009 | Verification activities are represented          |
| UC-ACC-010 | Use cases support later functional decomposition |

---

# 5.26 Next Activity

The next document is:

**`06-functional-decomposition.md`**

The use cases will now be transformed into system functions.

The functional model will answer:

> What must the system do?

without yet deciding exactly how those functions will be implemented.

The resulting functions will then be allocated to logical system elements in:

**`07-logical-architecture.md`**

---

# 5.27 References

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
