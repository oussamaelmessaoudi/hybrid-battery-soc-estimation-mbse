# Dataset Requirements

**Document:** Dataset Requirements
**Phase:** Phase 1 - Understand the Problem
**Document ID:** PH1-09
**Project:** Hybrid Battery SOC Estimation Using AI Algorithms and EKF under an MBSE Cycle
**Release:** v0.1.0 - Requirement Analysis
**Status:** Draft

---

## 9.1 Purpose

This document defines the requirements that the battery dataset must satisfy to support the development, training, evaluation, and verification of the SOC estimation system.

The dataset is a critical project dependency because its:

* measurement quality;
* SOC reference;
* operating conditions;
* temperature range;
* current profiles;
* battery condition;
* sampling characteristics

will directly affect the validity of the estimator evaluation.

No dataset is selected by this document.

This document defines the **selection criteria** that will be applied during Phase 3.

---

# 9.2 Dataset Role in the Project

The dataset will support several project activities:

```text
                    Battery Dataset
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     Battery Model    AI Training      Estimator
     Identification                    Evaluation
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                    SOC Evaluation
                           │
                           ▼
                    MIL / SIL Testing
```

The same dataset does not necessarily need to be used for every activity.

Different subsets or datasets may be appropriate for:

* parameter identification;
* AI training;
* validation;
* final testing.

---

# 9.3 Dataset Selection Principles

The selected dataset shall be:

1. technically relevant to Li-ion SOC estimation;
2. sufficiently documented;
3. traceable to an identifiable institution, research group, or official source;
4. suitable for academic and engineering use;
5. sufficiently detailed for the intended estimator methods;
6. consistent with the project scope;
7. usable under its stated license or access conditions.

Preference shall be given to official institutional datasets and peer-reviewed research datasets.

Potential sources include:

* NASA
* CALCE
* other university or research laboratory datasets with clear documentation

The final source will be selected after comparison.

---

# 9.4 Required Measurements

The preferred dataset shall contain the following signals.

| ID           | Signal           |  Required | Purpose                          |
| ------------ | ---------------- | --------: | -------------------------------- |
| DATA-REQ-001 | Battery current  |       Yes | Coulomb counting, EKF, AI        |
| DATA-REQ-002 | Battery voltage  |       Yes | EKF, AI, battery model           |
| DATA-REQ-003 | Temperature      | Preferred | AI, model analysis               |
| DATA-REQ-004 | Time / timestamp |       Yes | Integration and dynamic modeling |
| DATA-REQ-005 | SOC reference    | Preferred | Estimator evaluation             |

Temperature is marked as preferred rather than absolutely mandatory because some datasets may provide high-quality voltage and current measurements without temperature.

However, a dataset without temperature may limit the project's ability to study temperature effects.

---

# 9.5 Current Measurement Requirements

Current data shall be sufficiently detailed to represent the battery's charge and discharge behavior.

The dataset should provide:

* current magnitude;
* current direction or an identifiable sign convention;
* timestamps;
* sufficient sampling frequency;
* charge and discharge events where applicable.

The project shall document the current sign convention before using the data.

For example:

```text
Convention A:
I > 0  → discharge

Convention B:
I > 0  → charge
```

No assumption about the sign convention shall be made without checking the dataset documentation.

---

# 9.6 Voltage Measurement Requirements

The dataset should provide battery terminal voltage measurements.

The voltage data should be:

* time-aligned with current measurements;
* sufficiently sampled;
* documented in terms of units;
* representative of the battery operating conditions;
* free from unexplained discontinuities where possible.

Voltage is particularly important for:

* battery model identification;
* EKF measurement updates;
* AI feature generation;
* OCV-SOC analysis.

---

# 9.7 Temperature Requirements

The preferred dataset should include temperature measurements.

Temperature data should ideally include:

* temperature value;
* unit;
* timestamp;
* measurement location or sensor description when available.

The project should identify whether temperature represents:

* cell temperature;
* surface temperature;
* ambient temperature;
* another measurement location.

These should not be treated as equivalent without justification.

---

# 9.8 Time and Sampling Requirements

The dataset shall provide enough temporal information to reconstruct the measurement sequence.

At minimum, one of the following must be available:

* timestamps;
* fixed sampling interval;
* documented sampling frequency.

For dynamic battery modeling, irregular sampling must be identified and handled explicitly.

The dataset analysis shall determine:

[
\Delta t_k=t_k-t_{k-1}
]

If:

[
\Delta t_k \neq constant
]

then the estimator and preprocessing workflow must account for variable sampling intervals where required.

---

# 9.9 SOC Reference Requirements

The dataset should provide a documented SOC reference or sufficient information to construct one.

The project shall document:

* how the reference SOC was generated;
* initial SOC conditions;
* capacity assumptions;
* integration method if applicable;
* any corrections or calibration procedures;
* reference uncertainty if available.

A dataset shall not be treated as providing a trustworthy SOC reference simply because a column is labeled "SOC."

The provenance of the reference must be investigated.

---

# 9.10 Capacity Information

The dataset should provide information about battery capacity.

Possible information includes:

* nominal capacity;
* measured capacity;
* discharge capacity;
* capacity at different cycles;
* capacity degradation.

Capacity information is particularly important for:

* Coulomb counting;
* battery model parameterization;
* aging analysis;
* SOC interpretation.

If only nominal capacity is available, this limitation shall be documented.

---

# 9.11 Battery Identification Requirements

The dataset shall provide enough information to identify the tested battery or cell.

Preferably, the documentation should include:

* battery chemistry;
* cell type;
* nominal capacity;
* nominal voltage;
* manufacturer or research identification;
* test configuration;
* number of cells;
* series/parallel configuration where applicable.

If some information is unavailable, the limitation must be recorded.

---

# 9.12 Operating Condition Requirements

The dataset should cover a meaningful range of operating conditions.

Relevant variables include:

* SOC;
* current;
* voltage;
* temperature;
* charge/discharge state;
* cycle number;
* battery age.

The project shall document the actual coverage instead of assuming full operating-range coverage.

---

# 9.13 SOC Coverage

The dataset should cover a broad SOC range.

Ideally:

[
SOC_{min}\approx0%
]

and:

[
SOC_{max}\approx100%
]

However, complete 0-100% coverage is not mandatory if the dataset otherwise provides strong technical value.

If the available data cover only a limited SOC range, all estimator performance claims shall be restricted to that range.

---

# 9.14 Current Profile Diversity

The dataset should contain sufficiently varied current profiles to avoid training an estimator only for a single operating pattern.

Potential profiles include:

* constant-current discharge;
* pulse-current operation;
* dynamic current profiles;
* charge/discharge cycles;
* drive-cycle-related profiles where available.

For AI estimators, diverse current behavior is particularly important because the model learns from the distribution of training data.

---

# 9.15 Temperature Coverage

The preferred dataset should include more than one temperature condition.

The project shall document:

[
T_{min}
]

and:

[
T_{max}
]

as well as the individual temperature conditions represented in the dataset.

If only one temperature is available, conclusions about temperature robustness shall not be made.

---

# 9.16 Aging and Cycle Information

The dataset should contain battery cycle information where possible.

Useful information includes:

* cycle number;
* test date;
* capacity evolution;
* degradation indicators;
* charge/discharge history.

Aging information is useful for determining whether an estimator is being tested under a single battery condition or across changing battery conditions.

---

# 9.17 Data Quality Requirements

Before model development, the dataset shall undergo a quality assessment.

The assessment shall consider:

### Missing values

Identify missing or invalid measurements.

### Duplicate samples

Identify repeated timestamps or duplicate records.

### Outliers

Identify values outside physically reasonable ranges or inconsistent with the dataset documentation.

### Signal synchronization

Verify that voltage, current, temperature, and time correspond to the same measurement events.

### Unit consistency

Verify units and convert them where necessary.

### Sampling consistency

Determine whether the sampling interval is fixed or variable.

---

# 9.18 Data Integrity Checks

The project shall include basic physical consistency checks.

Examples include:

### Voltage

Check whether measured voltage lies within a physically plausible range for the selected battery.

### Current

Check for impossible values, unexpected sign changes, or unexplained discontinuities.

### Temperature

Check whether temperature values are physically plausible for the test environment.

### Time

Check that timestamps are monotonically increasing.

The checks must be adapted to the actual battery and dataset.

No fixed physical thresholds should be invented before the battery characteristics are known.

---

# 9.19 Data Leakage Prevention

Data leakage is a major concern for the AI estimators.

Information from the final test set shall not be used to train the model.

The project shall maintain separation between:

```text
Training Data
      │
      ▼
Model Development
      │
      ▼
Validation Data
      │
      ▼
Model Selection / Tuning
      │
      ▼
Final Model
      │
      ▼
Independent Test Data
      │
      ▼
Final Performance
```

Reference SOC may be used as the training target for supervised AI models, but it must not be used as an estimator input unless explicitly justified by a separate architecture.

---

# 9.20 Dataset Partitioning

The preferred partition structure is:

| Dataset Portion | Primary Use                    |
| --------------- | ------------------------------ |
| Training        | AI model fitting               |
| Validation      | Hyperparameter/model selection |
| Test            | Final performance evaluation   |

The exact percentages shall not be fixed until the dataset structure is understood.

For time-series battery data, random row-level splitting may introduce leakage because neighboring samples can be highly correlated.

Where appropriate, partitioning should be performed by:

* cycle;
* experiment;
* battery;
* operating profile;
* time segment.

The chosen strategy shall be documented.

---

# 9.21 Cross-Battery Generalization

If multiple batteries or cells are available, the project should consider a test configuration in which the test battery is not included in training.

For example:

```text
Battery A ─┐
Battery B ─┼──► Training
Battery C ─┘

Battery D ─────► Independent Test
```

This can provide stronger evidence of generalization than randomly splitting samples from the same battery.

However, this requirement depends on the selected dataset.

---

# 9.22 AI Feature Requirements

The initial candidate AI feature vector is:

[
X=
[V,I,T]
]

Possible additional features include:

* previous voltage;
* previous current;
* voltage difference;
* current difference;
* moving averages;
* time-dependent features.

Additional features shall only be introduced if they have an engineering or statistical justification.

The project shall document the final feature set before final AI evaluation.

---

# 9.23 EKF Data Requirements

The EKF requires measurements that correspond to its model.

At minimum, the selected battery data should support:

* current input;
* terminal voltage measurement;
* time information.

Temperature is required if the selected battery model explicitly includes temperature dependence.

The dataset must therefore be compatible with the selected model structure.

---

# 9.24 Battery Model Identification Requirements

The dataset should contain sufficient information to identify the parameters of the selected battery model.

Depending on the model, this may include:

* OCV-SOC relationship;
* internal resistance;
* RC parameters;
* transient response;
* temperature-dependent parameters.

The exact identification requirements will be defined during Phase 4.

---

# 9.25 Dataset Documentation Requirements

The selected dataset shall have traceable documentation.

The project shall record:

* dataset name;
* institution;
* authors or responsible organization;
* publication or release date where available;
* source URL;
* DOI where available;
* license or usage conditions;
* battery characteristics;
* test methodology;
* measurement definitions;
* reference SOC methodology.

The dataset shall receive a project reference ID.

Example:

**[DATA-01] NASA Battery Dataset**

The exact ID will be assigned after selection.

---

# 9.26 Dataset Selection Matrix

During Phase 3, candidate datasets will be compared using a structured matrix.

| Criterion                 | Weight | Candidate A | Candidate B | Candidate C |
| ------------------------- | -----: | ----------: | ----------: | ----------: |
| Voltage available         |    TBD |         TBD |         TBD |         TBD |
| Current available         |    TBD |         TBD |         TBD |         TBD |
| Temperature available     |    TBD |         TBD |         TBD |         TBD |
| SOC reference             |    TBD |         TBD |         TBD |         TBD |
| Sampling information      |    TBD |         TBD |         TBD |         TBD |
| SOC coverage              |    TBD |         TBD |         TBD |         TBD |
| Temperature coverage      |    TBD |         TBD |         TBD |         TBD |
| Current-profile diversity |    TBD |         TBD |         TBD |         TBD |
| Aging information         |    TBD |         TBD |         TBD |         TBD |
| Documentation quality     |    TBD |         TBD |         TBD |         TBD |
| Accessibility             |    TBD |         TBD |         TBD |         TBD |
| AI suitability            |    TBD |         TBD |         TBD |         TBD |
| EKF suitability           |    TBD |         TBD |         TBD |         TBD |

No candidate will be selected solely based on one criterion.

---

# 9.27 Minimum Dataset Acceptance Criteria

Before a dataset is formally selected, it should satisfy the following minimum conditions.

| ID           | Criterion              | Minimum Condition                              |
| ------------ | ---------------------- | ---------------------------------------------- |
| DATA-ACC-001 | Voltage                | Available and documented                       |
| DATA-ACC-002 | Current                | Available and documented                       |
| DATA-ACC-003 | Time                   | Available or reconstructable                   |
| DATA-ACC-004 | Battery identification | Sufficiently documented                        |
| DATA-ACC-005 | Reference SOC          | Available or constructible                     |
| DATA-ACC-006 | Data provenance        | Traceable to a reputable source                |
| DATA-ACC-007 | Data usability         | Legally and technically usable                 |
| DATA-ACC-008 | Measurement integrity  | Sufficient for intended analysis               |
| DATA-ACC-009 | Operating range        | Suitable for the project objectives            |
| DATA-ACC-010 | AI suitability         | Sufficient samples for training and evaluation |
| DATA-ACC-011 | EKF suitability        | Supports battery model development             |
| DATA-ACC-012 | Documentation          | Sufficient to interpret measurements           |

Failure to meet one of these criteria does not automatically mean that a dataset must be rejected.

Any exception must be documented and justified.

---

# 9.28 Dataset Requirements Summary

The dataset requirements can be grouped into six categories.

```text id="8q0t8v"
Dataset Requirements
│
├── Measurements
│   ├── Voltage
│   ├── Current
│   ├── Temperature
│   └── Time
│
├── Reference
│   └── SOC
│
├── Battery Information
│   ├── Chemistry
│   ├── Capacity
│   └── Identification
│
├── Operating Conditions
│   ├── SOC range
│   ├── Current profiles
│   ├── Temperature
│   └── Aging
│
├── Data Quality
│   ├── Missing values
│   ├── Outliers
│   ├── Synchronization
│   └── Sampling
│
└── Traceability
    ├── Source
    ├── Documentation
    ├── DOI / URL
    └── Usage conditions
```

---

# 9.29 Preliminary Dataset Requirements

The following requirements are added to the Phase 1 requirements baseline.

| ID           | Requirement                                                                                          | Type           |
| ------------ | ---------------------------------------------------------------------------------------------------- | -------------- |
| DATA-REQ-001 | The selected dataset shall provide battery current measurements.                                     | Dataset        |
| DATA-REQ-002 | The selected dataset shall provide battery voltage measurements.                                     | Dataset        |
| DATA-REQ-003 | The selected dataset shall provide time information or a documented sampling interval.               | Dataset        |
| DATA-REQ-004 | The dataset shall provide sufficient information to determine the SOC reference used for evaluation. | Dataset        |
| DATA-REQ-005 | The dataset shall have traceable provenance.                                                         | Non-functional |
| DATA-REQ-006 | Dataset units and measurement definitions shall be documented before use.                            | Data Integrity |
| DATA-REQ-007 | Dataset quality shall be assessed before estimator training or evaluation.                           | Process        |
| DATA-REQ-008 | Training, validation, and test data shall be separated using a documented procedure.                 | Verification   |
| DATA-REQ-009 | Final test data shall not be used for AI model training or tuning.                                   | Verification   |
| DATA-REQ-010 | The dataset operating range shall be documented before performance claims are made.                  | Performance    |
| DATA-REQ-011 | The selected dataset shall support the intended battery-model identification procedure.              | Technical      |
| DATA-REQ-012 | The selected dataset shall support the intended SOC estimation methods.                              | Technical      |
| DATA-REQ-013 | Temperature information shall be included when required by the selected estimator or battery model.  | Technical      |
| DATA-REQ-014 | Any known limitation in the dataset shall be documented.                                             | Traceability   |

---

# 9.30 Engineering Decisions

### Decision DATA-D-001

Dataset selection will occur after defining explicit technical criteria.

**Rationale:** Selecting a dataset first and adapting the requirements afterward could bias the project toward the available data rather than the intended engineering problem.

### Decision DATA-D-002

Official institutional and research datasets will be preferred.

**Rationale:** Traceability and documentation are important for reproducible engineering work.

### Decision DATA-D-003

Time-series leakage will be considered when splitting battery data.

**Rationale:** Neighboring samples can be strongly correlated, making random row-level splitting potentially misleading.

### Decision DATA-D-004

The final dataset will not be selected solely on the basis of AI training size.

**Rationale:** The dataset must also support battery modeling, EKF estimation, evaluation, and verification.

### Decision DATA-D-005

Temperature is preferred even though it is not an absolute minimum requirement.

**Rationale:** Temperature affects Li-ion battery behavior and can be important for both data-driven and model-based estimation.

---

# 9.31 Phase 3 Dataset Selection Process

The dataset selection process will follow:

```text
Candidate Dataset Identification
             │
             ▼
Source Verification
             │
             ▼
Documentation Review
             │
             ▼
Measurement Availability Check
             │
             ▼
SOC Reference Assessment
             │
             ▼
Operating Range Analysis
             │
             ▼
Data Quality Assessment
             │
             ▼
AI Suitability Assessment
             │
             ▼
EKF / Battery Model Suitability
             │
             ▼
Selection Decision
             │
             ▼
Dataset Baseline
```

The selection decision shall be documented before Phase 3 is closed.

---

# 9.32 References

### [DATA-REF-01] NASA Ames Research Center

NASA maintains publicly available battery aging and prognostics datasets that have been widely used in battery research.

**Organization:** NASA

[NASA Prognostics Center of Excellence Data Repository](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)

The exact NASA dataset to be used, if selected, will be documented during Phase 3.

---

### [DATA-REF-02] Center for Advanced Life Cycle Engineering, University of Maryland

CALCE provides battery research datasets and battery testing information for research applications.

**Organization:** University of Maryland, CALCE

[CALCE Battery Research Group](https://calce.umd.edu/batteries)

The exact CALCE dataset to be used, if selected, will be documented during Phase 3.

---

### [DATA-REF-03] MathWorks

**Title:** Battery State of Charge Estimation Using Deep Learning
**Organization:** MathWorks

Official documentation demonstrating data-driven battery SOC estimation workflows.

[MathWorks - Battery State of Charge Estimation Using Deep Learning](https://www.mathworks.com/help/deeplearning/ug/battery-state-of-charge-estimation-using-deep-learning.html)

---

# 9.33 Status

| Item                              | Status          |
| --------------------------------- | --------------- |
| Required measurements             | Defined         |
| SOC reference requirements        | Defined         |
| Data quality requirements         | Defined         |
| AI dataset requirements           | Defined         |
| EKF dataset requirements          | Defined         |
| Data leakage requirements         | Defined         |
| Dataset acceptance criteria       | Defined         |
| Candidate dataset                 | Not selected    |
| Dataset analysis                  | Pending Phase 3 |
| Dataset reference ID              | Pending         |
| Final train/validation/test split | Pending         |
| Final feature set                 | Pending         |
