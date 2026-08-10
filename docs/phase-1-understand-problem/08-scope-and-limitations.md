# Scope and Limitations

**Document:** Scope and Limitations
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-08
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 8.1 Purpose

This document defines the scope, exclusions, assumptions, constraints, and limitations of the Hybrid Battery SOC Estimation project.

The purpose is to establish a controlled project boundary before the formal requirements and acceptance criteria are finalized.

---

# 8.2 Project Scope

The project covers the development and evaluation of a Li-ion battery SOC estimation system using an MBSE and Model-Based Design workflow.

The main technical scope includes:

1. Li-ion battery SOC fundamentals.
2. Battery measurement analysis.
3. Dataset selection and preparation.
4. Battery electrical modeling.
5. Model-based SOC estimation using EKF.
6. Data-driven SOC estimation using:

   * KNN
   * ANN
   * ANFIS
   * Decision Tree
7. Individual estimator evaluation.
8. Hybrid estimator development.
9. MATLAB/Simulink implementation.
10. MIL verification.
11. SIL verification.
12. Requirements traceability.
13. Engineering documentation.

---

# 8.3 System Scope

The system under development is the:

**Hybrid Battery SOC Estimation System**

Its primary purpose is to estimate battery SOC from available battery measurements.

The system receives selected battery signals and produces an SOC estimate.

```text id="5u3t9s"
             External Battery Data
                     │
             ┌───────┴───────┐
             │               │
             ▼               ▼
          Voltage          Current
             │               │
             └───────┬───────┘
                     │
               Temperature
                     │
                     ▼
          ┌─────────────────────┐
          │ Hybrid SOC          │
          │ Estimation System   │
          └──────────┬──────────┘
                     │
                     ▼
               Estimated SOC
```

The project focuses on the estimation function rather than complete battery management.

---

# 8.4 In-Scope Items

The following items are explicitly inside the project scope.

## 8.4.1 Requirements Engineering

The project will define:

* project objectives
* system requirements
* functional requirements
* non-functional requirements
* performance requirements
* acceptance criteria
* verification methods

Requirements will have unique identifiers.

---

## 8.4.2 MBSE

The project will apply MBSE concepts to structure the system definition and maintain traceability.

The planned SysML representations include:

* requirement diagrams
* block definition diagrams
* internal block diagrams
* activity diagrams
* state-machine diagrams
* parametric representations where appropriate

The exact SysML notation and tool will be finalized during Phase 2.

---

## 8.4.3 Dataset

The project will select and analyze a suitable Li-ion battery dataset.

The analysis will consider:

* voltage
* current
* temperature
* time
* SOC
* sampling information
* operating conditions
* battery condition
* test profiles

The selected dataset must support the intended estimator development.

---

## 8.4.4 Battery Model

A battery electrical model will be developed for the model-based estimator.

The model may include:

* open-circuit voltage relationship
* internal resistance
* one or more RC dynamic branches
* SOC state
* temperature-related parameters where justified

The final model complexity will depend on the selected dataset and identification results.

---

## 8.4.5 SOC Estimation

The project will implement and evaluate:

### Model-based method

* Extended Kalman Filter

### Data-driven methods

* KNN
* ANN
* ANFIS
* Decision Tree

Coulomb counting and OCV will be considered as foundational methods and may be used as baselines or supporting analysis.

---

## 8.4.6 Estimator Evaluation

The project will compare candidate estimators using defined metrics.

Initial metrics include:

* MAE
* RMSE
* maximum absolute error

Additional analysis may include:

* error versus SOC
* error versus temperature
* error versus current
* computational cost
* convergence behavior

Only metrics supported by the available data will be used.

---

## 8.4.7 Hybrid Estimator

A hybrid estimator will be developed after evaluating the individual methods.

Possible architectures include:

* AI and EKF fusion
* weighted estimator combination
* AI residual correction
* EKF correction using AI information
* state-dependent estimator selection

The final architecture will be selected based on engineering evidence.

---

## 8.4.8 Model-Based Design

MATLAB and Simulink will be used for model development, simulation, and testing.

The exact toolbox configuration will depend on the selected implementation approach.

---

## 8.4.9 Verification

The project includes:

* model verification
* algorithm verification
* MIL testing
* SIL testing
* requirements verification

The project will distinguish verification evidence from experimental results.

---

# 8.5 Out-of-Scope Items

The following are outside the current project scope.

## 8.5.1 Complete Battery Management System

The project does not develop a complete production BMS.

Excluded functions include:

* cell balancing
* battery charging control
* thermal management
* contactor control
* isolation monitoring
* fault management
* battery protection logic

These functions may be referenced for system context but are not implemented.

---

## 8.5.2 Battery Hardware Development

The project does not include:

* battery cell manufacturing
* battery pack mechanical design
* battery enclosure design
* sensor hardware design
* PCB development
* current sensor hardware
* voltage sensor hardware
* temperature sensor hardware

The project uses available measurements or dataset signals.

---

## 8.5.3 Vehicle-Level Control

The project does not implement:

* motor control
* inverter control
* vehicle energy management
* regenerative braking control
* vehicle dynamics
* transmission control

The SOC estimator may eventually be considered as a subsystem within a vehicle context, but vehicle control is outside the current scope.

---

## 8.5.4 Full SOC and SOH Joint Estimation

The primary target is SOC.

State of Health (SOH) is not a primary estimation target.

Battery aging may be considered as a condition affecting SOC estimation, but a dedicated SOH estimator is not currently included.

---

## 8.5.5 State of Power

State of Power (SOP) estimation is outside the current scope.

---

## 8.5.6 Remaining Useful Life

Remaining Useful Life (RUL) prediction is outside the project scope.

---

## 8.5.7 Hardware-in-the-Loop

Hardware-in-the-Loop testing is not currently part of the baseline project scope.

The planned verification stages are:

* MIL
* SIL

HIL may be considered only if project resources and requirements justify its addition later.

---

# 8.6 Software Scope

The software scope includes:

* data processing scripts
* battery-model implementation
* SOC estimator implementation
* AI model training
* estimator evaluation
* Simulink models
* automated tests where appropriate
* result-generation scripts
* documentation

The project is not intended to produce production-ready BMS firmware.

---

# 8.7 Dataset Scope

The dataset will be limited to publicly available or officially documented battery data that can legally and technically support the project.

Potential data sources include:

* NASA battery datasets
* CALCE battery datasets
* other reputable academic or institutional datasets

The final dataset will be selected during Phase 3.

The project will not assume a dataset has been selected until its characteristics have been reviewed.

---

# 8.8 Battery Scope

The project focuses on Li-ion battery systems.

The exact:

* cell chemistry
* nominal voltage
* capacity
* form factor
* aging condition
* temperature range

will depend on the selected dataset.

Therefore, the project does not claim that the resulting estimator is valid for every Li-ion chemistry or battery pack.

---

# 8.9 Operating Conditions

The estimator will initially be evaluated under the operating conditions available in the selected dataset.

These may include variations in:

* SOC
* current
* voltage
* temperature
* battery age
* charge/discharge profile

The project will not claim generalization beyond the validated operating range.

---

# 8.10 AI Scope

The AI part of the project is limited to the selected SOC estimation methods.

The baseline methods are:

| Method                 | Included |
| ---------------------- | -------: |
| KNN                    |      Yes |
| ANN                    |      Yes |
| ANFIS                  |      Yes |
| Decision Tree          |      Yes |
| Deep CNN               |       No |
| LSTM                   |       No |
| Transformer            |       No |
| Reinforcement Learning |       No |
| Unsupervised learning  |       No |

The excluded methods may be mentioned in the literature review but will not be implemented unless the scope is formally changed.

---

# 8.11 EKF Scope

The EKF implementation will focus on SOC estimation.

The project may include additional internal battery states if they are required by the selected battery model.

The EKF will not be treated as a universal estimator for all battery states.

---

# 8.12 Hybrid Scope

The hybrid architecture is intentionally open during Phase 1.

The project will not assume that combining estimators automatically produces better performance.

The hybrid estimator must be justified using evaluation results.

A hybrid architecture will only be retained if it provides a meaningful engineering benefit relative to the individual estimators.

---

# 8.13 Verification Scope

Verification will focus on whether the developed system satisfies its defined requirements.

The main verification levels are:

```text id="3o6g1w"
Requirement Verification
        │
        ▼
Model Verification
        │
        ▼
MIL Testing
        │
        ▼
Software Implementation
        │
        ▼
SIL Testing
```

The project will not claim hardware-level validation unless corresponding hardware testing is actually performed.

---

# 8.14 Validation Scope

Validation concerns whether the resulting SOC estimator is suitable for the intended project purpose.

Validation will consider:

* accuracy
* consistency
* behavior under test conditions
* generalization within the validated dataset range
* comparison with reference SOC
* expected system behavior

Validation conclusions will be limited to the conditions that have actually been tested.

---

# 8.15 Project Constraints

The main project constraints are:

### C-001 - Dataset availability

The quality and range of available public datasets may limit the operating conditions that can be evaluated.

### C-002 - Computational resources

AI training and simulation complexity may be limited by available computing resources.

### C-003 - Tool availability

Implementation depends on available MATLAB/Simulink functionality and licenses.

### C-004 - Project duration

The development process must remain achievable within the project schedule.

### C-005 - Reference SOC

The reliability of estimator evaluation depends on the quality of the selected reference SOC.

### C-006 - Battery model accuracy

The EKF performance depends on the suitability of the selected battery model and its parameters.

---

# 8.16 Technical Limitations

## 8.16.1 Dataset Dependence

AI estimators learn relationships from available training data.

Therefore:

> Performance outside the training distribution cannot be assumed without testing.

---

## 8.16.2 Model Dependence

The EKF depends on the mathematical representation of the battery.

An inaccurate model can produce estimation errors even when the EKF implementation itself is correct.

---

## 8.16.3 Temperature Dependence

Battery behavior varies with temperature.

If the selected dataset does not cover a sufficiently broad temperature range, the project cannot claim broad temperature generalization.

---

## 8.16.4 Aging Dependence

Battery aging changes capacity and electrical characteristics.

If the selected dataset contains limited aging information, the estimator's performance under substantial aging cannot be established.

---

## 8.16.5 Reference SOC Uncertainty

The reference SOC is not necessarily a directly measured physical quantity.

Consequently, estimator accuracy is ultimately evaluated relative to the selected reference method.

This limitation must be documented in the final evaluation.

---

## 8.16.6 Sensor and Measurement Effects

Measurement noise and sensor errors can affect SOC estimation.

The project will evaluate these effects only to the extent supported by the selected dataset and test procedure.

---

# 8.17 Generalization Boundary

The project establishes the following principle:

> **An estimator shall not be claimed to generalize beyond the conditions represented by the validation evidence.**

For example, testing a model using one battery cell at several temperatures does not automatically establish validity for:

* another cell chemistry;
* another battery manufacturer;
* another battery capacity;
* another battery pack configuration;
* significantly different aging conditions.

Any such claim would require additional evidence.

---

# 8.18 Scope Change Control

Any significant change to the project scope shall be documented before implementation.

Examples include:

* adding a new estimator;
* replacing the selected dataset;
* adding SOH estimation;
* adding HIL testing;
* adding embedded hardware;
* changing the target battery chemistry;
* changing the main verification methodology.

The change should identify:

1. reason for change;
2. affected requirements;
3. affected deliverables;
4. additional effort;
5. impact on schedule;
6. impact on verification.

This prevents uncontrolled scope expansion.

---

# 8.19 Scope Summary

| Area                    | In Scope | Out of Scope               |
| ----------------------- | -------- | -------------------------- |
| SOC estimation          | Yes      | -                          |
| EKF                     | Yes      | -                          |
| KNN                     | Yes      | -                          |
| ANN                     | Yes      | -                          |
| ANFIS                   | Yes      | -                          |
| Decision Tree           | Yes      | -                          |
| Hybrid estimation       | Yes      | -                          |
| Battery modeling        | Yes      | Full electrochemical model |
| Dataset analysis        | Yes      | -                          |
| MATLAB/Simulink         | Yes      | Other primary platforms    |
| MBSE/SysML              | Yes      | -                          |
| MIL                     | Yes      | -                          |
| SIL                     | Yes      | -                          |
| HIL                     | No       | Yes                        |
| Full BMS                | No       | Yes                        |
| Cell balancing          | No       | Yes                        |
| Thermal management      | No       | Yes                        |
| SOH estimation          | No       | Yes                        |
| SOP estimation          | No       | Yes                        |
| RUL prediction          | No       | Yes                        |
| Vehicle control         | No       | Yes                        |
| Battery hardware design | No       | Yes                        |

---

# 8.20 Engineering Decisions

### Decision SCOPE-D-001

The project will focus on SOC estimation rather than complete BMS development.

**Rationale:** A focused estimation system allows the project to provide meaningful MBSE, modeling, AI, EKF, and verification evidence without expanding into unrelated BMS functions.

### Decision SCOPE-D-002

MIL and SIL are included in the baseline verification strategy.

**Rationale:** They align with the planned Model-Based Design workflow and can be performed without requiring production hardware.

### Decision SCOPE-D-003

HIL is excluded from the baseline scope.

**Rationale:** HIL would introduce additional hardware and integration requirements that are not necessary for the current project objectives.

### Decision SCOPE-D-004

SOH, SOP, and RUL are excluded.

**Rationale:** These are separate estimation problems and would substantially increase the project scope.

### Decision SCOPE-D-005

The project will not claim universal Li-ion battery applicability.

**Rationale:** Battery chemistry, construction, operating conditions, aging, and measurement characteristics affect SOC estimation.

### Decision SCOPE-D-006

The hybrid architecture remains open until individual estimator evaluation is complete.

**Rationale:** Hybridization must be supported by evidence rather than assumed to improve performance.

---

# 8.21 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm)

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html)

### [BAT-01] Hu, X., Li, S., Peng, H.

**Title:** A comparative study of equivalent circuit models for Li-ion batteries
**Publication:** Journal of Power Sources
**Year:** 2012

DOI: 10.1016/j.jpowsour.2011.10.013

---

# 8.22 Status

| Item                      | Status          |
| ------------------------- | --------------- |
| Project scope             | Established     |
| System boundary           | Established     |
| Included methods          | Established     |
| Excluded functions        | Established     |
| Dataset scope             | Preliminary     |
| Battery scope             | Preliminary     |
| Verification scope        | Established     |
| Validation scope          | Established     |
| Technical limitations     | Established     |
| Generalization boundary   | Established     |
| Scope-change process      | Established     |
| Final dataset             | Pending Phase 3 |
| Final battery model       | Pending Phase 4 |
| Final hybrid architecture | Pending Phase 7 |
