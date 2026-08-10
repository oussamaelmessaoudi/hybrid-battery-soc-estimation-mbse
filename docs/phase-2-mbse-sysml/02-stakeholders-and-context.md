# Stakeholders and Context

**Document:** Stakeholders and Context
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-02
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 2.1 Purpose

This document identifies the stakeholders and external entities relevant to the Hybrid Battery SOC Estimation System.

The objective is to establish:

* who has an interest in the system;
* what each stakeholder expects;
* what external entities interact with the system;
* what information crosses the system boundary;
* which concerns must be reflected in the system requirements.

This document provides the basis for the system context and use-case models.

---

# 2.2 System of Interest

The System of Interest (SoI) is:

**Hybrid Battery SOC Estimation System**

The system estimates the State of Charge of a Li-ion battery using:

* battery measurements;
* a battery model;
* an EKF;
* AI-based estimators;
* a hybrid estimation mechanism.

The SoI is treated as a software/model-based estimation system rather than a complete Battery Management System.

---

# 2.3 Stakeholder Identification

The initial stakeholder set is:

| ID      | Stakeholder              | Category               | Primary Concern                               |
| ------- | ------------------------ | ---------------------- | --------------------------------------------- |
| STK-001 | Project Engineer         | Technical              | Correct system design and implementation      |
| STK-002 | Systems Engineer         | Technical              | Requirements, architecture, and traceability  |
| STK-003 | Algorithm Engineer       | Technical              | Estimator accuracy and behavior               |
| STK-004 | Verification Engineer    | Technical              | Requirement verification and test evidence    |
| STK-005 | Project Supervisor       | Management / Technical | Project quality and engineering justification |
| STK-006 | Academic Evaluator       | Academic               | Methodology, results, and technical rigor     |
| STK-007 | Dataset Provider         | External               | Correct use and interpretation of data        |
| STK-008 | Battery Researcher       | Technical              | Battery model and SOC estimation validity     |
| STK-009 | Potential BMS Integrator | System                 | Practical applicability of the estimator      |

The actual project may involve several of these roles being performed by the same person.

The stakeholder model describes responsibilities and concerns, not necessarily separate individuals.

---

# 2.4 Stakeholder Concerns

## STK-001 - Project Engineer

The project engineer is responsible for implementing the system according to the defined requirements.

Primary concerns:

* clear requirements;
* reproducible implementation;
* maintainable models;
* correct algorithm implementation;
* consistent documentation;
* testability.

---

## STK-002 - Systems Engineer

The systems engineer focuses on the system-level definition.

Primary concerns:

* requirements completeness;
* system boundaries;
* architecture;
* interfaces;
* traceability;
* verification planning;
* consistency between system models and implementation.

---

## STK-003 - Algorithm Engineer

The algorithm engineer focuses on SOC estimation performance.

Primary concerns:

* estimator correctness;
* convergence;
* accuracy;
* computational complexity;
* sensitivity to operating conditions;
* robustness within the validated range.

---

## STK-004 - Verification Engineer

The verification role focuses on determining whether requirements have been satisfied.

Primary concerns:

* test definitions;
* test coverage;
* repeatability;
* objective acceptance criteria;
* test evidence;
* traceability between requirements and tests.

---

## STK-005 - Project Supervisor

The supervisor is concerned with the overall engineering quality and project progression.

Primary concerns:

* technical justification;
* project scope;
* methodology;
* progress;
* documented decisions;
* quality of final results.

---

## STK-006 - Academic Evaluator

The academic evaluator assesses whether the project demonstrates sufficient technical and methodological rigor.

Primary concerns:

* literature basis;
* MBSE methodology;
* technical implementation;
* experimental methodology;
* results;
* limitations;
* conclusions supported by evidence.

---

## STK-007 - Dataset Provider

The dataset provider supplies measurements or reference data used by the project.

Primary concerns:

* correct interpretation;
* data provenance;
* usage conditions;
* appropriate citation;
* correct representation of measurement procedures.

---

## STK-008 - Battery Researcher

The battery research stakeholder is concerned with whether the battery behavior and SOC estimation methodology are technically sound.

Primary concerns:

* battery model validity;
* SOC definition;
* measurement quality;
* operating conditions;
* model assumptions;
* estimator limitations.

---

## STK-009 - Potential BMS Integrator

A potential BMS integrator represents a future engineering user of the SOC estimation function.

Primary concerns:

* required inputs;
* computational requirements;
* estimator latency;
* reliability;
* operating range;
* integration constraints.

This stakeholder is considered a future-use stakeholder rather than a confirmed project customer.

---

# 2.5 Stakeholder Needs

The initial stakeholder needs are:

| ID       | Stakeholder Need                                                               |
| -------- | ------------------------------------------------------------------------------ |
| NEED-001 | The system should provide a meaningful estimate of battery SOC.                |
| NEED-002 | The estimation process should use measurable battery information.              |
| NEED-003 | The estimation approach should be technically justified.                       |
| NEED-004 | The system should be evaluated against a documented reference.                 |
| NEED-005 | The estimation algorithms should be reproducible.                              |
| NEED-006 | The system should be developed using a structured engineering methodology.     |
| NEED-007 | Requirements should be traceable to implementation and verification.           |
| NEED-008 | Dataset provenance should be documented.                                       |
| NEED-009 | System limitations should be identified and documented.                        |
| NEED-010 | The estimator should be evaluated within clearly defined operating conditions. |

These stakeholder needs will be transformed into formal system requirements.

---

# 2.6 External Entities

The system context includes the following external entities.

### Physical Battery

Provides the physical behavior being estimated.

Relevant information:

* terminal voltage;
* current;
* temperature;
* physical battery state.

### Measurement System

Represents sensors or recorded measurement channels.

Provides:

* voltage;
* current;
* temperature;
* timestamps.

### Dataset

Represents recorded experimental data used during development and testing.

### Reference SOC

Represents the reference SOC used to evaluate the estimator.

The reference SOC is not necessarily a directly measured quantity.

Its generation method must be documented.

### MATLAB / Simulink

Represents the development and simulation environment.

### Engineer

Provides:

* requirements;
* configuration;
* model parameters;
* estimator configuration;
* test configuration.

### Verification Environment

Consumes:

* estimator outputs;
* reference data;
* test configuration.

Produces:

* verification results;
* performance metrics;
* evidence.

---

# 2.7 Context Diagram

The preliminary system context is:

```text id="f8m7qu"
                         ┌──────────────────┐
                         │ Project Engineer │
                         └────────┬─────────┘
                                  │
                         Configuration
                                  │
                                  ▼
┌───────────────┐        ┌──────────────────────────┐
│ Li-ion        │        │                          │
│ Battery       │───────►│ Hybrid Battery SOC       │
│               │         │ Estimation System       │
└───────────────┘        │                          │
       │                 │                          │
       │ Measurements    │                          │
       ▼                 └────────────┬─────────────┘
┌───────────────┐                      │
│ Measurement   │                      │ Estimated SOC
│ System        │                      ▼
└───────────────┘             ┌────────────────────┐
                              │ Verification       │
                              │ Environment        │
                              └─────────┬──────────┘
                                        │
                                        ▼
                                  Test Results
```

For development:

```text id="4a1l4x"
┌──────────────┐
│ Dataset      │
└──────┬───────┘
       │
       │ Recorded Measurements
       ▼
┌─────────────────────────────┐
│ Hybrid Battery SOC          │
│ Estimation System           │
└─────────────┬───────────────┘
              │
              │ Estimated SOC
              ▼
       ┌──────────────┐
       │ Reference SOC│
       └──────────────┘
```

The second context represents the offline development and evaluation environment rather than the physical deployment environment.

---

# 2.8 External Interfaces

The preliminary interfaces are:

| Interface ID | Source                   | Destination              | Information                      |
| ------------ | ------------------------ | ------------------------ | -------------------------------- |
| IF-001       | Battery                  | Estimation System        | Physical battery measurements    |
| IF-002       | Measurement System       | Estimation System        | Voltage/current/temperature/time |
| IF-003       | Dataset                  | Estimation System        | Recorded measurements            |
| IF-004       | Engineer                 | Estimation System        | Configuration and parameters     |
| IF-005       | Estimation System        | Verification Environment | Estimated SOC                    |
| IF-006       | Reference SOC            | Verification Environment | Reference SOC                    |
| IF-007       | Verification Environment | Engineer                 | Test results                     |
| IF-008       | MATLAB/Simulink          | Estimation System        | Model execution environment      |

These interfaces are conceptual at this stage.

Their detailed data definitions will be established in `08-system-interfaces.md`.

---

# 2.9 Context Modes

The system will be considered in two main contexts.

## Mode A - Offline Development and Evaluation

```text id="7j7j9b"
Dataset
   │
   ├── Current
   ├── Voltage
   ├── Temperature
   └── Time
          │
          ▼
SOC Estimation System
          │
          ▼
Estimated SOC
          │
          ▼
Comparison
          ▲
          │
Reference SOC
```

This mode supports:

* model development;
* AI training;
* parameter identification;
* estimator comparison;
* performance evaluation.

---

## Mode B - Real-Time Estimation Concept

```text id="j6l8r5"
Battery
   │
   ▼
Measurements
   │
   ▼
SOC Estimation System
   │
   ▼
Estimated SOC
```

This represents the intended functional behavior of the estimator if deployed in a real-time BMS environment.

The project may simulate this behavior without implementing production BMS hardware.

---

# 2.10 Stakeholder Need to System Function Relationship

Initial mapping:

| Need     | Supporting Function                |
| -------- | ---------------------------------- |
| NEED-001 | Estimate SOC                       |
| NEED-002 | Acquire measurements               |
| NEED-003 | Configure and execute estimation   |
| NEED-004 | Evaluate SOC estimate              |
| NEED-005 | Reproduce estimation process       |
| NEED-006 | Manage system model                |
| NEED-007 | Maintain traceability              |
| NEED-008 | Manage dataset information         |
| NEED-009 | Manage limitations and assumptions |
| NEED-010 | Define operating conditions        |

This mapping will be refined after the functional decomposition is created.

---

# 2.11 Stakeholder Need to Requirement Flow

The MBSE transformation will follow:

```text id="v9wzq0"
Stakeholder
    │
    ▼
Stakeholder Concern
    │
    ▼
Stakeholder Need
    │
    ▼
System Requirement
    │
    ▼
Function
    │
    ▼
System Element
    │
    ▼
Verification
```

Example:

```text id="1i9y4c"
Algorithm Engineer
       │
       ▼
Needs meaningful SOC accuracy
       │
       ▼
PERF-REQ-xxx
       │
       ▼
SOC Estimation Function
       │
       ▼
Estimator
       │
       ▼
Performance Test
```

The final performance requirement must be based on project analysis and should not be assigned an arbitrary numerical value at this stage.

---

# 2.12 Context Assumptions

The following assumptions are currently made:

### ASSUMP-CTX-001

The battery measurements used by the estimator are available with sufficient timing information.

### ASSUMP-CTX-002

Voltage and current measurements correspond to the same measurement sequence.

### ASSUMP-CTX-003

The selected dataset provides enough information to interpret the recorded signals.

### ASSUMP-CTX-004

A reference SOC can be obtained or derived with sufficient documentation for evaluation.

### ASSUMP-CTX-005

The estimator is evaluated only within the operating conditions represented by the available data.

### ASSUMP-CTX-006

The project does not represent a complete production BMS.

These assumptions must be reviewed as the project develops.

---

# 2.13 Context Constraints

The system context is subject to:

* dataset availability;
* measurement quality;
* sampling limitations;
* battery operating range;
* computational resources;
* MATLAB/Simulink capabilities;
* project scope;
* available validation information.

These constraints may influence later architecture decisions.

---

# 2.14 Context Boundaries

The following are outside the current system boundary:

### Battery Hardware Design

The project uses battery measurements but does not design the physical battery.

### Sensor Hardware Design

The project does not develop the physical current, voltage, or temperature sensors.

### Battery Thermal Management

Thermal control is outside scope.

### Cell Balancing

Cell balancing is outside scope.

### Complete BMS

The project develops the SOC estimation function rather than a complete BMS.

### Vehicle Control

Vehicle-level control functions are outside the system boundary.

---

# 2.15 Context Evolution

The system context may evolve after:

* dataset selection;
* battery model selection;
* estimator architecture definition;
* hybrid architecture definition.

Changes must be documented rather than silently modifying the baseline.

---

# 2.16 Initial Context Traceability

| Context Element          | Related Phase 1 Element |
| ------------------------ | ----------------------- |
| Li-ion Battery           | System Definition       |
| Measurements             | Dataset Requirements    |
| SOC Reference            | Dataset Requirements    |
| SOC Estimation System    | Project Objectives      |
| EKF                      | SOC Estimation Methods  |
| AI Estimators            | SOC Estimation Methods  |
| Verification Environment | Verification Strategy   |
| Engineer                 | Project Stakeholder     |
| Dataset                  | Dataset Requirements    |

---

# 2.17 Engineering Decisions

### DEC-CTX-001 - Two Evaluation Contexts

The project distinguishes between offline development/evaluation and a conceptual real-time estimation context.

**Reason:** AI training and experimental evaluation require recorded data, while the final estimator concept is intended to represent a sequential SOC estimation process.

### DEC-CTX-002 - Battery Outside the Estimator Boundary

The physical battery is treated as an external entity.

**Reason:** The project estimates battery SOC but does not develop the physical battery.

### DEC-CTX-003 - Reference SOC Outside the Estimator

Reference SOC is used for evaluation and is not treated as a normal estimator input.

**Reason:** Providing the reference SOC directly to the estimator would invalidate the evaluation.

### DEC-CTX-004 - Production BMS Excluded

The SOC estimator is modeled as a subsystem/function that could conceptually be integrated into a BMS.

**Reason:** This keeps the project focused on SOC estimation while maintaining a realistic automotive system context.

---

# 2.18 Context Review Checklist

| Item                             | Status      |
| -------------------------------- | ----------- |
| System of Interest identified    | Complete    |
| Stakeholders identified          | Complete    |
| Stakeholder concerns identified  | Complete    |
| Stakeholder needs identified     | Complete    |
| External entities identified     | Complete    |
| Initial interfaces identified    | Complete    |
| System boundary defined          | Complete    |
| Development context defined      | Complete    |
| Real-time context defined        | Preliminary |
| Assumptions documented           | Complete    |
| Constraints documented           | Complete    |
| Context traceability established | Complete    |

---

# 2.19 Next Activity

The next document is:

**`03-system-context.md`**

It will convert this stakeholder analysis into the formal system context model, with a more precise definition of:

* system boundary;
* external actors;
* input flows;
* output flows;
* development environment;
* operational environment;
* system interfaces.

This context will then provide the foundation for:

**`04-system-requirements.md`**

where the stakeholder needs will be transformed into formal, testable system requirements.

---

# 2.20 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm)

### [MBSE-02] International Council on Systems Engineering

**Organization:** INCOSE

[INCOSE](https://www.incose.org/)
