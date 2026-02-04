## DISCO Model External Validation — Tutorial
**AI-powered delta-NIHSS model for predicting recurrence, disability, and mortality after acute ischaemic stroke**
This tutorial explains how to use and extend the DISCO model external validation tool — an R script that evaluates predictive performance of the DISCO machine learning model for post-stroke outcomes — using your own dataset.

## 📌 Overview
The DISCO model is a predictive model developed to estimate the risk of:
* Stroke recurrence
* Mortality
* Disability (modified Rankin Scale)

after an acute ischemic stroke. External validation — testing this model on new, independent patient data — is essential to assess its generalizability and real-world utility.

This tutorial explains:
1. The clinical motivation behind the DISCO model
2. The model formulation and predictors from the paper
3. The external validation protocol implemented in this repository
4. How to run the code, reproduce figures, and interpret results

This repository supplies:

✔ An R script (external_validation.R) that reads patient data, runs the validation, and outputs performance metrics. </br>
✔ A sample dataset (example_patient_data.xlsx) with simulated patient records.</br>
✔ Documentation and field descriptions.</br>


## 📥 Get Started
🔹 1. Clone the repository

```
git clone https://github.com/liusylab/Disco_model_external_validation.git
cd Disco_model_external_validation

```

## 📊 Using the Tool With Sample Data
A built-in example dataset — example_patient_data.xlsx — contains 100 rows of simulated clinical features (46 columns plus headers).

## 💡 Run the validation with sample data
```
Rscript external_validation.R example_patient_data.xlsx

```



## 1. Clinical Motivation
Early neurological change after stroke carries prognostic information beyond baseline severity alone.

The NIH Stroke Scale (NIHSS) is routinely measured:

- At admission
- At short follow-up (e.g., 24–72 hours)

The delta NIHSS (ΔNIHSS) captures early neurological trajectory:
 
<center>ΔNIHSS=NIHSS<sub>follow-up</sub> ​ −NIHSS<sub>baseline</sub></center>​

The paper demonstrates that ΔNIHSS is a **strong, independent predictor** of:

- Stroke recurrence
- Functional disability (modified Rankin Scale)
- All-cause mortality

The DISCO model integrates ΔNIHSS with clinical covariates using **machine learning**, then evaluates generalisability via **external validation**, which is the focus of this repository.

## 2. Overview of the DISCO Model (from the paper)
### 2.1 Outcomes

The DISCO model predicts three clinically meaningful outcomes:


### 2.2 Predictors

From the paper, predictors include:

**Core predictors**
* Baseline NIHSS
* Follow-up NIHSS
* ΔNIHSS

**Demographics**
* Age
* Sex

**Clinical variables**
- Vascular risk factors (e.g., hypertension, diabetes)
- Stroke subtype
- Acute treatments (e.g., thrombolysis)

⚠️ External validation must not refit predictors or alter variable definitions.


### 2.3 Model Type

The study evaluates:
* Regularised regression
* Tree-based ML models


# 3. Data Preparation
## 3.1 Required Variables
The external dataset must include:
**Variable**
* NIHSS<sub)baseline</sub>: NIHSS at admission
* NIHSS<sub>followup</sub>: NIHSS at 24-72h
* Age: in years
* Sex: Binary encoding
* Outcome variables: Recurrence/Disability/Mortality

## 3.2 Computing ΔNIHSS
ΔNIHSS is computed exactly as in the paper:
```
df$delta_NIHSS <- df$NIHSS_followup - df$NIHSS_baseline
```

## 4. Running External Validation
### 4.1 Install Dependencies
```
pip install -r requirements.txt
```





### 4.2 Preprocess Data
```
Rscript ./external_validation.R example_patient_data.xlsx
```
If the dataset is in acceptable format, the script will run successfully and you will find a new file (DISCO_model_external_validation_result{time}.csv)in the directory.

The `external_validation.R` script is designed to **run external validation of the DISCO predictive models** on a new dataset - typically one you provide in `.xlsx` format.

In practical terms, the script:

### 1. Loads patient data from an Excel file
* Reads your dataset with clinical features and outcomes
* All columns must be numerical, matching the required format.
### 2. Prepares predictors and target outcomes
* It selects the columns needed for the DISCO model predictions (e.g., stroke recurrence, mortality).
* If outcomes aren't present in your data, placeholders (typically 0) are used so the script still runs.
### 3. Runs the machine learning models
* For each outcome of interest (e.g., `m3_stroke`, `y1_stroke`, `m3_death`, `y1_death`, `m3_mRS_36`, `y1_mRS_36`), the script computes **predicted risk scores** using the previously built DISCO models.
* Uses `xgboost` or similar R packages for prediction.
### 4. Calculates performance metrics
* Evaluates model performance using common measures such as area under the ROC curve (AUC) via the pROC package.
* Also compute other evaluation statistics (e.g., sensitivity, specificity).
### 5. Generates an output file
* Writes a CSV file containing:
    * Predicted scores for each patient and outcome,
    * Performance metrics,
    * A timestamp appended to the filename (e.g., `DISCO_model_external_validation_result{time}.csv`).













## 📋 Prerequisites
Ensure the following are installed on your system:

✔ R (version ≥ 4.x)
✔ R packages:

```
install.packages(c("xgboost", "Matrix", "caret", "readxl", "pROC"))

```

Or install via `tidyverse` + individual packages if preferred.















