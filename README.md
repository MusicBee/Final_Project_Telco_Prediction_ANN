# Telecommunications Customer Churn Prediction

## BAN6440 --- Final Project \| Nexford University

**Prepared by:** Kayode Ogunyemi\
**Project:** End-to-end machine-learning prototype for
telecommunications customer churn prediction\
**Notebook:** `Telco_Customer_Churn_Prediction_Project.ipynb`\
**Expected dataset:** `teleconnect.csv` (not included in this package)

## 1. Project overview

This project builds a supervised machine-learning workflow to estimate
customer churn probability and rank customers for possible retention
engagement. The intended business decision is to help a Customer Value
Management (CVM) or retention team prioritize eligible customers when
campaign capacity and incentives are limited.

The executed notebook implements an Artificial Neural Network (ANN)
using scikit-learn's `MLPClassifier` and compares it with Logistic
Regression. It covers data profiling, cleansing, preprocessing, model
training, validation-based threshold selection, held-out test
evaluation, top-decile targeting analysis, and export of model evidence.

The model is a decision-support prototype. A high churn score does not
prove that a customer will churn, nor does it prove that a retention
offer will prevent churn.

## 2. Business objectives

-   Profile and prepare the telecommunications customer churn dataset.
-   Build a reproducible preprocessing and ANN classification pipeline.
-   Compare ANN and Logistic Regression validation performance.
-   Select a classification threshold using validation data.
-   Evaluate the selected ANN on a held-out test set.
-   Assess the concentration of churners in a top-decile shortlist.
-   Document architecture, governance, privacy, fairness, monitoring,
    and deployment considerations.

**Business decision:** Given a defined retention-campaign capacity,
which eligible customers should be prioritized for retention outreach?

## 3. Dataset and preparation

The notebook expects `teleconnect.csv` in the same directory as the
notebook. The dataset is not bundled. Obtain it from the authorized
source and verify its provenance, licence, permitted use, and
observation period. Complete the dataset citation in the report before
submission.

The executed notebook records:

  Dataset characteristic                           Result
  ------------------------------------------ ------------
  Rows and columns                             7,043 × 21
  Exact duplicate rows                                  0
  Non-churn (`No`)                                  5,174
  Churn (`Yes`)                                     1,869
  Churn prevalence                                 26.54%
  Predictors after excluding ID and target             20
  Training records                                  4,507
  Validation records                                1,127
  Held-out test records                             1,409

The target is `Churn`, mapped as `No = 0` and `Yes = 1`. `customerID` is
excluded from model predictors. `TotalCharges` is converted from text to
numeric. Numerical and categorical features are processed in separate
pipelines using imputation, numerical standardization, and categorical
one-hot encoding. The split is stratified and uses random seed `42`.

## 4. Models and results

### Held-out ANN test results

The ANN threshold selected on validation data was **0.51**.

  Metric                      Test result
  ------------------- -------------------
  Accuracy              0.757275 (75.73%)
  Precision             0.531250 (53.13%)
  Recall                0.727273 (72.73%)
  F1-score              0.613995 (61.40%)
  ROC-AUC                        0.835093
  Average precision              0.613898
  Test sample size                  1,409

### Validation comparison

  Metric                     ANN   Logistic Regression
  ------------------- ---------- ---------------------
  Accuracy              0.775510              0.767524
  Precision             0.557500              0.544578
  Recall                0.745819              0.755853
  F1-score              0.638054              0.633053
  ROC-AUC               0.845932              0.848214
  Average precision     0.657360              0.666491

**Important:** Logistic Regression figures are validation metrics only.
The supplied executed notebook does not contain Logistic Regression
held-out test metrics or a separately optimized ANN test comparison. Do
not describe validation results as test results or claim final test-set
model superiority from these figures.

### Top-decile targeting

The highest-scored 10% of the test population contains 141 customers.
Churn concentration in this group is **69.50%**, compared with the
overall test churn rate of **26.54%**, producing **Lift@10% of
approximately 2.62**. This is a historical ranking result, not evidence
that a campaign will prevent churn.

## 5. Package contents

  --------------------------------------------------------------------------------------
  File or folder                                     Purpose
  -------------------------------------------------- -----------------------------------
  `FinalProject_Wale_Adedibu.docx`                   Main BAN6440 final project report.

  `FinalProject_Wale_Adedibu_Template_Styled.docx`   Report copy formatted to match the
                                                     supplied document style.

  `Telco_Customer_Churn_Prediction_Project.ipynb`    Executed Jupyter notebook and
                                                     analysis evidence.

  `requirements.txt`                                 Suggested pinned Python
                                                     dependencies.

  `architecture_diagram.png` / `.pdf`                Architecture diagram in image and
                                                     PDF formats.

  `metrics_model_evaluation.csv`                     Exported model evaluation metrics.

  `metrics_top10pct_targeting.csv`                   Top-decile targeting evidence.

  `illustrative_roi_scenario.csv`                    Assumption-based financial
                                                     scenario; not measured ROI.

  `model_card.docx`                                  Model purpose, intended use,
                                                     limitations, and governance
                                                     summary.

  `AI_Disclosure_Form_DRAFT.docx`                    Draft AI-use disclosure; review and
                                                     transfer to the official university
                                                     form if required.

  `evidence_summary.txt`                             Summary of selected execution
                                                     evidence.

  `evidence_plots/`                                  Selected plots exported from the
                                                     notebook.
  --------------------------------------------------------------------------------------

## 6. Software environment

The supplied `requirements.txt` pins these package versions:

-   Python 3.11 recommended
-   NumPy 2.2.6
-   pandas 2.3.3
-   scikit-learn 1.7.2
-   Matplotlib 3.10.7
-   joblib 1.5.2
-   JupyterLab 4.4.10
-   ipykernel 6.30.1
-   python-docx 1.2.0

Reproducibility can also depend on the operating system, Python build,
and environment configuration.

## 7. How to run

### Step 1 --- Prepare the data

Place the authorized `teleconnect.csv` beside the notebook. The dataset
is not redistributed in this package. Confirm the target column and
positive label in the notebook configuration.

### Step 2 --- Create and activate a virtual environment

**Windows PowerShell:**

``` powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

**macOS/Linux:**

``` bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### Step 3 --- Install dependencies

``` bash
python -m pip install -r requirements.txt
```

### Step 4 --- Launch JupyterLab

``` bash
jupyter lab
```

Open `Telco_Customer_Churn_Prediction_Project.ipynb`.

### Step 5 --- Execute the notebook

Review the configuration cells and run the notebook from top to bottom.
The default input is `teleconnect.csv`. Do not use the held-out test set
for preprocessing fit, model selection, or threshold tuning.

Generated outputs are written to:

``` text
churn_model_outputs/
```

Depending on the executed cells, outputs may include the fitted
pipeline, model metadata, test customer scores, and other generated
artifacts.

### Optional scoring input

The notebook supports an optional file named
`new_customers_to_score.csv`. If used, it must contain the same
predictor columns used during training. The notebook checks for missing
required features before scoring. Keep identifiers separate from model
features and do not change the feature schema without revalidating the
pipeline.

## 8. Architecture and deployment status

The implemented prototype runs locally: CSV ingestion, data profiling
and cleansing, preprocessing, ANN and Logistic Regression modelling,
evaluation, customer ranking, and evidence export.

The report and architecture diagram also describe a proposed future
production path that may include scheduled batch scoring, governed data
storage, model versioning, monitoring, and CVM workflow integration.
These capabilities are proposed only; no production cloud deployment,
model registry, automated production schedule, or live CVM integration
is delivered by this assignment.

## 9. Limitations and responsible use

-   **Dataset provenance:** The original publisher, URL, licence, and
    observation period were not included in the supplied project
    materials. Verify and cite them.
-   **Incomplete test comparison:** Logistic Regression held-out test
    metrics are not present. Do not infer them from validation metrics.
-   **Optimization evidence:** No separately optimized ANN test result
    is recorded.
-   **Fairness:** The segment fairness audit was skipped because no
    segment column was configured. Fairness across customer groups is
    therefore not established.
-   **Causal impact:** Predictive performance does not prove that
    outreach changes customer behaviour. A controlled campaign
    experiment is needed to estimate incremental retention.
-   **Illustrative ROI:** The financial scenario is assumption-based,
    uses generic currency units, and is not measured ROI or realized
    business impact.
-   **Generalization:** Validate on representative, current operator
    data before operational use.
-   **Privacy and security:** Confirm lawful basis, purpose limitation,
    access controls, retention, and applicable data-protection
    requirements before using identifiable customer data.
-   **Human oversight:** Scores should support authorized staff and
    campaign rules, not independently deny services or trigger punitive
    treatment.

## 10. Final submission checklist

-   [ ] Verify and add the dataset source, URL, licence, access date,
    and observation period.
-   [ ] Check the report against the current BAN6440 assignment rubric.
-   [ ] Re-run the notebook if fresh execution evidence is required.
-   [ ] Keep validation and held-out test results clearly distinguished.
-   [ ] Do not describe the illustrative ROI scenario as measured
    impact.
-   [ ] Disclose that fairness evaluation is incomplete unless a valid
    segment audit is completed.
-   [ ] Review the AI disclosure draft and use the official university
    form if required.
-   [ ] Confirm that all required artifacts are included and that data
    is shared only where permitted.

## 11. References

Official library documentation:

-   NumPy: <https://numpy.org/doc/>
-   pandas: <https://pandas.pydata.org/docs/>
-   scikit-learn: <https://scikit-learn.org/stable/>
-   Matplotlib: <https://matplotlib.org/stable/>
-   joblib: <https://joblib.readthedocs.io/en/latest/>

Replace the dataset placeholder in the report with the verified original
source citation before final submission.

------------------------------------------------------------------------

**Kayode Ogunyemi**\
**BAN6440 --- Final Project**\
**Nexford University**\
**December 2026**
