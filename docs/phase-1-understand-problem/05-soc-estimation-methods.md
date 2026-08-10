# SOC Estimation Methods

**Document:** SOC Estimation Methods
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-05
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 5.1 Purpose

This document defines the SOC estimation methods considered in the project and establishes the technical basis for their later implementation and comparison.

The methods considered are:

* Coulomb Counting
* Open-Circuit Voltage (OCV)
* Extended Kalman Filter (EKF)
* K-Nearest Neighbors (KNN)
* Artificial Neural Network (ANN)
* Adaptive Neuro-Fuzzy Inference System (ANFIS)
* Decision Tree

The project will use Coulomb counting and OCV primarily as foundational and reference methods, while EKF and the selected AI methods form the main estimator comparison.

---

## 5.2 Classification of Methods

SOC estimation methods can broadly be divided into three groups:

```text
SOC Estimation
│
├── Direct / Measurement-Based
│   ├── OCV
│   └── Coulomb Counting
│
├── Model-Based
│   └── EKF
│
└── Data-Driven
    ├── KNN
    ├── ANN
    ├── ANFIS
    └── Decision Tree
```

Each category uses different assumptions and information.

---

## 5.3 Coulomb Counting

### 5.3.1 Principle

Coulomb counting estimates SOC by integrating battery current over time.

[
SOC(t)=SOC(t_0)
-\frac{1}{Q_{available}}
\int_{t_0}^{t}\eta I(\tau)d\tau
]

For discrete measurements:

[
SOC_k =
SOC_{k-1}
---------

\frac{\eta I_k\Delta t}{Q_{available}}
]

### 5.3.2 Advantages

* simple mathematical structure
* low computational cost
* easy to implement
* directly related to charge transfer

### 5.3.3 Limitations

* depends on accurate initial SOC
* current measurement errors accumulate
* capacity uncertainty introduces error
* efficiency assumptions can introduce error
* does not directly correct accumulated drift

### 5.3.4 Role in this project

Coulomb counting will be used primarily as a fundamental SOC estimation method and may provide a useful reference or initialization mechanism.

It is not assumed to be the final estimator.

---

## 5.4 Open-Circuit Voltage Method

### 5.4.1 Principle

OCV-based SOC estimation uses a relationship between battery open-circuit voltage and SOC:

[
SOC=f^{-1}(OCV)
]

or:

[
OCV=f(SOC,T)
]

The inverse relationship can then be used to estimate SOC from voltage.

### 5.4.2 Advantages

* conceptually simple
* low computational cost
* provides a direct relationship between voltage and SOC under appropriate equilibrium conditions

### 5.4.3 Limitations

* requires the battery to be sufficiently close to equilibrium
* OCV-SOC relationship depends on battery chemistry
* temperature can affect the relationship
* hysteresis can affect voltage
* limited usefulness during dynamic operation

### 5.4.4 Role in this project

OCV will primarily provide theoretical and battery-model background.

If suitable OCV data are available, the OCV-SOC relationship may also be used during battery model parameterization.

---

## 5.5 Extended Kalman Filter

### 5.5.1 Principle

The Extended Kalman Filter estimates system states from a nonlinear dynamic model and measurements.

A nonlinear state-space representation can be written as:

[
x_k=f(x_{k-1},u_k)+w_k
]

[
y_k=h(x_k,u_k)+v_k
]

where:

* (x_k) is the system state,
* (u_k) is the input,
* (y_k) is the measurement,
* (w_k) is process noise,
* (v_k) is measurement noise.

The EKF linearizes the nonlinear model around the current estimated state.

For the battery application, the state vector may include SOC and one or more dynamic battery states.

A conceptual state vector is:

[
x=
\begin{bmatrix}
SOC\
V_{RC}
\end{bmatrix}
]

The exact state vector will be defined during the battery-model phase.

---

### 5.5.2 EKF estimation cycle

The EKF operates through two main steps.

#### Prediction

The previous state estimate is propagated through the battery model.

[
\hat{x}_{k|k-1}
===============

f(\hat{x}_{k-1|k-1},u_k)
]

The covariance is also predicted.

#### Update

The predicted state is corrected using the measured battery output.

[
y_k-\hat{y}_k
]

is used as the measurement innovation.

The Kalman gain determines how strongly the measurement affects the updated state.

Conceptually:

```text
             Previous State
                    │
                    ▼
              Prediction
                    │
                    ▼
            Predicted State
                    │
             ┌──────┴──────┐
             │             │
          Model         Measurement
             │             │
             └──────┬──────┘
                    ▼
                EKF Update
                    │
                    ▼
              Estimated SOC
```

---

### 5.5.3 Advantages

* incorporates a physical battery model
* uses measured information to correct model prediction
* suitable for dynamic systems
* can estimate internal states that cannot be directly measured
* provides an uncertainty representation through state covariance

### 5.5.4 Limitations

* depends on battery model quality
* requires model parameters
* requires noise covariance selection
* requires an appropriate initial state
* computationally more complex than simple Coulomb counting
* nonlinear behavior can reduce EKF performance when linearization becomes inadequate

### 5.5.5 Role in this project

EKF is the principal model-based estimator in the project.

Its performance will be compared against the selected AI methods under defined test conditions.

---

# 5.6 K-Nearest Neighbors

## 5.6.1 Principle

KNN estimates the output for a new sample based on nearby samples in the training dataset.

For SOC estimation, an input vector could be represented as:

[
z=
\begin{bmatrix}
V & I & T
\end{bmatrix}
]

The algorithm identifies the (K) training samples closest to the new input and estimates SOC based on their known SOC values.

For a regression implementation, a common approach is to calculate a weighted or unweighted average of neighboring target values.

---

## 5.6.2 Advantages

* simple concept
* little explicit model structure required
* can represent nonlinear relationships
* useful as a baseline data-driven method

## 5.6.3 Limitations

* prediction can become computationally expensive as the dataset grows
* sensitive to feature scaling
* performance depends on the selected value of (K)
* sensitive to the distance metric
* depends strongly on the distribution of training samples

## 5.6.4 Role in this project

KNN provides a relatively simple data-driven baseline against which more complex AI methods can be compared.

---

# 5.7 Artificial Neural Network

## 5.7.1 Principle

An ANN learns a nonlinear mapping between input features and target SOC.

A simplified network can be represented as:

```text
Voltage ───────┐
Current ───────┼──► Input Layer ─► Hidden Layers ─► Output ─► SOC
Temperature ───┘
```

A neuron can be represented mathematically as:

[
z=f(Wx+b)
]

where:

* (x) is the input vector,
* (W) is a weight matrix,
* (b) is a bias,
* (f) is an activation function.

The network parameters are learned from training data.

---

## 5.7.2 Advantages

* can model nonlinear relationships
* flexible architecture
* suitable for multivariable inputs
* can learn complex mappings from experimental data

## 5.7.3 Limitations

* requires representative training data
* architecture and hyperparameters affect performance
* may overfit training data
* training requires appropriate validation
* model behavior can be difficult to interpret

## 5.7.4 Role in this project

ANN will be evaluated as a primary nonlinear data-driven SOC estimator.

---

# 5.8 Adaptive Neuro-Fuzzy Inference System

## 5.8.1 Principle

ANFIS combines fuzzy inference with adaptive learning.

A simplified ANFIS structure contains:

```text
Inputs
  │
  ▼
Fuzzification
  │
  ▼
Rule Evaluation
  │
  ▼
Normalization
  │
  ▼
Defuzzification
  │
  ▼
SOC Estimate
```

The system uses fuzzy rules while adapting parameters based on training data.

A simplified fuzzy rule may have the form:

> If voltage is high and current is low, then SOC is high.

The actual rule structure and membership functions will be determined during implementation.

---

## 5.8.2 Advantages

* can represent nonlinear relationships
* combines fuzzy inference and learning
* provides a rule-based representation
* can be useful for systems with nonlinear input-output relationships

## 5.8.3 Limitations

* number of rules can grow rapidly with input variables
* membership-function selection affects performance
* training complexity can increase with model size
* requires appropriate feature and rule design

## 5.8.4 Role in this project

ANFIS will be evaluated as a nonlinear data-driven estimator and compared with ANN and the other candidate methods.

---

# 5.9 Decision Tree

## 5.9.1 Principle

A Decision Tree estimates an output by recursively dividing the input space according to feature values.

A simplified structure is:

```text
             Voltage < threshold?
                /          \
              Yes           No
              /               \
      Current < threshold?     ...
          /       \
        SOC       SOC
```

For regression, the terminal nodes provide estimated continuous output values.

---

## 5.9.2 Advantages

* relatively easy to interpret
* can represent nonlinear relationships
* does not require a physical battery model
* useful for feature-based analysis

## 5.9.3 Limitations

* individual trees can overfit
* performance depends on tree depth and splitting rules
* predictions can be discontinuous
* sensitive to training-data distribution

## 5.9.4 Role in this project

Decision Tree will provide an interpretable data-driven baseline.

---

# 5.10 Comparison of Candidate Methods

| Method           | Category          |       Physical Model |        Training Required | Nonlinear Mapping | Main Limitation           |
| ---------------- | ----------------- | -------------------: | -----------------------: | ----------------: | ------------------------- |
| Coulomb Counting | Measurement-based |                   No |                       No |           Limited | Accumulated error         |
| OCV              | Measurement-based | Battery relationship |                       No |               Yes | Requires equilibrium      |
| EKF              | Model-based       |                  Yes | Parameter identification |               Yes | Model dependence          |
| KNN              | Data-driven       |                   No |                      Yes |               Yes | Dataset dependence        |
| ANN              | Data-driven       |                   No |                      Yes |               Yes | Training/overfitting      |
| ANFIS            | Data-driven       |                   No |                      Yes |               Yes | Model/rule complexity     |
| Decision Tree    | Data-driven       |                   No |                      Yes |               Yes | Overfitting/discontinuity |

---

# 5.11 Common Evaluation Inputs

To ensure a meaningful comparison, the candidate estimators should use a clearly defined set of available signals.

The initial candidate input set is:

[
X=
\begin{bmatrix}
V & I & T
\end{bmatrix}
]

where:

* (V) = battery voltage
* (I) = battery current
* (T) = battery temperature

Additional features may be considered if justified by the dataset.

For the EKF, these signals will be used according to the selected battery model rather than simply being treated as generic machine-learning features.

---

# 5.12 Fair Comparison Strategy

The estimators should be compared under common conditions wherever technically appropriate.

The comparison should define:

### Dataset split

The data should be separated into:

* training data
* validation data
* test data

The test data must not be used to train the final estimator.

### Common reference

All estimators should be evaluated against the same documented reference SOC for a given test scenario.

### Common test conditions

Where possible, the same current profiles, temperature conditions, SOC ranges, and battery conditions should be used for comparison.

### Common metrics

The initial evaluation metrics are:

* MAE
* RMSE
* maximum absolute error

Additional metrics may be added if justified.

---

# 5.13 Training and Evaluation Concept

The data-driven estimators follow:

```text
Raw Dataset
     │
     ▼
Data Quality Check
     │
     ▼
Preprocessing
     │
     ▼
Feature Selection
     │
     ▼
Train / Validation / Test Split
     │
     ├──────────────┐
     ▼              ▼
Training        Validation
     │              │
     └──────┬───────┘
            ▼
       Final Model
            │
            ▼
        Test Data
            │
            ▼
     Performance Metrics
```

The EKF follows a different workflow:

```text
Battery Data
     │
     ▼
Battery Model Identification
     │
     ▼
Model Parameters
     │
     ▼
EKF Configuration
     │
     ├── State Initialization
     ├── Covariance
     ├── Process Noise
     └── Measurement Noise
     │
     ▼
Test Data
     │
     ▼
Estimated SOC
```

These workflows should not be forced into identical implementation procedures because the estimators have fundamentally different structures.

---

# 5.14 Hybrid Estimation Concept

The hybrid stage is intended to investigate whether the strengths of model-based and data-driven estimation can be combined.

A generic architecture is:

```text
                    Battery Signals
                 ┌──────┼──────┐
                 │      │      │
                 ▼      ▼      ▼
                V       I      T
                 │      │      │
          ┌──────┴──────┴──────┐
          │                    │
          ▼                    ▼
     AI Estimator             EKF
          │                    │
          │                    │
          └─────────┬──────────┘
                    ▼
              Hybrid Logic
                    │
                    ▼
              Estimated SOC
```

The hybrid logic could potentially involve:

* estimator fusion
* weighted combination
* correction of model-based estimation
* AI-based residual correction
* state-dependent selection

However, **no hybrid architecture is selected at this stage**.

The architecture will be determined after the individual estimators have been implemented and evaluated.

---

# 5.15 Method Selection Rationale

The selected candidate methods provide different engineering characteristics.

### EKF

Provides the primary model-based approach.

### KNN

Provides a simple data-driven baseline.

### ANN

Provides a flexible nonlinear learning method.

### ANFIS

Provides a learning approach with fuzzy-rule representation.

### Decision Tree

Provides an interpretable tree-based model.

This diversity is useful because the project is not intended merely to compare multiple implementations of the same type of estimator.

It investigates different ways of representing the relationship between measurable battery behavior and SOC.

---

# 5.16 Preliminary Requirements

| ID          | Requirement                                                                              | Type         |
| ----------- | ---------------------------------------------------------------------------------------- | ------------ |
| EST-REQ-001 | The project shall implement at least one model-based SOC estimator.                      | Functional   |
| EST-REQ-002 | The project shall evaluate multiple data-driven SOC estimation methods.                  | Functional   |
| EST-REQ-003 | The EKF shall use a defined battery state-space representation.                          | Functional   |
| EST-REQ-004 | Data-driven estimators shall use documented training and validation procedures.          | Process      |
| EST-REQ-005 | The final test data shall remain independent from model training.                        | Verification |
| EST-REQ-006 | Candidate estimators shall be evaluated against a common reference SOC where applicable. | Verification |
| EST-REQ-007 | Estimator performance shall be quantified using defined metrics.                         | Performance  |
| EST-REQ-008 | The hybrid estimator architecture shall be selected based on evaluation evidence.        | Decision     |
| EST-REQ-009 | The final estimator selection shall be documented with engineering rationale.            | Traceability |

---

# 5.17 Engineering Decisions

### Decision EST-D-001

EKF is the primary model-based SOC estimator.

**Rationale:** It provides a state-estimation framework suitable for nonlinear battery models and directly supports the project's intended model-based estimation workflow.

### Decision EST-D-002

KNN, ANN, ANFIS, and Decision Tree are the initial AI candidate methods.

**Rationale:** They provide different data-driven approaches for nonlinear SOC estimation.

### Decision EST-D-003

Coulomb counting and OCV are treated as foundational/reference methods rather than the primary AI-vs-EKF comparison set.

**Rationale:** They establish fundamental SOC estimation principles and provide useful battery-model context.

### Decision EST-D-004

The hybrid architecture will not be fixed before individual estimator evaluation.

**Rationale:** Selecting the architecture before performance evidence is available would introduce an unsupported implementation assumption.

---

# 5.18 Items Deferred to Later Phases

The following remain open:

* exact estimator input features
* data normalization
* KNN value of (K)
* KNN distance metric
* ANN architecture
* ANN activation functions
* ANN training algorithm
* ANFIS membership functions
* ANFIS rule structure
* Decision Tree depth
* Decision Tree splitting criteria
* EKF state vector
* EKF battery model
* process-noise covariance
* measurement-noise covariance
* hybrid architecture
* estimator accuracy target

These decisions will be established during implementation and evaluation.

---

# 5.19 References

### [EST-01] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 1. Background
**Publication:** Journal of Power Sources
**Year:** 2004
**DOI:** 10.1016/j.jpowsour.2004.02.031

[DOI: 10.1016/j.jpowsour.2004.02.031](https://doi.org/10.1016/j.jpowsour.2004.02.031)

### [EST-02] Plett, G. L.

**Title:** Extended Kalman filtering for battery management systems of LiPB-based HEV battery packs - Part 2. Modeling and identification
**Publication:** Journal of Power Sources
**Year:** 2004
**DOI:** 10.1016/j.jpowsour.2004.02.032

[DOI: 10.1016/j.jpowsour.2004.02.032](https://doi.org/10.1016/j.jpowsour.2004.02.032)

### [BAT-01] Hu, X., Li, S., Peng, H.

**Title:** A comparative study of equivalent circuit models for Li-ion batteries
**Publication:** Journal of Power Sources
**Year:** 2012
**DOI:** 10.1016/j.jpowsour.2011.10.013

[DOI: 10.1016/j.jpowsour.2011.10.013](https://doi.org/10.1016/j.jpowsour.2011.10.013)

### [MATLAB-01] MathWorks

**Title:** Battery State-of-Charge Estimation
**Organization:** MathWorks

Official MATLAB/Simulink documentation covering battery SOC estimation using battery models and Kalman filtering.

[MathWorks - Battery State-of-Charge Estimation](https://www.mathworks.com/help/simscape-battery/ug/battery-state-of-charge-estimation.html?utm_source=chatgpt.com)

### [MATLAB-02] MathWorks

**Title:** Battery State of Charge Estimation Using Deep Learning
**Organization:** MathWorks

Official documentation covering data preparation, neural-network-based SOC estimation, testing, and Simulink integration.

[MathWorks - Battery State of Charge Estimation Using Deep Learning](https://www.mathworks.com/help/deeplearning/ug/battery-state-of-charge-estimation-using-deep-learning.html?utm_source=chatgpt.com)

---

# 5.20 Status

| Item                        | Status        |
| --------------------------- | ------------- |
| Candidate methods           | Established   |
| Method classification       | Established   |
| EKF role                    | Established   |
| AI method set               | Established   |
| Initial comparison strategy | Established   |
| Hybrid concept              | Established   |
| Final hybrid architecture   | Pending       |
| Model structure             | Pending       |
| AI hyperparameters          | Pending       |
| Dataset                     | Pending       |
| Performance targets         | Pending       |
| Experimental comparison     | Not performed |
