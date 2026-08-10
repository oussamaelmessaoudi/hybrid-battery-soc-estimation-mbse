# State of Charge (SOC)

**Document:** State of Charge
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-04
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 4.1 Purpose

This document defines the State of Charge (SOC) concept and establishes its role in the battery SOC estimation system.

It covers:

* SOC definition
* mathematical representation
* usable capacity
* reference SOC
* Coulomb counting
* SOC initialization
* SOC observability
* SOC error sources
* SOC estimation requirements
* terminology used throughout the project

The purpose is to establish a consistent definition before developing and comparing SOC estimation methods.

---

## 4.2 Definition of State of Charge

State of Charge describes the remaining charge available in a battery relative to its available capacity.

A general representation is:

[
SOC(t)=\frac{Q_{remaining}(t)}{Q_{available}}\times100
]

where:

* (SOC(t)) is the State of Charge at time (t),
* (Q_{remaining}(t)) is the remaining available charge,
* (Q_{available}) is the reference available capacity.

SOC is normally expressed as a percentage:

[
0% \le SOC \le 100%
]

The exact interpretation of 0% and 100% depends on the battery, operating limits, test procedure, and definition of usable capacity.

Therefore, these values should not automatically be interpreted as absolute electrochemical depletion or maximum possible charge.

---

## 4.3 SOC as an Internal State

SOC is not normally measured directly by a conventional sensor.

The battery management system instead estimates SOC from observable quantities such as:

* current
* voltage
* temperature
* time

Conceptually:

```text id="8z8e3j"
             Measurable Signals
        ┌────────┬────────┬────────┐
        │        │        │        │
      Current  Voltage  Temperature Time
        │        │        │        │
        └────────┼────────┼────────┘
                 │
                 ▼
          SOC Estimation
                 │
                 ▼
           Estimated SOC
```

This distinction is important:

**Measured signal ≠ directly measured SOC.**

The SOC value used for estimator development and evaluation must therefore be obtained from a reference procedure or an appropriate dataset reference.

---

## 4.4 SOC Dynamics

The fundamental relationship between current and SOC can be expressed as:

[
\frac{dSOC}{dt}
===============

-\frac{\eta I(t)}{Q_{available}}
]

where:

* (I(t)) is battery current,
* (\eta) is charge/discharge efficiency,
* (Q_{available}) is available battery capacity.

The sign depends on the selected current convention.

For a discrete-time system:

[
SOC_k =
SOC_{k-1}
---------

\frac{\eta I_k\Delta t}{Q_{available}}
]

where:

* (SOC_k) is SOC at sample (k),
* (SOC_{k-1}) is the previous SOC,
* (I_k) is current at sample (k),
* (\Delta t) is the sampling interval.

This equation forms the basis of Coulomb counting.

---

## 4.5 Coulomb Counting

Coulomb counting estimates SOC by integrating the current flowing into or out of the battery.

A general formulation is:

[
SOC(t)=SOC(t_0)
-\frac{1}{Q_{available}}
\int_{t_0}^{t}\eta I(\tau)d\tau
]

The method requires:

1. an initial SOC,
2. battery current,
3. sampling time,
4. battery capacity,
5. an appropriate charge/discharge convention.

Coulomb counting is computationally simple and is widely used as part of battery state estimation systems.

However, errors in current measurement, capacity, efficiency, sampling, or initial SOC can accumulate over time.

This makes Coulomb counting useful as a reference concept but not necessarily sufficient as the sole estimation method for this project.

---

## 4.6 Initial SOC

The initial SOC is important for any estimator that propagates SOC over time.

If:

[
SOC(t_0)=SOC_0
]

is incorrect, an estimation error can remain or propagate throughout subsequent calculations.

For an estimator based on current integration:

[
SOC(t)=SOC_0+\Delta SOC(t)
]

Therefore, an error in (SOC_0) produces a corresponding offset in the resulting estimate unless another measurement-based mechanism corrects it.

The EKF is of particular interest because measurement updates can correct the state estimate when the model and measurements provide sufficient information.

---

## 4.7 SOC Reference

A distinction must be made between:

### Estimated SOC

The SOC produced by the estimator being evaluated.

### Reference SOC

The SOC value used as a reference during model development and performance evaluation.

The reference SOC is not necessarily a directly measured physical quantity.

It may be obtained through:

* controlled laboratory procedures
* Coulomb counting under controlled conditions
* dataset-provided reference values
* experimentally established battery characterization procedures

The exact reference method must be documented for the selected dataset.

Therefore:

```text id="t7s3d5"
Measured Battery Data
        │
        ├── Current
        ├── Voltage
        └── Temperature
                │
                ▼
          SOC Estimator
                │
                ▼
         Estimated SOC
                │
                │ comparison
                ▼
         Reference SOC
                │
                ▼
       Performance Metrics
```

---

## 4.8 SOC Error

The instantaneous SOC estimation error can be defined as:

[
e_{SOC}(t)
==========

## SOC_{estimated}(t)

SOC_{reference}(t)
]

The absolute error is:

[
|e_{SOC}(t)|
============

|SOC_{estimated}(t)-SOC_{reference}(t)|
]

This distinction is important because positive and negative errors can cancel when calculating an average signed error.

The project will therefore use absolute or squared error metrics for primary performance evaluation.

---

## 4.9 Common SOC Error Metrics

Several metrics can be used to evaluate an estimator.

### Mean Absolute Error

[
MAE=
\frac{1}{N}
\sum_{k=1}^{N}
|e_k|
]

MAE provides the average magnitude of the SOC estimation error.

---

### Root Mean Square Error

[
RMSE=
\sqrt{
\frac{1}{N}
\sum_{k=1}^{N}
e_k^2
}
]

RMSE gives greater weight to larger errors.

---

### Maximum Absolute Error

[
E_{max}
=======

\max_k |e_k|
]

This identifies the largest observed deviation between estimated and reference SOC.

---

### Mean Error

[
ME=
\frac{1}{N}
\sum_{k=1}^{N}
e_k
]

Mean error can help identify systematic bias, but it should not be used alone because positive and negative errors can cancel.

---

## 4.10 SOC Estimation Error Sources

SOC estimation error can originate from multiple sources.

### Measurement errors

Examples include:

* current sensor error
* voltage sensor error
* temperature sensor error
* quantization
* sampling uncertainty

### Model errors

For model-based estimation:

* incorrect OCV-SOC relationship
* incorrect resistance
* insufficient model order
* parameter variation
* temperature dependence not represented

### Initialization errors

An incorrect initial SOC can introduce an initial estimation offset.

### Dataset limitations

AI estimators can be affected by:

* insufficient training data
* unbalanced SOC distributions
* limited temperature range
* limited current profiles
* limited aging conditions
* noise
* inconsistent reference SOC

### Algorithm limitations

Different algorithms have different sensitivities to:

* noise
* nonlinear behavior
* training distribution
* model assumptions
* parameter selection

---

## 4.11 SOC Observability

An important concept in state estimation is **observability**.

A battery state is observable when available measurements contain enough information to infer the state of interest through the system model.

For SOC estimation, voltage can provide information about SOC through the OCV-SOC relationship, while current describes SOC evolution.

Conceptually:

```text id="0k0p7r"
Current ───────► SOC Dynamics
                    │
                    ▼
                 Battery
                    │
                    ▼
                  Voltage
                    │
                    ▼
               State Update
                    │
                    ▼
               SOC Estimate
```

Observability depends on the battery model, operating point, measurement quality, and the relationship between SOC and measured outputs.

A nearly flat OCV-SOC region can provide less direct voltage information about SOC than a region where voltage changes more strongly with SOC.

This is one reason why SOC estimation performance can vary across the SOC range.

---

## 4.12 SOC and Temperature

SOC and temperature must be treated as related but distinct quantities.

Temperature can affect:

* available capacity
* terminal voltage
* internal resistance
* dynamic response
* charge/discharge behavior

Therefore, an estimator using voltage as an SOC-related signal may need to account for temperature.

The project will evaluate the importance of temperature based on the selected dataset rather than assuming a fixed temperature dependency.

---

## 4.13 SOC and Battery Aging

Battery aging changes the characteristics used by an SOC estimator.

For example, if available capacity decreases with aging:

[
Q_{available,new}
<
Q_{available,initial}
]

then using the original capacity value in a Coulomb-counting-based calculation can introduce an SOC error.

Similarly, changes in internal resistance can modify the relationship between current and terminal voltage.

Therefore, the selected dataset should be examined for information about battery aging and cycle history.

---

## 4.14 SOC Range

For this project, SOC is represented on a normalized percentage scale:

[
0% \le SOC \le 100%
]

However, the actual experimental data may not cover the entire interval.

For example, a dataset could contain measurements only over a restricted SOC range.

The project will not claim full-range SOC performance unless the evaluation dataset provides sufficient coverage of the relevant range.

---

## 4.15 SOC Estimation Requirements

The following preliminary requirements are derived from the SOC definition.

| ID          | Requirement                                                                                                                       | Type         |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| SOC-REQ-001 | The system shall produce an SOC estimate expressed on a percentage scale.                                                         | Functional   |
| SOC-REQ-002 | The SOC estimation system shall use clearly defined measurable inputs.                                                            | Functional   |
| SOC-REQ-003 | The current sign convention shall be explicitly defined.                                                                          | Interface    |
| SOC-REQ-004 | The initial SOC condition shall be defined for each evaluation scenario.                                                          | Test         |
| SOC-REQ-005 | Estimated SOC shall be evaluated against a documented reference SOC.                                                              | Verification |
| SOC-REQ-006 | SOC estimation error shall be quantified using defined evaluation metrics.                                                        | Performance  |
| SOC-REQ-007 | The valid SOC operating range shall be documented for each evaluation dataset.                                                    | Performance  |
| SOC-REQ-008 | Dataset temperature and battery-condition ranges shall be documented when available.                                              | Dataset      |
| SOC-REQ-009 | SOC estimates shall be constrained or handled appropriately when numerical results fall outside the physically defined SOC range. | Functional   |

These requirements are preliminary and will be refined when the dataset and estimator architecture are established.

---

## 4.16 Terminology Baseline

To maintain consistency throughout the project:

| Term            | Meaning                                    |
| --------------- | ------------------------------------------ |
| SOC             | State of Charge                            |
| Reference SOC   | SOC value used as the evaluation reference |
| Estimated SOC   | SOC produced by the estimator              |
| OCV             | Open-Circuit Voltage                       |
| ECM             | Equivalent Circuit Model                   |
| EKF             | Extended Kalman Filter                     |
| MAE             | Mean Absolute Error                        |
| RMSE            | Root Mean Square Error                     |
| (Q_{available}) | Available battery capacity                 |
| (I)             | Battery current                            |
| (V_t)           | Battery terminal voltage                   |
| (T)             | Battery temperature                        |

---

## 4.17 Engineering Decisions

The following decisions are established for the current baseline:

### Decision SOC-D-001

SOC will be represented as a percentage in the range:

[
0% \le SOC \le 100%
]

**Rationale:** This provides a common representation for comparison between estimation methods.

### Decision SOC-D-002

Estimated SOC and reference SOC will be treated as separate concepts.

**Rationale:** The estimator output must be evaluated against an independently documented reference.

### Decision SOC-D-003

SOC performance will be evaluated using quantitative error metrics.

**Rationale:** Visual comparison alone is insufficient to establish estimator performance.

### Decision SOC-D-004

No final SOC accuracy requirement will be established until the dataset, operating conditions, and evaluation procedure have been defined.

**Rationale:** A performance threshold must have an engineering basis and should not be selected arbitrarily.

---

## 4.18 Items Deferred to Later Phases

The following are not yet fixed:

* exact SOC reference generation method
* initial SOC values for experiments
* capacity estimation method
* charge/discharge efficiency model
* SOC error acceptance threshold
* evaluation dataset
* sampling rate
* estimator-specific input features
* estimator-specific normalization
* EKF state definition

These decisions will be addressed in later phases.

---

## 4.19 References

### [SOC-01] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 1. Background
**Publication:** Journal of Power Sources
**Year:** 2004
**DOI:** 10.1016/j.jpowsour.2004.02.031

[DOI: 10.1016/j.jpowsour.2004.02.031](https://doi.org/10.1016/j.jpowsour.2004.02.031)

### [SOC-02] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 2. Modeling and identification
**Publication:** Journal of Power Sources
**Year:** 2004
**DOI:** 10.1016/j.jpowsour.2004.02.032

[DOI: 10.1016/j.jpowsour.2004.02.032](https://doi.org/10.1016/j.jpowsour.2004.02.032)

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

Official documentation covering battery SOC estimation using battery models and Kalman filtering.

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html?utm_source=chatgpt.com)

### [BAT-01] Hu, X., Li, S., Peng, H.

**Title:** A comparative study of equivalent circuit models for Li-ion batteries
**Publication:** Journal of Power Sources
**Year:** 2012
**DOI:** 10.1016/j.jpowsour.2011.10.013

[DOI: 10.1016/j.jpowsour.2011.10.013](https://doi.org/10.1016/j.jpowsour.2011.10.013)

---

## 4.20 Status

| Item                          | Status                    |
| ----------------------------- | ------------------------- |
| SOC definition                | Established               |
| SOC mathematical formulation  | Established               |
| Coulomb counting concept      | Established               |
| Reference SOC concept         | Established               |
| SOC error definition          | Established               |
| Evaluation metrics            | Defined                   |
| SOC terminology               | Baseline established      |
| SOC performance target        | Pending                   |
| Reference SOC source          | Pending dataset selection |
| Initial SOC test conditions   | Pending                   |
| Final SOC acceptance criteria | Pending                   |
