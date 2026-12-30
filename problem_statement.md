# Capstone Project: Predicting 30-Day Hospital Readmissions

## 1. Problem Statement

Our capstone project will investigate whether machine learning can predict which patients are at higher risk of hospital readmission within 30 days of discharge using information available at discharge. The goal is to help healthcare providers identify patients who may benefit from additional follow-up and care coordination.

## 2. Data Needed

We would use historical hospital records, electronic health records (EHRs), or Medicare or Accountable Care Organization (ACO) claims data, depending on availability. Relevant variables would include:

- **Patient demographics:** Age and sex.
- **Medical history:** Diagnoses and chronic conditions, such as heart failure, diabetes, chronic obstructive pulmonary disease (COPD), and chronic kidney disease.
- **Healthcare utilization:** Previous hospitalizations, emergency department visits, and outpatient visits.
- **Hospitalization details:** Admission diagnosis, length of stay, and discharge disposition.
- **Medications:** Number of medications and medication changes during hospitalization.
- **Readmission outcome:** Whether the patient was readmitted within 30 days of discharge, which would serve as the target variable.

We could explore the UCI Diabetes 130-US Hospitals dataset as a potential starting point. The final population and predictors would depend on the dataset’s available information.

## 3. Proposed Machine Learning Techniques

1. **Logistic Regression:** Estimate the probability of 30-day readmission and examine how patient characteristics relate to readmission risk.
2. **K-Nearest Neighbors (KNN):** Predict readmission risk based on outcomes among patients with similar characteristics.
3. **Decision Tree Classification:** Predict readmission using decision rules and explore combinations of patient characteristics associated with higher risk.
