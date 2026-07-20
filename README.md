# credit-risk-tableauanalysis
# Credit Risk Scoring & Analysis

A Tableau workbook analyzing credit risk using a scored loan applicant dataset, comparing borrower attributes against model-predicted default risk.

## Business Problem

Lenders need to price and approve loans based on default risk, not just gut feel. This project takes a credit risk model's output — predicted probabilities and risk tiers — and builds an interactive workbook so a credit team can explore *which* applicant characteristics drive risk and *where* to set approval cutoffs.

## Modeling Approach

Applicant data was scored using classification models (**Logistic Regression vs. Random Forest**, AUC 0.714) to generate:
- `Credit_Risk_Flag` — binary default indicator
- `Predicted_Probability` — model-estimated risk score
- `Risk_Tier` — segment classification based on that score

## Data

`credit_risk_scored.csv` — applicant-level data including loan purpose, checking/savings balances, months as a customer, months employed, age, gender, marital status, housing status, and job type, joined with the model's risk outputs.

## Workbook Contents

7 worksheets covering risk distribution, applicant segmentation by demographic and financial attributes, and an adjustable probability cutoff parameter (0.2–0.8) for exploring approval threshold trade-offs.

## Tools

Tableau (parameterized analysis, calculated fields), Python/scikit-learn (model training, prior to export)

## Files

- `credit-risk-analysis.twb` — Tableau workbook (open in Tableau Desktop or Tableau Public)
- `Credit_Risk_Data.xlsx` — raw applicant data (425 records) with original credit risk labels, used to train the model
- `credit_risk_scored.csv` — model-scored applicant dataset (predicted probabilities and risk tiers), used by the Tableau workbook
- `/screenshots` — worksheet exports

---
*Academic project, Seattle Pacific University*
