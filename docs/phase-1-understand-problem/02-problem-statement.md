# Problem Statement

**Document:** Problem Statement
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-02
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 2.1 Problem Definition

Lithium-ion batteries are nonlinear electrochemical systems whose measurable electrical behavior changes with operating conditions, temperature, battery condition, and usage history.

For an automotive battery management system, knowing the battery State of Charge (SOC) is important for monitoring the available energy and supporting safe and effective battery operation.

The central engineering problem is that **SOC is an internal battery state and cannot be directly measured using a conventional voltage, current, or temperature sensor**. It must therefore be estimated from measurable signals and an estimation algorithm or model.

A reliable SOC estimator must provide an estimate that follows the actual battery state under changing operating conditions while limiting the effects of measurement noise, model uncertainty, parameter variation, and accumulated estimation error.

---

## 2.2 Why SOC Estimation Is Difficult

Several characteristics of lithium-ion batteries make SOC estimation challenging.

### 2.2.1 Nonlinear battery behavior

The relationship between SOC and measurable terminal voltage is not constant over the full operating range.

Battery terminal voltage is influenced by several factors, including:

* SOC
* current
* temperature
* internal resistance
* transient dynamics
* battery aging
* hysteresis effects

Consequently, terminal voltage alone cannot generally provide a sufficiently reliable dynamic SOC estimate.

---

### 2.2.2 Current integration error

Coulomb counting estimates SOC by integrating battery current over time.

In an idealized form:

[
SOC(t)=SOC(t_0)-\frac{1}{Q_n}\int_{t_0}^{t}\eta I(\tau)d\tau
]

where:

* (SOC(t)) is the estimated State of Charge,
* (SOC(t_0)) is the initial SOC,
* (Q_n) is the usable battery capacity,
* (I(t)) is battery current,
* (\eta) represents the relevant charge/discharge efficiency.

Although the method is simple and useful, errors in current measurement, capacity estimation, efficiency assumptions, and initial SOC can accumulate over time.

This makes long-duration estimation sensitive to initialization and measurement errors.

---

### 2.2.3 Temperature dependence

Battery electrical behavior changes with temperature.

A SOC estimation method trained or calibrated under a limited temperature range may not maintain the same accuracy under significantly different conditions.

Therefore, temperature must be considered when defining the dataset and operating conditions used in this project.

---

### 2.2.4 Battery aging

Battery capacity and internal characteristics can change with use and aging.

An estimator developed using data from a new battery may therefore behave differently when applied to a battery with different aging characteristics.

This project will explicitly document the aging characteristics of the selected dataset rather than assuming that a particular estimator is independent of battery aging.

---

## 2.3 Limitations of Individual Estimation Approaches

The project considers both model-based and data-driven estimation.

### Model-based estimation

The EKF can combine a battery model with measurements to estimate internal states.

Its performance depends on factors such as:

* model structure
* model parameters
* process-noise assumptions
* measurement-noise assumptions
* initial state
* initial covariance
* accuracy of the battery model

An inaccurate model can therefore introduce estimation errors.

---

### Data-driven estimation

AI-based methods can learn relationships between measured battery signals and SOC from experimental data.

However, their performance depends strongly on:

* training-data quality
* data coverage
* feature selection
* training distribution
* validation strategy
* model complexity
* hyperparameter selection

A model can perform well on data similar to its training set while performing differently under conditions that are insufficiently represented in the dataset.

For this reason, AI performance must be evaluated using independent validation and test data.

---

## 2.4 Engineering Problem Addressed by This Project

The project addresses the following problem:

> **How can a reliable battery SOC estimation system be developed by combining model-based EKF estimation and AI-based estimation methods within an MBSE and Model-Based Design workflow, while maintaining requirements traceability and verifying the resulting models through MIL and SIL?**

The project therefore does not focus only on developing an individual machine-learning model.

It addresses the broader engineering workflow:

```text
System Requirements
        ↓
System Definition
        ↓
Battery Data
        ↓
Battery Model
        ↓
SOC Estimation Methods
        ↓
Performance Evaluation
        ↓
Hybrid Estimator
        ↓
MIL Verification
        ↓
SIL Verification
```

---

## 2.5 Research and Engineering Questions

The project will investigate the following questions.

### Q1 - AI estimator performance

How accurately can the selected AI methods estimate SOC from available battery measurements?

### Q2 - EKF performance

How accurately can the EKF estimate SOC using the selected battery model and measurements?

### Q3 - Method comparison

How do KNN, ANN, ANFIS, Decision Tree, and EKF compare under the same evaluation conditions?

### Q4 - Hybrid estimation

Can combining AI-based estimation with EKF-based estimation provide useful improvements compared with the individual estimators?

### Q5 - Operating conditions

How does estimator performance change with variations in current, temperature, SOC range, and battery condition represented in the selected dataset?

### Q6 - Verification

Can the selected SOC estimation architecture be verified systematically using an MBSE-based traceability process and MIL/SIL testing?

These questions will be answered using experimental evidence rather than assumptions.

---

## 2.6 Inputs and Constraints

The initial measurable inputs considered by the project are:

| Input       | Symbol | Role                           |
| ----------- | ------ | ------------------------------ |
| Current     | (I)    | Charge/discharge information   |
| Voltage     | (V)    | Terminal electrical response   |
| Temperature | (T)    | Temperature-dependent behavior |
| Time        | (t)    | Dynamic information            |

Additional variables may be introduced if they are available in the selected dataset and their use is technically justified.

The principal constraints are:

1. The estimator must operate using measurable or otherwise legitimately available signals.
2. Training and evaluation data must be clearly separated.
3. The selected dataset must be documented and traceable.
4. Model parameters and AI training settings must be reproducible.
5. Experimental results must be generated from actual tests.
6. The estimator architecture must remain traceable to the system requirements.
7. Performance claims must be supported by quantitative evaluation.

---

## 2.7 Intended Engineering Solution

The intended solution is a staged SOC estimation framework.

### Stage 1 - Reference understanding

Study battery behavior and SOC estimation principles.

### Stage 2 - Individual estimators

Develop and evaluate:

* KNN
* ANN
* ANFIS
* Decision Tree
* EKF

### Stage 3 - Performance comparison

Evaluate the estimators under common test conditions.

### Stage 4 - Hybrid estimator

Use the evaluation results to define a suitable hybrid architecture.

### Stage 5 - Model-Based verification

Integrate the selected architecture into the MATLAB/Simulink workflow and perform MIL and SIL testing.

The final hybrid architecture is intentionally **not defined at this stage**.

---

## 2.8 Problem Boundaries

The problem addressed in this project is limited to **SOC estimation**.

The project does not attempt to develop a complete automotive BMS.

The following areas are outside the primary problem definition unless required to support SOC estimation:

* battery thermal management
* battery cell balancing
* charging control
* motor control
* vehicle-level energy management
* State of Health estimation as a primary objective
* State of Power estimation as a primary objective
* complete automotive BMS hardware development

Battery aging and temperature may still be considered because they can affect SOC estimation performance.

---

## 2.9 Problem Statement Summary

The project addresses the difficulty of accurately estimating the State of Charge of a lithium-ion battery from measurable operating signals.

The problem is influenced by nonlinear battery behavior, temperature, battery condition, measurement uncertainty, model uncertainty, and accumulated estimation errors.

Model-based EKF estimation provides a structured approach based on a battery model, while AI-based methods provide data-driven alternatives. Both approaches have dependencies and limitations.

The project therefore proposes an engineering investigation of these methods within a common MBSE and Model-Based Design framework, followed by the development and evaluation of a hybrid estimation approach.

The resulting system will be assessed using defined experimental conditions and quantitative metrics, followed by MIL and SIL verification.

---

## 2.10 References

### [SOC-01] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 1. Background
**Author:** Gregory L. Plett
**Publication:** Journal of Power Sources
**Year:** 2004
**DOI:** 10.1016/j.jpowsour.2004.02.031

This work provides foundational treatment of Kalman-filter-based battery state estimation.

---

### [BAT-01] Hu, X., Li, S., Peng, H.

**Title:** A comparative study of equivalent circuit models for Li-ion batteries
**Authors:** X. Hu, S. Li, H. Peng
**Publication:** Journal of Power Sources
**Year:** 2012
**DOI:** 10.1016/j.jpowsour.2011.10.013

This paper compares equivalent-circuit approaches used for modeling Li-ion battery electrical behavior.

---

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

Official documentation covering SOC estimation using battery models and Kalman filtering.

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html?utm_source=chatgpt.com)

---

### [MATLAB-02] MathWorks

**Title:** Battery State of Charge Estimation Using Deep Learning
**Organization:** MathWorks

Official documentation covering data preparation, AI-based SOC estimation, model development, testing, and Simulink integration.

[MathWorks - Battery State of Charge Estimation Using Deep Learning](https://www.mathworks.com/help/deeplearning/ug/battery-state-of-charge-estimation-using-deep-learning.html?utm_source=chatgpt.com)

---

## 2.11 Status

| Item                         | Status        |
| ---------------------------- | ------------- |
| Engineering problem defined  | Established   |
| Main causes identified       | Established   |
| Candidate solution direction | Established   |
| Research questions           | Established   |
| Problem boundaries           | Established   |
| Final hybrid architecture    | Pending       |
| Dataset                      | Pending       |
| Performance requirements     | Pending       |
| Acceptance criteria          | Pending       |
| Experimental results         | Not available |
