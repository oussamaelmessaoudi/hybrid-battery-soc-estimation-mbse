# Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle

## 1. Project Overview

**Document:** Project Overview
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-01
**Project Release:** v0.1.0 - Requirement Analysis
**Status:** Draft for Phase 1 baseline

---

## 1.1 Project Title

**Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle**

---

## 1.2 Project Context

Lithium-ion batteries are widely used in electrified transportation and other energy storage applications. In automotive systems, the Battery Management System (BMS) requires an estimate of the battery State of Charge (SOC) to support battery monitoring and energy management.

SOC represents the available charge of a battery relative to its usable capacity and is normally represented as a percentage. Unlike voltage and current, SOC is not directly measured by a standard electrical sensor. It must therefore be estimated from measurable battery signals and an estimation method or model.

MathWorks provides battery SOC estimation workflows based on methods including Coulomb counting and Kalman filtering. Its documentation also describes SOC estimation using battery models and measured current and voltage.

The nonlinear and operating-condition-dependent behavior of lithium-ion batteries makes SOC estimation a significant engineering problem. Temperature, battery condition, current profile, and SOC itself can affect the relationship between measurable electrical quantities and the internal battery state.

This project addresses this problem through a combination of model-based estimation, data-driven estimation, and systems engineering.

---

## 1.3 Engineering Approach

The project follows a Model-Based Systems Engineering (MBSE) approach.

SysML is used to represent system requirements, structure, behavior, and verification-related information. The Object Management Group defines SysML as a general-purpose systems modeling language for specifying, analyzing, designing, and verifying complex systems.

The project will connect the system-level definition to mathematical models and executable models developed using MATLAB and Simulink.

The planned development flow is:

```text
Requirements
     ↓
MBSE / SysML
     ↓
Dataset
     ↓
Battery Model
     ↓
Individual SOC Estimators
     ↓
Performance Evaluation
     ↓
Hybrid SOC Estimator
     ↓
MIL Verification
     ↓
SIL Verification
```

This structure is intended to maintain traceability from the original engineering requirements through implementation and verification.

---

## 1.4 SOC Estimation Strategy

The project considers two main classes of SOC estimation approaches.

### Model-based estimation

The principal model-based method is the **Extended Kalman Filter (EKF)**.

The EKF is considered because it can estimate internal battery states using a battery model together with measured signals. MathWorks provides SOC estimation examples based on Kalman filtering and equivalent battery models.

### Data-driven estimation

The project will investigate several AI-based methods:

* K-Nearest Neighbors (KNN)
* Artificial Neural Network (ANN)
* Adaptive Neuro-Fuzzy Inference System (ANFIS)
* Decision Tree

These methods will be trained and evaluated using battery measurement data.

The project does not assume in advance that one AI method will outperform the others. Their performance will be established experimentally during the evaluation phase.

### Hybrid estimation

Following the individual estimator evaluation, a hybrid estimation strategy will be investigated.

The purpose of the hybrid stage is to determine whether combining information from data-driven estimation and EKF-based estimation can provide useful advantages in terms of SOC estimation accuracy, stability, robustness, or generalization.

The exact hybrid architecture will remain an implementation decision until the individual methods and available dataset have been evaluated.

---

## 1.5 Main System Inputs and Output

The initial system definition considers the following measurable inputs:

| ID    | Signal          | Description                                                       |
| ----- | --------------- | ----------------------------------------------------------------- |
| IN-01 | Battery current | Current flowing into or out of the battery                        |
| IN-02 | Battery voltage | Measured battery terminal voltage                                 |
| IN-03 | Temperature     | Battery or ambient temperature, depending on the selected dataset |
| IN-04 | Time            | Temporal information associated with each measurement             |

The primary system output is:

| ID     | Output        | Description                       |
| ------ | ------------- | --------------------------------- |
| OUT-01 | Estimated SOC | Estimated battery State of Charge |

The reference SOC used during training, validation, or evaluation will not be considered a real-time estimator input. It will be treated as reference information for model development and performance assessment when supported by the selected dataset.

---

## 1.6 Development Technologies

The planned technical environment is:

| Area                   | Technology                                   |
| ---------------------- | -------------------------------------------- |
| Mathematical modeling  | MATLAB                                       |
| System simulation      | Simulink                                     |
| Battery modeling       | Simscape Battery / equivalent battery models |
| Systems engineering    | SysML / MBSE                                 |
| AI estimation          | KNN, ANN, ANFIS, Decision Tree               |
| Model-based estimation | EKF                                          |
| Verification           | MIL                                          |
| Software verification  | SIL                                          |
| Version control        | Git / GitHub                                 |

MathWorks currently provides dedicated battery estimation functionality and examples covering Kalman-filter-based SOC estimation, AI-based SOC estimation, Simulink integration, and verification workflows.

---

## 1.7 Dataset Strategy

A suitable experimental battery dataset will be selected during Phase 1.

The dataset must provide sufficient information to develop and evaluate the selected SOC estimation methods. The initial requirements include relevant measurements such as:

* voltage
* current
* temperature
* time
* charging/discharging information
* an appropriate SOC reference or information from which a reference SOC can be established

NASA's Li-ion Battery Aging Dataset is one candidate source because it contains charge, discharge, impedance, temperature, current, voltage, and time-related information collected from Li-ion cells under controlled test conditions.

However, the final dataset has **not yet been selected**. Dataset selection will be documented separately in `09-dataset-requirements.md`.

Therefore, no dataset-specific performance claim is made at this stage.

---

## 1.8 Verification and Validation Strategy

The project will use a staged verification approach.

### Model-in-the-Loop

MIL will be used to verify the behavior of the mathematical and simulation models before software implementation.

### Software-in-the-Loop

SIL will be used to evaluate the software implementation against the intended model behavior.

### Performance evaluation

The SOC estimators will be evaluated using quantitative error metrics. The exact metrics and acceptance thresholds will be defined after the dataset and operating conditions are established.

Possible evaluation measures include:

* Mean Absolute Error (MAE)
* Root Mean Square Error (RMSE)
* Maximum Absolute Error
* convergence behavior
* computational execution time

No performance value is considered achieved until the corresponding experiment has actually been executed.

---

## 1.9 Project Baseline

The following elements constitute the initial Phase 1 baseline.

### Included

* Li-ion battery fundamentals
* SOC fundamentals
* SOC estimation methods
* AI-based estimation
* EKF-based estimation
* hybrid estimation concept
* MBSE/SysML system definition
* MATLAB/Simulink modeling
* dataset analysis
* MIL verification
* SIL verification

### Not yet established

* final battery chemistry
* final battery dataset
* battery equivalent circuit structure
* EKF state vector
* EKF parameters
* AI model hyperparameters
* hybrid architecture
* SOC accuracy target
* computational performance target
* final acceptance thresholds

These elements must be established using engineering justification and/or experimental evidence during the appropriate project phases.

---

## 1.10 Engineering Principles

The project will follow these principles throughout development:

1. **Requirements before implementation.**
2. **Traceability between requirements, models, implementation, and verification.**
3. **Clear separation between assumptions and established facts.**
4. **No experimental result will be reported before the experiment is performed.**
5. **Technical decisions will include an engineering rationale.**
6. **Dataset limitations will be documented explicitly.**
7. **AI model performance will be evaluated under defined and reproducible conditions.**
8. **MIL and SIL results will be reported separately.**
9. **References will be maintained using stable project reference IDs.**
10. **Changes to the baseline will be documented rather than silently replacing previous decisions.**

---

## 1.11 Phase 1 Document Structure

The complete Phase 1 documentation is organized as follows:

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

## 1.12 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group (OMG)
**Purpose:** Official definition and specification information for SysML and its use in systems engineering.

[OMG SysML Official Specifications](https://www.omg.org/sysml/index.htm?utm_source=chatgpt.com)

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks
**Purpose:** Official MATLAB/Simulink example for battery SOC estimation using Kalman filtering.

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html?utm_source=chatgpt.com)

### [MATLAB-02] MathWorks

**Title:** Battery State of Charge Estimation Using Deep Learning
**Organization:** MathWorks
**Purpose:** Official workflow covering requirements, data preparation, AI model training, testing, Simulink integration, SIL, and verification.

[MathWorks - Battery State of Charge Estimation Using Deep Learning](https://www.mathworks.com/help/deeplearning/ug/battery-state-of-charge-estimation-using-deep-learning.html?utm_source=chatgpt.com)

### [BAT-01] NASA

**Title:** Li-ion Battery Aging Datasets
**Organization:** NASA Prognostics Center of Excellence
**Purpose:** Candidate battery dataset containing charge, discharge, impedance, temperature, current, voltage, and aging-related measurements.

[NASA - Li-ion Battery Aging Datasets](https://data.nasa.gov/dataset/li-ion-battery-aging-datasets?utm_source=chatgpt.com)

### [BAT-02] Huria, T., Ceraolo, M., Jackey, R., Gazzarri, J.

**Title:** State of Charge (SoC) Estimation Based on an Extended Kalman Filter Model
**Organization:** MathWorks / SAE World Congress
**Publication year:** 2013
**Purpose:** Reference for EKF-based SOC estimation using an equivalent circuit battery model.

[MathWorks - EKF-Based SOC Estimation](https://www.mathworks.com/company/technical-articles/state-of-charge-estimation-based-on-an-extended-kalman-filter.html?utm_source=chatgpt.com)

---

## 1.13 Baseline Status

| Item                         | Status                |
| ---------------------------- | --------------------- |
| Project definition           | Established           |
| Problem context              | Established           |
| Candidate estimation methods | Established           |
| Initial system boundary      | Established           |
| Dataset                      | Pending selection     |
| Battery model                | Pending               |
| EKF structure                | Pending               |
| AI architectures             | Pending               |
| Hybrid architecture          | Pending               |
| Performance targets          | Pending justification |
| Acceptance criteria          | Pending               |
| Phase 1 baseline             | In progress           |

**Document status:** Draft
**Next document:** `02-problem-statement.md`
