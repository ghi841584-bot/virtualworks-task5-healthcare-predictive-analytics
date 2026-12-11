# VirtualWorks Task 5: Healthcare Predictive Analytics

> **Disclaimer:** This is a **learning project, not a medical tool**. Do not use this code or model for clinical diagnosis, screening, or medical decision-making.

## Overview
This repository contains the predictive analytics workflow for **VirtualWorks Task 5 (Healthcare Predictive Analytics)** using the `diabetes_screening.csv` dataset (1,000 synthetic patient screening records with features such as age, BMI, glucose, blood pressure, and a binary diabetes outcome).

## Repository Contents
- `Task5_Healthcare_Predictive_Analytics.ipynb` — End-to-end Python notebook covering exploratory data analysis, data cleaning, train/test splitting, baseline vs. machine learning modeling, evaluation, and plain-language interpretation.
- `README.md` — Project documentation and summary.

## Workflow Summary
1. **Data Exploration & Cleaning:** Inspect `diabetes_screening.csv` for missing values and physiologically impossible zero values (e.g., `glucose == 0`, `blood_pressure == 0`, `bmi == 0`), replace impossible zeros with `NaN`, and impute them using training-set medians to prevent data leakage.
2. **Train/Test Split:** Split the dataset into **80% training** and **20% unseen test** sets using stratification (`random_state=42`).
3. **Baseline vs. Predictive Model:**
   - **Simple Baseline:** Majority-class classifier (`DummyClassifier(strategy="most_frequent")`).
   - **Predictive Model:** `LogisticRegression` (with feature scaling) and `DecisionTreeClassifier` in `scikit-learn`.
4. **Evaluation on Unseen Test Data:** Compare Accuracy, Recall, and Confusion Matrix side by side between the baseline and the predictive model.
5. **Plain-Language Interpretation & Fairness/Error Analysis:** Explain what the metrics mean for screening (especially why **recall** matters for catching positive cases) and discuss how the model could be wrong or unfair (e.g., synthetic data bias, missing social/clinical context, or threshold/class-imbalance errors).
