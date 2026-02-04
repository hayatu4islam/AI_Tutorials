## DISCO Model External Validation — Tutorial
This tutorial explains how to use and extend the DISCO model external validation tool — an R script that evaluates predictive performance of the DISCO machine learning model for post-stroke outcomes — using your own dataset.

## 📌 Overview
The DISCO model is a predictive model developed to estimate the risk of:
* Stroke recurrence
* Mortality
* Disability (modified Rankin Scale)

after an acute ischemic stroke. External validation — testing this model on new, independent patient data — is essential to assess its generalizability and real-world utility.

This repository supplies:

✔ An R script (external_validation.R) that reads patient data, runs the validation, and outputs performance metrics. </br>
✔ A sample dataset (example_patient_data.xlsx) with simulated patient records.</br>
✔ Documentation and field descriptions.</br>

## 📋 Prerequisites
Ensure the following are installed on your system:

✔ R (version ≥ 4.x)
✔ R packages:

```
install.packages(c("xgboost", "Matrix", "caret", "readxl", "pROC"))

```

