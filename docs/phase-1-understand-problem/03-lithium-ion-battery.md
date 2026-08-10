# Lithium-Ion Battery Fundamentals

**Document:** Lithium-Ion Battery Fundamentals
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-03
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 3.1 Purpose

This document establishes the lithium-ion battery fundamentals required for the development of the SOC estimation system.

The focus is not to provide a complete electrochemical battery model. Instead, it identifies the battery characteristics that directly affect SOC estimation and later model selection.

The topics covered are:

* lithium-ion battery structure
* electrochemical operation
* electrical behavior
* charging and discharging
* voltage-current relationships
* temperature effects
* battery capacity
* internal resistance
* aging
* equivalent circuit representation
* relevance to SOC estimation

---

## 3.2 Lithium-Ion Cell Structure

A lithium-ion cell consists primarily of:

* a positive electrode
* a negative electrode
* an electrolyte
* a separator
* current collectors

During normal operation, lithium ions move between the positive and negative electrodes through the electrolyte.

Electrons travel through the external electrical circuit, while lithium ions move internally through the electrolyte.

A simplified representation is:

```text
             External Circuit
        e-  ───────────────────►
        │                       │
        │                       │
   ┌────▼─────┐             ┌───▼────┐
   │ Negative │             │Positive│
   │ Electrode│             │Electrode
   └────┬─────┘             └───┬─────┘
        │                       │
        │    Li+ movement       │
        └────── Electrolyte ────┘
               Separator
```

The exact electrode chemistry depends on the battery design. Therefore, the project will not assume a specific cathode or anode chemistry until the selected dataset and battery cell are identified.

---

## 3.3 Charge and Discharge Operation

During discharge, stored chemical energy is converted into electrical energy.

Lithium ions move from the negative electrode toward the positive electrode through the electrolyte, while electrons flow through the external circuit.

During charging, the direction of the electrochemical process is reversed.

A simplified representation is:

```text
Discharge:

Negative electrode
      │
      ├──── e- ────► External Load ────►
      │
      └──── Li+ ───► Electrolyte ──────► Positive electrode


Charge:

Negative electrode
      ▲
      │
      └──── Li+ ◄─── Electrolyte ◄──── Positive electrode
```

The electrical current direction used in mathematical models must be defined explicitly because different datasets and battery models can use different sign conventions.

---

## 3.4 Battery Voltage

The terminal voltage of a battery is not determined solely by SOC.

A simplified battery representation can be expressed as:

[
V_t = V_{OCV}(SOC,T) - V_{dynamic}(I,T,\text{state})
]

where:

* (V_t) is terminal voltage,
* (V_{OCV}) is the open-circuit voltage,
* (SOC) is State of Charge,
* (T) is temperature,
* (I) is battery current,
* (V_{dynamic}) represents dynamic voltage effects.

A simple resistive model can be written as:

[
V_t = V_{OCV} - I R_0
]

where (R_0) is an effective internal resistance.

This simplified expression is useful for understanding the relationship between current and terminal voltage, but it is not sufficient to represent the full dynamic behavior of a Li-ion battery.

---

## 3.5 Open-Circuit Voltage

Open-circuit voltage (OCV) is the voltage measured when the battery is at or near equilibrium and no significant external current is flowing.

The OCV-SOC relationship is important for SOC estimation because it provides a relationship between an electrical measurement and battery charge state.

In general:

[
V_{OCV}=f(SOC,T)
]

The relationship depends on battery chemistry and temperature.

An OCV-SOC curve therefore needs to be obtained or identified for the specific battery system being modeled rather than assumed to be universal.

This relationship will become particularly important when selecting and parameterizing the battery model used by the EKF.

---

## 3.6 Current

Battery current determines the rate at which charge is transferred.

A simplified relationship between current and SOC is obtained from Coulomb counting:

[
\frac{dSOC}{dt}=-\frac{\eta I}{Q_n}
]

where:

* (SOC) is the battery state of charge,
* (I) is battery current,
* (Q_n) is usable capacity,
* (\eta) represents charge/discharge efficiency.

The sign convention depends on how current is defined.

For this project, the current sign convention will be explicitly documented once the selected dataset is chosen.

This is important because reversing the current convention without adjusting the SOC equation can result in an incorrect estimator.

---

## 3.7 Battery Capacity

Battery capacity represents the amount of charge that can be delivered under specified conditions.

A nominal capacity is commonly expressed in ampere-hours:

[
Q_{Ah}=\int I(t),dt
]

subject to the relevant charge/discharge limits and test conditions.

The usable capacity can depend on:

* temperature
* discharge rate
* cutoff voltage
* battery aging
* operating conditions

Therefore, a fixed nominal capacity should not automatically be interpreted as the exact usable capacity under every operating condition.

For this project, the capacity value used by the SOC estimator must be associated with the selected battery dataset and its test conditions.

---

## 3.8 Internal Resistance

A battery exhibits internal resistance and other dynamic effects.

Under load, the terminal voltage differs from the equilibrium voltage due to internal electrical and electrochemical processes.

A simplified model is:

[
V_t=V_{OCV}-IR_0
]

However, the effective resistance can vary with:

* SOC
* temperature
* current
* battery aging

For dynamic SOC estimation, a more detailed representation may therefore be required.

---

## 3.9 Dynamic Battery Behavior

A battery does not respond instantaneously to a change in current.

Transient behavior can result from processes represented in equivalent-circuit models using resistive and capacitive elements.

A simplified first-order equivalent circuit can contain:

* an OCV source
* an ohmic resistance
* an RC polarization branch

Conceptually:

```text
        R0
  ────/\/\/\────┬──────── Vt
                │
               ┌┴┐
               │ │ RC branch
               └┬┘
                │
     OCV ───────┴────────
```

The RC branch represents dynamic voltage behavior that cannot be represented by a single resistance.

More complex models may contain multiple RC branches.

The final model complexity will be selected during the battery-model phase based on the dataset and estimation requirements.

---

## 3.10 Equivalent Circuit Models

Equivalent Circuit Models (ECMs) approximate battery electrical behavior using electrical components.

Common elements include:

* voltage sources
* resistors
* capacitors
* RC networks

A generic first-order ECM can be represented using the state vector:

[
x=
\begin{bmatrix}
SOC\
V_{RC}
\end{bmatrix}
]

The state equations can then be represented conceptually as:

[
\dot{SOC}=f(SOC,I)
]

[
\dot{V}*{RC}=g(V*{RC},I)
]

and the terminal voltage as:

[
V_t=h(SOC,V_{RC},I)
]

This state-space representation is particularly relevant to the EKF because the EKF requires a state transition model and a measurement model.

The final equations and parameters will be defined in the battery-model phase.

---

## 3.11 Temperature Effects

Temperature affects several battery characteristics, including:

* internal resistance
* reaction kinetics
* available capacity
* voltage response
* dynamic behavior

Low temperatures can increase resistance and reduce available performance, while higher temperatures can accelerate degradation mechanisms.

Because temperature affects the relationship between measured signals and SOC, temperature should be considered when developing and evaluating the SOC estimator.

The project therefore treats temperature as a potentially important input rather than assuming that SOC can always be estimated independently of temperature.

---

## 3.12 Battery Aging

Battery characteristics change over the battery lifetime.

Important aging effects include changes in:

* available capacity
* internal resistance
* power capability
* voltage response

For SOC estimation, capacity degradation is particularly relevant because SOC is related to available charge.

A simplified representation is:

[
SOC=\frac{Q_{remaining}}{Q_{available}}
]

where the available capacity can change with battery condition.

Therefore, an estimator developed from data corresponding to one battery condition may not necessarily have the same performance for another battery condition.

The selected dataset must therefore document the available aging information where possible.

---

## 3.13 Hysteresis

Some battery chemistries exhibit voltage hysteresis, meaning that the voltage response can depend on whether the battery is being charged or discharged and on its previous operating history.

Conceptually:

```text
Voltage
  │
  │       Charge
  │      /
  │     /
  │----/------ 
  │   /
  │  / Discharge
  │ /
  └──────────────── SOC
```

The exact magnitude and importance of hysteresis depend on the battery chemistry and operating conditions.

If hysteresis is significant in the selected dataset, it may need to be considered during battery model development.

---

## 3.14 Why These Characteristics Matter for SOC Estimation

The important relationships can be summarized as:

```text
                 Temperature
                     │
                     ▼
Current ───────► Battery Dynamics ───────► Terminal Voltage
   │                  │                         │
   │                  │                         │
   └──────────────► SOC State ◄────────────────┘
                        │
                        ▼
                  SOC Estimator
```

The SOC estimator therefore needs to account for the fact that:

* current affects SOC evolution
* SOC influences the equilibrium voltage
* current produces dynamic voltage changes
* temperature affects battery parameters and behavior
* aging can change capacity and resistance
* transient behavior contains information about internal battery states

These relationships provide the technical motivation for using both model-based and data-driven estimation methods.

---

## 3.15 Battery Model Requirements Derived from Phase 1

The following preliminary requirements are derived from the battery fundamentals.

| ID          | Requirement                                                                                                       | Type         |
| ----------- | ----------------------------------------------------------------------------------------------------------------- | ------------ |
| BAT-REQ-001 | The battery model shall represent the relationship between SOC and terminal voltage.                              | Functional   |
| BAT-REQ-002 | The battery model shall represent battery current as an input affecting SOC evolution.                            | Functional   |
| BAT-REQ-003 | The selected battery model shall support the state estimation method used by the EKF.                             | Functional   |
| BAT-REQ-004 | Battery parameter values shall be associated with the selected battery dataset and test conditions.               | Traceability |
| BAT-REQ-005 | The current sign convention shall be explicitly defined before estimator implementation.                          | Interface    |
| BAT-REQ-006 | Temperature effects shall be considered when supported by the selected dataset.                                   | Functional   |
| BAT-REQ-007 | Battery aging characteristics shall be documented when relevant information is available in the selected dataset. | Dataset      |

These are preliminary requirements and may be refined after the dataset and battery model are selected.

---

## 3.16 Engineering Assumptions

At this stage, the following assumptions are made:

1. The project concerns rechargeable lithium-ion battery systems.
2. Battery current, voltage, and temperature can be measured or are available in the selected dataset.
3. The selected dataset will provide sufficient information for SOC estimation.
4. The battery can be represented using an appropriate electrical model for the intended estimation task.
5. The selected model complexity will be justified using estimation requirements and available data.

These assumptions must be reviewed when the dataset is selected.

---

## 3.17 Items Deferred to Later Phases

The following decisions are intentionally not made in this document:

* exact cell chemistry
* cell nominal voltage
* nominal capacity
* battery pack configuration
* ECM order
* ECM parameters
* OCV-SOC curve
* temperature parameterization
* aging model
* EKF state vector
* process-noise covariance
* measurement-noise covariance

These will be established using the selected dataset and engineering analysis.

---

## 3.18 References

### [BAT-01] Hu, X., Li, S., Peng, H.

**Title:** A comparative study of equivalent circuit models for Li-ion batteries
**Publication:** Journal of Power Sources
**Year:** 2012
**DOI:** 10.1016/j.jpowsour.2011.10.013

This paper compares equivalent-circuit models for Li-ion batteries and provides background for selecting electrical battery model structures.

[DOI: 10.1016/j.jpowsour.2011.10.013](https://doi.org/10.1016/j.jpowsour.2011.10.013)

### [BAT-02] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 1. Background
**Publication:** Journal of Power Sources
**Year:** 2004
**DOI:** 10.1016/j.jpowsour.2004.02.031

This paper provides foundational background on battery state estimation and Kalman filtering.

[DOI: 10.1016/j.jpowsour.2004.02.031](https://doi.org/10.1016/j.jpowsour.2004.02.031)

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

Official documentation describing battery SOC estimation using battery models and Kalman filtering.

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html?utm_source=chatgpt.com)

### [BAT-03] NASA

**Title:** Li-ion Battery Aging Datasets
**Organization:** NASA Prognostics Center of Excellence

Candidate dataset source containing charge, discharge, impedance, temperature, current, voltage, and time-related battery measurements.

[NASA - Li-ion Battery Aging Datasets](https://data.nasa.gov/dataset/li-ion-battery-aging-datasets?utm_source=chatgpt.com)

---

## 3.19 Status

| Item                             | Status                   |
| -------------------------------- | ------------------------ |
| Cell fundamentals                | Established              |
| Charge/discharge behavior        | Established              |
| Voltage/current relationships    | Established              |
| OCV-SOC relationship             | Established conceptually |
| Equivalent circuit concept       | Established              |
| Temperature effects              | Established              |
| Aging considerations             | Established              |
| Battery model selection          | Pending                  |
| Battery parameters               | Pending                  |
| Dataset-specific characteristics | Pending                  |
