# AVR Survival Analysis — Clinical Data Preprocessing & NLP

## 1. Project Overview

The objective of this project is to develop a machine learning
pipeline capable of predicting the survival and failure probability
of implanted aortic valves using Survival Analysis (Time-to-Event).

The current development phase focuses on clinical data exploration,
preprocessing and feature extraction from structured and unstructured
medical records using Natural Language Processing (NLP).

## 2. Available Datasets

### rich_patient_dataset.json

A nested JSON dataset containing patient-level clinical information.

- 115 unique patients
- 212 clinical notes
- 18 patients with positive failure labels
- 97 patients with negative failure labels
- Laboratory results
- Medication history
- Clinical and operative reports

### multimodal_patient_year.csv

A longitudinal dataset containing structured clinical information
aggregated at the patient-year level.

- 117 unique patients
- 226 records
- 82 columns
- Laboratory measurements
- Medication features
- Clinical note indicators
- Temporal information
- Valve failure labels

Both datasets share 115 patients and are used as complementary
sources of clinical information.

## 3. Project Structure

- `data/`
  - `rich_patient_dataset.json`
  - `multimodal_patient_year.csv`
- `analysis.ipynb`
- `main.py`
- `requirements.txt`
- `README.md`

### analysis.ipynb

The Jupyter Notebook serves as the experimental development
environment for:

- Data exploration
- Data quality assessment
- Text preprocessing
- NLP feature extraction
- Regex development and testing
- Feature validation
- Exploratory Data Analysis (EDA)
- Visualization and experimentation

### main.py

The main Python file will serve as the automated data processing
pipeline.

Once individual functions and processing steps have been tested
and validated in the Jupyter Notebook, they will be transferred
to main.py to ensure reproducibility, modularity and automation.

## 4. Development Progress

### Step 01 — Data Loading [Completed]

- Implemented JSON loading function.
- Validated the nested dictionary structure.
- Inspected patient identifiers and available records.

### Step 02 — Dataset Structure Exploration [Completed]

- Explored patient-level information.
- Inspected the Timeline object.
- Identified Clinical Notes, Labs and Medications.
- Implemented a reusable patient inspection function.

### Step 03 — Clinical Notes Extraction [Completed]

- Extracted clinical notes from the nested JSON dataset.
- Converted unstructured records into a pandas DataFrame.
- Performed initial data quality assessment.
- Analyzed missing values and duplicate records.
- Investigated clinical note types and text lengths.

#### Initial Findings

| Metric | Value |
|---|---:|
| Unique patients | 115 |
| Clinical notes | 212 |
| Duplicate records | 0 |
| Missing values in extracted columns | 0 |
| Empty clinical notes | 0 |
| Average notes per patient | 1.84 |
| Average text length | 5,791 characters |

#### Clinical Notes Distribution

| Note Type | Count |
|---|---:|
| Operative Report | 110 |
| Progress Notes | 82 |
| Procedures | 15 |
| Discharge Summary | 5 |

### Step 04 — Text Preprocessing [In Progress]

Development of a reusable text normalization pipeline.

- Lowercase conversion.
- Whitespace normalization.
- Removal of redundant line breaks.
- Preservation of numerical measurements and clinical units.
- Preservation of medical negations.
- Preprocessing validation.
- Temporal classification of clinical records.

#### Temporal Distribution

| Period | Clinical Notes |
|---|---:|
| Before implantation year | 6 |
| During implantation year | 169 |
| After implantation year | 37 |

Temporal classification is necessary to identify potential
sources of data leakage.

### Step 05 — Rule-Based NLP Feature Extraction [In Progress]

Development of a rule-based NLP approach using Regular
Expressions (Regex) to extract structured clinical features.

Target features include:

- Age
- Sex
- Body Mass Index (BMI)
- Diabetes
- Hypertension
- Chronic kidney disease
- Smoking history
- Valve type
- Valve size
- Valve manufacturer
- Valve model
- Surgical procedure (SAVR/TAVR)

Initial BMI extraction rules have been implemented.
Further validation and refinement are required.

## 5. Development Workflow

The project follows an iterative development approach.

1. Explore and understand the available clinical data.
2. Develop individual functions in the Jupyter Notebook.
3. Test and validate extraction results.
4. Evaluate feature coverage and accuracy.
5. Refactor validated functions into reusable components.
6. Transfer validated code into main.py.
7. Execute the complete automated pipeline.
8. Generate a structured patient-level dataset.

## 6. Planned Pipeline

Raw Clinical Data
    → Data Loading
    → Data Validation
    → Clinical Notes Extraction
    → Text Preprocessing
    → NLP Feature Extraction
    → Temporal Filtering
    → Patient-Level Aggregation
    → Structured Dataset
    → Synthetic Data Generation
    → Survival Analysis

## 7. Technologies

| Technology | Purpose |
|---|---|
| Python | Core development |
| Jupyter Notebook | Experimentation and analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Regex | Clinical feature extraction |
| Faker | Synthetic data generation |
| SciPy | Statistical distributions |
| Matplotlib | Data visualization |
| Seaborn | Exploratory Data Analysis |
| Lifelines | Survival Analysis |
| Scikit-survival | Survival machine learning |

## 8. Current Limitations

- Limited number of available patients.
- Limited number of positive failure labels.
- Incomplete longitudinal clinical information.
- Limited availability of laboratory and medication records.
- Anonymized clinical information.
- Missing confirmed valve failure dates.
- Missing confirmed last follow-up dates.
- Unverified clinical definition of Valve_Failure.
- Potential data leakage from postoperative clinical notes.

Synthetic data will be used for development and experimentation.
Clinical model validation will require independent real-world data.

## 9. Future Development

- [x] Dataset loading and exploration
- [x] Clinical notes extraction
- [x] Initial data quality assessment
- [ ] Complete text preprocessing validation
- [ ] Complete NLP feature extraction
- [ ] Validate extracted clinical features
- [ ] Integrate both available datasets
- [ ] Create patient-level structured dataset
- [ ] Implement automated processing pipeline
- [ ] Perform Exploratory Data Analysis
- [ ] Generate synthetic patients using Faker
- [ ] Define and validate survival endpoints
- [ ] Implement Kaplan-Meier estimation
- [ ] Implement Cox Proportional Hazards model
- [ ] Implement Random Survival Forest
- [ ] Evaluate model performance
- [ ] Generate individualized survival curves

## 10. Final Objective

The final objective is to generate individualized survival
probability curves for patients undergoing aortic valve
replacement based on their clinical characteristics and
implanted valve specifications.

Future research may also explore the comparison of candidate
valve types for the same patient profile, subject to appropriate
clinical and statistical validation.

## Data Privacy

Clinical datasets must remain confidential and should not be
committed to public repositories. Raw data and generated
patient-level outputs should be excluded through .gitignore.