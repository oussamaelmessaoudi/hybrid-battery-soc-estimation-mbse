# MBSE Baseline

**Document:** MBSE Baseline
**Phase:** Phase 2 - MBSE / SysML
**Document ID:** PH2-01
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.2.0 - MBSE Baseline
**Branch:** `feature/phase-2`
**Status:** Draft

---

## 1.1 Purpose

This document establishes the Model-Based Systems Engineering baseline for the project.

The purpose of Phase 2 is to transform the textual system definition established during Phase 1 into a structured system model.

The MBSE baseline defines:

* the modeling objectives;
* the system modeling scope;
* the SysML artifacts;
* the modeling hierarchy;
* requirements traceability;
* system decomposition;
* interfaces;
* system behavior;
* verification relationships.

---

# 1.2 MBSE Objective

The objective of applying MBSE is to maintain a consistent relationship between:

```text
Stakeholder Need
       ↓
Project Objective
       ↓
System Requirement
       ↓
Function
       ↓
System Element
       ↓
Implementation
       ↓
Verification
       ↓
Evidence
```

The system model should therefore serve as a structured representation of the engineering problem rather than being used only to produce diagrams.

---

# 1.3 MBSE Scope

The MBSE work covers the SOC estimation system defined in Phase 1.

The model will represent:

* system context;
* stakeholders;
* requirements;
* use cases;
* system functions;
* logical system elements;
* interfaces;
* system behavior;
* operating states;
* traceability;
* verification relationships.

The model will not attempt to represent the complete vehicle or complete production BMS.

---

# 1.4 Modeling Approach

The project will use a progressive modeling approach.

```text
Phase 1
Problem Definition
       │
       ▼
Phase 2
MBSE / SysML
       │
       ├── Requirements
       ├── Context
       ├── Use Cases
       ├── Functions
       ├── Structure
       ├── Interfaces
       └── Behavior
       │
       ▼
Phase 3
Dataset
       │
       ▼
Phase 4
Battery Model
       │
       ▼
Phase 5
Estimators
```

The model will be refined as technical information becomes available.

---

# 1.5 System of Interest

The system of interest is:

**Hybrid Battery SOC Estimation System**

Its purpose is to estimate the State of Charge of a Li-ion battery using available battery measurements and estimation algorithms.

The system receives battery-related measurements and produces an estimated SOC.

---

# 1.6 System Boundary

The initial system boundary is:

```text
External Environment
─────────────────────────────────────────────
             │
             │ Battery Measurements
             ▼
┌────────────────────────────────────────────┐
│                                            │
│       Hybrid Battery SOC Estimation        │
│                  System                    │
│                                            │
│  ┌────────────┐       ┌────────────────┐  │
│  │ Battery    │       │ Data Processing │  │
│  │ Model      │──────►│                │  │
│  └────────────┘       └───────┬────────┘  │
│                               │           │
│               ┌───────────────┼────────┐  │
│               ▼               ▼        ▼  │
│             EKF          AI Estimators  │  │
│                           │               │  │
│                           ▼               │  │
│                     Hybrid Estimator     │  │
│                           │               │  │
└───────────────────────────┼───────────────┘
                            │
                            ▼
                       Estimated SOC
```

This is a conceptual boundary.

The detailed internal architecture will be developed through the subsequent MBSE artifacts.

---

# 1.7 External Entities

The initial external entities are:

| Entity                      | Role                                                  |
| --------------------------- | ----------------------------------------------------- |
| Li-ion Battery              | Physical system being observed                        |
| Measurement System          | Provides battery measurements                         |
| Dataset                     | Provides recorded measurement data during development |
| Reference SOC               | Provides evaluation reference                         |
| Engineer / Developer        | Defines, develops, and evaluates the system           |
| MATLAB/Simulink Environment | Supports implementation and simulation                |
| Verification Environment    | Executes defined verification activities              |

The final stakeholder and context analysis will refine this list.

---

# 1.8 Primary System Inputs

The system may receive:

| Input              | Description                                 |
| ------------------ | ------------------------------------------- |
| Current            | Battery current measurement                 |
| Voltage            | Battery terminal voltage                    |
| Temperature        | Battery temperature when required           |
| Time               | Timestamp or sampling information           |
| Initial Conditions | Initial SOC and model states where required |

The exact input set will depend on the selected estimator and battery model.

---

# 1.9 Primary System Output

The primary system output is:

**Estimated State of Charge (SOC)**

The output may be represented as:

[
\widehat{SOC}(k)
]

where:

* (k) represents the current sample;
* (\widehat{SOC}) represents the estimated SOC.

Additional diagnostic outputs may be defined later if required.

---

# 1.10 Candidate System Functions

The initial functional decomposition is:

```text
Hybrid Battery SOC Estimation System
│
├── Acquire Battery Measurements
│
├── Validate Measurements
│
├── Preprocess Data
│
├── Estimate Battery State
│   │
│   ├── Model-Based Estimation
│   │       └── EKF
│   │
│   └── Data-Driven Estimation
│           ├── KNN
│           ├── ANN
│           ├── ANFIS
│           └── Decision Tree
│
├── Evaluate / Combine Estimator Information
│
├── Generate SOC Estimate
│
└── Provide SOC Output
```

This is a preliminary functional structure.

The detailed functional decomposition will be defined in `06-functional-decomposition.md`.

---

# 1.11 Logical System Elements

The initial logical architecture contains:

```text
┌───────────────────────────────┐
│ Hybrid SOC Estimation System  │
├───────────────────────────────┤
│                               │
│ Measurement Processing        │
│                               │
│ Battery Model                 │
│                               │
│ EKF Estimator                 │
│                               │
│ AI Estimator Set              │
│                               │
│ Hybrid Estimator              │
│                               │
│ SOC Output                    │
│                               │
└───────────────────────────────┘
```

These are logical elements.

They are not yet mapped to specific software modules, Simulink blocks, or hardware components.

---

# 1.12 Requirements Modeling

Requirements established during Phase 1 will be formalized in SysML.

The requirements hierarchy will follow:

```text
Project Requirements
        │
        ├── System Requirements
        │
        ├── Functional Requirements
        │
        ├── Performance Requirements
        │
        ├── Data Requirements
        │
        ├── MBSE Requirements
        │
        └── Verification Requirements
```

Each requirement shall have:

* unique ID;
* name;
* textual statement;
* rationale where required;
* verification method;
* source or parent relationship where applicable.

---

# 1.13 Requirement Identification

The following requirement prefixes are retained from Phase 1:

| Prefix   | Category                    |
| -------- | --------------------------- |
| SYS-REQ  | System                      |
| FUNC-REQ | Functional                  |
| NFR-REQ  | Non-functional              |
| PERF-REQ | Performance                 |
| DATA-REQ | Dataset                     |
| MBSE-REQ | MBSE                        |
| VV-REQ   | Verification and validation |
| BAT-REQ  | Battery model               |
| EST-REQ  | Estimator                   |
| HYB-REQ  | Hybrid estimator            |

The formal numbering will be established in `04-system-requirements.md`.

---

# 1.14 SysML Model Structure

The project will use SysML concepts to represent the system from multiple viewpoints.

The planned model structure is:

```text
SysML Model
│
├── Requirements
│
├── Stakeholders / Context
│
├── Use Cases
│
├── Structure
│   ├── Blocks
│   └── Interfaces
│
├── Behavior
│   ├── Activities
│   └── State Machines
│
├── Constraints
│
└── Traceability
```

Not every SysML diagram type will be used unless it provides value to the project.

---

# 1.15 Planned SysML Artifacts

| Artifact                 | Purpose                                                     |
| ------------------------ | ----------------------------------------------------------- |
| Requirement Diagram      | Represent requirements and relationships                    |
| Block Definition Diagram | Represent system structure and decomposition                |
| Internal Block Diagram   | Represent internal connections and interfaces               |
| Use Case Diagram         | Represent system interactions                               |
| Activity Diagram         | Represent system functions and workflows                    |
| State Machine Diagram    | Represent system operating states                           |
| Parametric Diagram       | Represent important quantitative relationships where useful |

The final set may be reduced if an artifact does not provide useful engineering information.

---

# 1.16 Requirement Traceability

The MBSE model shall support traceability between requirements and system elements.

Example:

```text
EST-REQ-001
     │
     │ satisfies
     ▼
EKF Estimator
     │
     │ verified by
     ▼
MIL Test Case
     │
     │ produces
     ▼
Verification Evidence
```

This relationship will later be extended to include functions, interfaces, models, and implementation elements.

---

# 1.17 Model-to-Implementation Relationship

The MBSE model will not replace MATLAB/Simulink implementation.

Instead:

```text
SysML
  │
  │ System definition
  ▼
System Architecture
  │
  ▼
MATLAB / Simulink
  │
  ├── Battery Model
  ├── EKF
  ├── AI Estimators
  └── Hybrid Estimator
  │
  ▼
Verification
```

SysML describes the system at the systems-engineering level.

MATLAB/Simulink will provide the mathematical modeling, simulation, algorithm implementation, and testing environment.

---

# 1.18 Modeling Principles

The following principles apply to Phase 2.

### MBSE-P-001 - Traceability

Every important system requirement should be traceable to one or more system elements and verification activities.

### MBSE-P-002 - Separation of Concerns

Requirements, functions, logical elements, implementation details, and test results shall not be treated as the same artifact.

### MBSE-P-003 - Progressive Refinement

The model shall become more detailed as project information becomes available.

### MBSE-P-004 - Evidence-Based Decisions

Architecture decisions shall be supported by engineering reasoning or project evidence.

### MBSE-P-005 - Explicit Uncertainty

Unknown or pending decisions shall be explicitly marked rather than silently assumed.

### MBSE-P-006 - Consistent Terminology

The same terms shall be used across:

* SysML;
* MATLAB/Simulink;
* documentation;
* source code;
* test cases;
* final report.

---

# 1.19 Modeling Levels

The project will use three main levels.

## Level 1 - System Context

Defines:

* system of interest;
* external entities;
* inputs;
* outputs;
* system boundary.

## Level 2 - Logical Architecture

Defines:

* system functions;
* logical components;
* relationships;
* interfaces.

## Level 3 - Implementation Architecture

Defines:

* MATLAB/Simulink models;
* algorithm implementations;
* software elements;
* test implementations.

The implementation architecture will be developed after the logical architecture.

---

# 1.20 Verification and Validation Relationship

The MBSE model will support the following distinction:

### Verification

Question:

> Did we build the system according to its requirements?

Examples:

* requirement checks;
* model tests;
* MIL;
* SIL.

### Validation

Question:

> Does the resulting estimator provide an appropriate solution for the intended problem?

Examples:

* comparison with reference SOC;
* performance evaluation;
* behavior under representative operating conditions.

These concepts shall remain separate throughout the project.

---

# 1.21 Model Configuration Management

The SysML model and associated documentation shall be version controlled alongside the project repository where practical.

Changes to important system definitions shall be reflected in:

* requirements;
* diagrams;
* traceability;
* implementation;
* tests.

A change to a requirement may therefore require review of downstream artifacts.

---

# 1.22 Baseline Configuration

The current Phase 2 baseline is:

| Item                    | Baseline                             |
| ----------------------- | ------------------------------------ |
| System of Interest      | Hybrid Battery SOC Estimation System |
| Primary Output          | Estimated SOC                        |
| Model-Based Method      | EKF                                  |
| AI Methods              | KNN, ANN, ANFIS, Decision Tree       |
| Development Environment | MATLAB / Simulink                    |
| MBSE Language           | SysML                                |
| Verification            | MIL / SIL                            |
| Primary Battery Type    | Li-ion                               |
| Dataset                 | Not yet selected                     |
| Battery Model           | Not yet selected                     |
| Hybrid Architecture     | Not yet selected                     |

---

# 1.23 Items Deliberately Left Open

The following decisions remain open:

* final dataset;
* exact battery chemistry;
* battery equivalent-circuit model;
* number of RC branches;
* temperature dependency;
* exact AI feature vector;
* AI hyperparameters;
* EKF tuning parameters;
* hybrid estimator architecture;
* final performance thresholds.

These decisions shall not be fixed in the MBSE model until sufficient evidence exists.

---

# 1.24 Phase 2 Deliverables

The planned Phase 2 deliverables are:

1. MBSE baseline;
2. stakeholder analysis;
3. system context;
4. formal system requirements;
5. use cases;
6. functional decomposition;
7. logical architecture;
8. system interfaces;
9. behavioral model;
10. state model;
11. requirements traceability;
12. Phase 2 summary.

---

# 1.25 Phase 2 Exit Criteria

Phase 2 will be considered complete when:

* system stakeholders are identified;
* system context is defined;
* system requirements are formalized;
* use cases are established;
* major functions are identified;
* logical architecture is defined;
* major interfaces are identified;
* system behavior is represented;
* relevant operating states are defined;
* requirements are traceable;
* the model is consistent with the Phase 1 baseline.

---

# 1.26 References

### [MBSE-01] Object Management Group

**Title:** Systems Modeling Language (SysML)
**Organization:** Object Management Group

[OMG - Systems Modeling Language](https://www.omg.org/sysml/index.htm)

### [MBSE-02] International Council on Systems Engineering

**Organization:** INCOSE

INCOSE provides systems engineering guidance and references relevant to Model-Based Systems Engineering.

[INCOSE](https://www.incose.org/)

### [MATLAB-01] MathWorks

**Organization:** MathWorks

MATLAB and Simulink provide the primary mathematical modeling and simulation environment for this project.

[MathWorks](https://www.mathworks.com/)

---

# 1.27 Status

| Item                           | Status      |
| ------------------------------ | ----------- |
| MBSE objective                 | Defined     |
| System of interest             | Defined     |
| System boundary                | Preliminary |
| External entities              | Preliminary |
| Requirements modeling approach | Defined     |
| SysML artifacts                | Defined     |
| Functional structure           | Preliminary |
| Logical architecture           | Preliminary |
| Traceability approach          | Defined     |
| Verification relationship      | Defined     |
| Dataset                        | Open        |
| Battery model                  | Open        |
| Hybrid architecture            | Open        |
| Phase 2 exit criteria          | Defined     |
