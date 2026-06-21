# Healthcare Readmission Analytics & Prediction

## Project Overview

This project analyzes hospital readmissions among diabetes patients using the UCI Diabetes 130-US Hospitals dataset. The objective is to identify factors associated with 30-day readmissions and build predictive models that can help healthcare organizations identify high-risk patients before discharge.

The project demonstrates a complete healthcare analytics workflow including:

* Data acquisition and cleaning
* Exploratory data analysis
* Statistical hypothesis testing
* Feature engineering
* Predictive modeling
* Business impact analysis
* Executive reporting
* Dashboard creation

---

## Dataset

**Source:** UCI Machine Learning Repository

**Dataset:** Diabetes 130-US Hospitals (1999–2008)

### Dataset Characteristics

* 101,766 hospital encounters
* 50+ healthcare variables
* 10 years of admission records
* Demographic, diagnostic, medication, and utilization information
* Readmission outcome tracking

### Target Variable

30-day hospital readmission

* 1 = Readmitted within 30 days
* 0 = Not readmitted within 30 days

---

## Project Structure

```text
HEALTHCARE_ANALYSIS/
│
├── data/
│   ├── raw/
│   │   └── diabetic_data.csv
│   │
│   └── cleaned/
│       └── diabetic_data_cleaned.csv
│
├── data_viz/
│   ├── 01_target_distribution.png
│   ├── 02_numeric_distributions.png
│   ├── 03_categorical_distributions.png
│   ├── 04_numeric_vs_readmission.png
│   ├── 05_categorical_vs_readmission.png
│   ├── 06_correlation_matrix.png
│   ├── 07_model_comparison.png
│   ├── 07_statistical_significance.png
│   ├── 08_confusion_matrices.png
│   ├── 08_statistical_boxplots.png
│   ├── 09_feature_importance.png
│   ├── 10_probability_distribution.png
│   ├── 11_risk_stratification.png
│   └── 12_FINAL_DASHBOARD.png
│
├── reports/
│   ├── EXECUTIVE_SUMMARY.txt
│   └── STATISTICAL_ANALYSIS_REPORT.txt
│
└── Healthcare_Analysis_main_notebook.ipynb
```

---

## Methodology

### 1. Data Quality Assessment

* Duplicate record analysis
* Missing value assessment
* Placeholder value detection
* Data type validation
* Target distribution analysis

### 2. Data Cleaning

* Replaced placeholder values with NaN
* Removed low-quality columns
* Handled missing values
* Created binary readmission target
* Created diagnosis categories
* Converted age ranges to numeric values

### 3. Exploratory Data Analysis

Performed:

* Univariate analysis
* Bivariate analysis
* Correlation analysis
* Readmission pattern analysis
* Demographic profiling

### 4. Statistical Validation

Hypothesis testing was conducted to validate EDA findings.

#### Independent T-Tests

* Age vs Readmission
* Length of Stay vs Readmission
* Medication Count vs Readmission

#### Chi-Square Tests

* Diagnosis Category vs Readmission
* Gender vs Readmission

### 5. Machine Learning Models

#### Logistic Regression

Used as an interpretable baseline model.

#### Random Forest

Used to capture non-linear relationships and identify important predictors.

Evaluation Metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

### 6. Business Impact Analysis

The project includes:

* Risk stratification
* Cost-benefit analysis
* Intervention targeting framework
* Operational recommendations

---

## Key Findings

### Patient Population

* Majority of patients were older adults
* Significant proportion of admissions involved chronic conditions

### Readmission Drivers

Statistical analysis identified significant relationships between readmission and:

* Prior healthcare utilization
* Length of stay
* Medication burden
* Diagnosis category

### Predictive Modeling

Two models were developed and compared:

* Logistic Regression
* Random Forest

The best-performing model was selected using ROC-AUC performance.

### Risk Stratification

Patients were classified into:

* Low Risk
* Medium Risk
* High Risk
* Very High Risk

This framework can support targeted discharge planning and follow-up care.

---

## Dashboard

The final dashboard includes:

* Readmission overview
* Statistical significance analysis
* Diagnosis risk analysis
* Model performance comparison
* Confusion matrix
* ROC curve
* Feature importance
* Risk stratification

Output:

```text
data_viz/12_FINAL_DASHBOARD.png
```

---

## Reports Generated

### Executive Summary

```text
reports/EXECUTIVE_SUMMARY.txt
```

Provides stakeholder-focused findings and recommendations.

### Statistical Analysis Report

```text
reports/STATISTICAL_ANALYSIS_REPORT.txt
```

Contains detailed hypothesis testing results.

---

## Technologies Used

### Programming

* Python

### Data Analysis

* Pandas
* NumPy

### Visualization

* Matplotlib
* Seaborn

### Statistics

* SciPy

### Machine Learning

* Scikit-Learn

---

## Business Recommendations

* Implement discharge risk scoring
* Prioritize high-risk patients for follow-up
* Strengthen transitional care programs
* Improve medication reconciliation procedures
* Use predictive analytics to allocate resources efficiently

---

## Disclaimer

This project is intended for educational and analytical purposes only.

The predictive models and business impact calculations should not be used directly in clinical decision-making without external validation and regulatory review.
