# Credit Risk Assessment using Machine Learning

## Table of Contents

- [Brief Summary](#brief-summary)
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Datasets](#datasets)
- [Tools and Technologies](#tools-and-technologies)
- [Methods](#methods)
  - [EDA](#eda)
  - [Data Cleaning](#data-cleaning)
  - [Feature Engineering](#feature-engineering)
  - [Hypothesis Testing](#hypothesis-testing)
  - [Machine Learning Models](#machine-learning-models)
- [Dashboard](#dashboard)
- [Images](#images)
- [Final Recommendations](#final-recommendations)
- [Author and Contact](#author-and-contact)

---

# Brief Summary

This project develops an end-to-end Credit Risk Assessment framework to identify borrowers with a high probability of default. By combining exploratory data analysis, statistical testing, feature engineering, machine learning, threshold optimization, and explainable AI techniques, the solution helps financial institutions make informed lending decisions while minimizing credit losses.

---

# Overview

Credit risk assessment is one of the most critical processes in consumer lending. Incorrect lending decisions can lead to increased default rates, reduced profitability, and higher portfolio risk.

This project focuses on:

- Understanding borrower characteristics and risk profiles.
- Identifying key drivers of loan default.
- Performing statistical validation of risk factors.
- Building predictive machine learning models.
- Optimizing model performance for business deployment.
- Generating explainable predictions using SHAP.

---

# Problem Statement

Financial institutions need reliable methods to determine whether a loan applicant is likely to default before approving a loan. Traditional rule-based approaches often fail to capture complex relationships between borrower demographics, financial conditions, and repayment behavior.

The objective of this project is to:

- Predict loan default probability.
- Identify high-risk borrower segments.
- Improve lending decisions.
- Reduce portfolio losses.
- Support risk-based lending strategies.
- Provide explainable credit risk predictions.

---

# Datasets

## Dataset Overview

- Dataset Shape: **32,581 Rows × 12 Columns**
- Problem Type: **Binary Classification**
- Target Variable: **Loan Status**
- Default Rate: **21.5%**
- Non-Default Rate: **78.5%**
- Dataset Type: Moderately Imbalanced

## Target Variable

| Loan Status | Meaning |
|------------|---------|
| 1 | Customer will default |
| 0 | Customer will not default |

## Dataset Features

| Column Name | Description |
|------------|-------------|
| person_age | Customer age in years |
| person_income | Annual borrower income |
| person_home_ownership | Housing ownership status |
| person_emp_length | Employment duration history |
| loan_intent | Purpose of loan application |
| loan_grade | Assigned loan risk grade |
| loan_amnt | Requested loan amount |
| loan_int_rate | Interest rate charged |
| loan_status | Loan default indicator |
| loan_percent_income | Loan-to-income percentage |
| cb_person_default_on_file | Previous default record |
| cb_person_cred_hist_length | Credit history length |

---

# Tools and Technologies

### Programming & Analysis

- Python
- Jupyter Notebook

### Data Manipulation

- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-Learn
- XGBoost

### Model Explainability

- SHAP

---

# Methods

## EDA

### Key Business Insights

- Low-income borrowers exhibited a default rate of **31.6%**.
- Short-term employed borrowers showed a default rate of **23.8%**.
- Debt Consolidation loans recorded a default rate of **28.3%**.
- Grade G loans exhibited an extremely high default rate of **98.4%**.
- Default risk increased significantly among financially constrained borrowers.
- Loan Grade emerged as one of the strongest indicators of borrower risk.

---

## Data Cleaning

### Missing Value Treatment

- Identified missing values in the loan interest rate column.
- Replaced missing interest rate values using mean imputation.
- Validated dataset completeness after imputation.

### Outlier Treatment

- Removed borrowers with age greater than 80 years.
- Removed records with employment length greater than 60 years.
- Applied IQR-based capping on Loan Percent Income.
- Reduced the influence of extreme observations while preserving data integrity.

---

## Feature Engineering

### Income Bracket Creation

Income was categorized into:

- Low Income
- Middle Income
- High Income

### Employment Bracket Creation

Employment duration was categorized into:

- Short-Term
- Mid-Term
- Long-Term

### Interest Rate Bracket Creation

Interest rates were categorized into:

- Low Interest
- Medium Interest
- High Interest

### Benefits

- Improved interpretability.
- Enhanced pattern discovery.
- Supported business-focused analysis.
- Enabled meaningful segmentation.

---

## Hypothesis Testing

### T-Test Results

#### Income vs Loan Status

- p-value = 3.89878772e-190
- Significant difference exists between average income of defaulters and non-defaulters.

#### Loan Amount vs Loan Status

- p-value = 3.10181637e-89
- Significant difference exists between average loan amount of defaulters and non-defaulters.

#### Age vs Loan Status

- p-value = 9.89887544e-05
- Significant difference exists between average age of defaulters and non-defaulters.

### Chi-Square Test Results

#### Employment Bracket vs Loan Status

- Chi-Square = 168.030
- p-value < 0.05
- Cramer's V = 0.073
- Loan status differs significantly across employment brackets.

#### Income Bracket vs Loan Status

- Chi-Square = 1406.620
- p-value < 0.05
- Cramer's V = 0.211
- Loan status differs significantly across income brackets.

#### Home Ownership vs Loan Status

- Chi-Square = 1814.640
- p-value < 0.05
- Cramer's V = 0.239
- Loan status differs significantly by home ownership.

#### Loan Grade vs Loan Status

- Chi-Square = 5570.410
- p-value < 0.05
- Cramer's V = 0.419
- Loan grade strongly influences default behaviour.

#### Previous Default History vs Loan Status

- Chi-Square = 1037.503
- p-value < 0.05
- Cramer's V = 0.181
- Historical defaults significantly influence future repayment behaviour.

---

## Machine Learning Models

### Data Preprocessing

- Missing value handling using Simple Imputer.
- Feature scaling using Standard Scaler.
- Categorical encoding using One-Hot Encoder.
- End-to-end preprocessing pipeline implementation.

### Models Evaluated

- Logistic Regression
- Support Vector Classifier (SVC)
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Decision Tree
- Random Forest
- XGBoost

### Model Optimization

Hyperparameter tuning performed for:

- Decision Tree
- Random Forest
- XGBoost

### Threshold Optimization

- Precision-Recall threshold tuning performed.
- Business-focused threshold selection implemented.
- Improved balance between precision and recall.

### Final Model Performance

- F1 Score: **84%**
- PR-AUC Score: **0.91**

### SHAP Analysis

Top features influencing default prediction:

1. Loan Grade
2. Loan Percent Income
3. Person Income
4. Loan Intent
5. Home Ownership

### Business Interpretation

- Higher-risk loan grades significantly increase default probability.
- Borrowers with larger loan-to-income ratios exhibit elevated risk.
- Lower-income customers demonstrate higher default tendencies.
- Loan purpose influences repayment behaviour.
- Housing ownership provides important insight into financial stability.

---

# Dashboard

## Credit Risk Dashboard

![Dashboard Page 1](dashboard_image/dasboard.png)

### Dashboard Objective

The Credit Risk Dashboard provides a comprehensive view of borrower behaviour, portfolio performance, and default risk patterns. It helps financial institutions identify high-risk customer segments and make data-driven lending decisions.

---

## KPI Cards

| KPI | Value |
|------|------|
| Total Applications | 32K |
| Total Loan Amount | $306M |
| Default Rate | 21.5% |
| Average Interest Rate | 11.04% |
| Average Income | $66K |

### Insights

- Over 32,000 loan applications were analyzed.
- The institution issued loans worth approximately $306 million.
- Roughly one in every five borrowers defaults.
- Average borrower income is around $66K.
- Portfolio-wide average interest rate is 11.04%.

---

## Dashboard Filters

Interactive filters included:

- Loan Intent
- Home Ownership
- Loan Grade
- Income Bracket
- Interest Category

These filters enable segment-level risk analysis.

---

## Default vs Non-Default Distribution

### Visual Type

- Donut Chart

### Insights

- 78.5% of borrowers successfully repay loans.
- 21.5% of borrowers default.
- The dataset is moderately imbalanced.

### Business Value

- Provides a quick overview of portfolio risk.
- Enables monitoring of overall credit performance.

---

## Average Loan Amount and Default Rate by Income Bracket

### Visual Type

- Column Chart + Line Chart

### Insights

| Income Group | Avg Loan Amount | Default Rate |
|-------------|----------------|--------------|
| High | $12.72K | 11.76% |
| Middle | $11.48K | 14.11% |
| Low | $7.19K | 31.63% |

### Key Findings

- Default risk increases as income decreases.
- Low-income borrowers are the highest-risk segment.
- High-income borrowers maintain lower default rates despite larger loans.

---

## Applications by Loan Intent and Default Status

### Visual Type

- Stacked Horizontal Bar Chart

### Insights

- Education loans account for the largest application volume.
- Medical loans contribute significantly to defaults.
- Debt Consolidation loans show elevated risk.
- Venture and Personal loans represent major exposure categories.

---

## Default Rate by Previous Default History

### Visual Type

- Column Chart

### Insights

| Previous Default History | Default Rate |
|-------------------------|-------------|
| Yes | 37.6% |
| No | 18.1% |

### Key Findings

- Borrowers with previous defaults are more than twice as likely to default again.
- Historical repayment behaviour is a strong predictor of future credit risk.

---

## Default Rate by Loan Grade

### Visual Type

- Dual Axis Chart

### Insights

| Loan Grade | Default Rate |
|-----------|-------------|
| A | 9.6% |
| B | 15.9% |
| C | 20.3% |
| D | 58.8% |
| E | 64.2% |
| F | 70.3% |
| G | 98.4% |

### Key Findings

- Default risk increases consistently from Grade A to Grade G.
- Grade G loans are extremely high-risk.
- Grades D-G require stricter risk management policies.

---

## Overall Dashboard Insights

- Loan Grade is the strongest predictor of default risk.
- Previous default history significantly impacts future defaults.
- Low-income borrowers demonstrate the highest default rates.
- Debt Consolidation and Medical loans require closer monitoring.
- Portfolio risk is concentrated in lower credit grades.


# Final Recommendations

- Implement stricter approval criteria for Grade D–G borrowers.
- Introduce risk-based pricing for high-risk applicants.
- Increase scrutiny of low-income borrower applications.
- Closely monitor Debt Consolidation and Medical loan categories.

---

# Author and Contact

## Aadish Sharma

- Phone: 7973483795
- Email: aadishsharma3@gmail.com
- LinkedIn: https://www.linkedin.com/in/aadish13
