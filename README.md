# Predicting 30-day hospital readmissions

**Capstone Assignment 20.1 · Initial report and exploratory data analysis**

Can information available by discharge help identify hospital encounters followed by another admission in under 30 days? This report explores historical inpatient encounters involving diabetes and tests a simple logistic regression baseline. [Open the completed notebook](capstone_20_1_readmissions.ipynb) · [Read the original proposal](problem_statement.md).

## Initial findings

- **11.16% of encounters had a recorded early return.** The dataset contains 101,766 encounters from 71,518 patients. The median hospital stay was four days.
- **Prior inpatient use showed a clear pattern.** The recorded return rate rose from 8.44% among encounters with zero inpatient visits in the previous year to 25.66% among those with three or more. These rates describe groups of encounters and do not establish why individual patients returned.
- **Accuracy alone hid most early returns.** On 20,153 encounters from patients held out of training, logistic regression reached 89.32% accuracy at its default cutoff. It flagged 41 encounters and caught 20 of 2,151 early returns. Precision was 48.78%, recall was 0.93%, and ROC-AUC was 0.626. Always predicting no early return gave 89.33% accuracy.
- **A larger review list increased coverage.** At an illustrative budget of 2,015 encounters, the model's list included 442 early returns, compared with about 215 expected on a random list of the same size. Follow-up teams would still miss about four of every five early returns at that budget.

## Scope and next steps

The records cover 1999–2008 and include repeated encounters and discharges coded as expired. Each patient stays entirely in one split. The historical outcome does not distinguish planned or preventable readmissions, and the analysis cannot determine whether follow-up would have prevented a return. For Module 24, define the population eligible for follow-up, compare decision tree and random forest models with logistic regression, and evaluate precision and recall at a review budget chosen using training data.

## Run the notebook

Open the notebook from this folder in Jupyter. Select **Restart Kernel and Run All Cells** using a Python 3 environment with pandas, NumPy, Matplotlib, seaborn, and scikit-learn. The notebook reads the included ZIP directly and displays the tables and plots inline. [Dataset archive](data/diabetes_hospitals.zip).

## Data credit

John Clore, Krzysztof Cios, Jon DeShazo, and Beata Strack (2014). *Diabetes 130-US Hospitals for Years 1999–2008*. UCI dataset 296, DOI 10.24432/C5230J. The original archive includes the encounter CSV and the discharge, admission, and referral code mappings. It is distributed here unmodified under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
