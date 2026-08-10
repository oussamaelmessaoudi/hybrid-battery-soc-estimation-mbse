# Project Overview

## 1. Project Title

**Hybrid Li-ion Battery State of Charge Estimation Using AI Algorithms and Extended Kalman Filter Under an MBSE Cycle**

## 2. Project Context

State of Charge (SOC) estimation is a key function of a Battery Management System (BMS). SOC represents the available charge of a battery relative to its rated or usable capacity and is expressed as a percentage.

Accurate SOC estimation is particularly important in electrified vehicles because the estimated battery state is used by vehicle energy management and related functions.

Li-ion batteries exhibit nonlinear behaviour that depends on operating conditions such as current, voltage, temperature, SOC, and battery ageing. As a result, SOC cannot generally be obtained from a single direct measurement and must be estimated from available measurements and battery models.

## 3. Project Purpose

The purpose of this project is to design, implement, and evaluate a hybrid SOC estimation framework for a Li-ion battery.

The framework will investigate five estimation approaches:

- K-Nearest Neighbours (KNN)
- Artificial Neural Network (ANN)
- Adaptive Neuro-Fuzzy Inference System (ANFIS)
- Decision Tree
- Extended Kalman Filter (EKF)

The individual estimators will first be developed and evaluated independently. Their results will then be used to design and evaluate a hybrid SOC estimation approach.

## 4. Engineering Approach

The project follows a Model-Based Systems Engineering (MBSE) and Model-Based Design workflow.

The development process is organized into the following stages:

1. Requirement analysis
2. System definition
3. SysML modeling
4. Dataset preparation
5. Battery modeling
6. Individual SOC estimator development
7. Performance evaluation
8. Hybrid estimator development
9. Model-in-the-Loop (MIL) verification
10. Software-in-the-Loop (SIL) verification

MATLAB and Simulink will be used as the main development and simulation environment.

## 5. Main Inputs

The SOC estimation framework will consider battery measurements including:

- Battery voltage
- Battery current
- Battery temperature
- Time-dependent measurements

Additional variables may be introduced if required by the selected battery model or dataset.

## 6. Main Output

The primary output of the system is:

**Estimated Battery State of Charge (SOC), expressed as a percentage.**

## 7. Estimation Methods

The project will implement and compare:

| Method | Category |
|---|---|
| KNN | Machine Learning |
| ANN | Machine Learning |
| ANFIS | Neuro-Fuzzy |
| Decision Tree | Machine Learning |
| EKF | Model-Based Estimation |
| Hybrid Estimator | Combined Approach |

## 8. Performance Evaluation

The estimators will be evaluated using quantitative metrics including:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Square Error (RMSE)

Additional evaluation criteria may include computational cost, stability, and behaviour under different operating conditions.

## 9. Verification Strategy

The developed SOC estimation models will be evaluated using Model-in-the-Loop (MIL) testing in MATLAB/Simulink.

Where applicable, the final model will be prepared for Software-in-the-Loop (SIL) verification to compare the software implementation against the reference model.

## 10. Expected Outcome

The expected outcome is a documented and reproducible SOC estimation framework that:

- Defines clear system requirements.
- Provides a SysML-based system representation.
- Uses a documented battery dataset.
- Implements five individual SOC estimation methods.
- Provides a hybrid SOC estimation approach.
- Quantitatively compares the estimation methods.
- Includes MIL verification.
- Includes SIL verification where supported by the final implementation.
- Provides traceability between requirements, models, implementation, and tests.

## 11. Project Status

**Current phase:** Phase 1 - Understand the Problem

**Current release:** v0.1.0 - Requirement Analysis

**Current branch:** `feature/phase-1`

## 12. References

- MathWorks, "Battery State of Charge Estimation."
- MathWorks, "Battery State of Charge Estimation Using Deep Learning."
- NASA, "Prognostics Center of Excellence Data Set Repository."