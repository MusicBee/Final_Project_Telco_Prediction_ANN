# Telecommunications Customer Churn Prediction — BAN6440

## Contents
- `FinalProject_Adedibu_Wale.docx`: project report (Sections 1–7).
- `Telco_Customer_Churn_Prediction_Project.ipynb`: executed notebook supplied for this project.
- `requirements.txt`: pinned Python package versions for a reproducible environment.
- `architecture_diagram.png`: separate architecture diagram.
- `metrics_model_evaluation.csv`: validation comparison and held-out ANN test metrics.
- `metrics_top10pct_targeting.csv`: top-decile targeting evidence.
- `illustrative_roi_scenario.csv`: explicitly labelled scenario, not measured ROI.
- `model_card.docx`: model card and limitations.
- `AI_Disclosure_Form.docx`: draft disclosure statement for review and signature.
- `evidence_plots/`: notebook plots and a test-metric summary chart.

## Run steps
1. Install Python 3.11 (recommended for the pinned environment).
2. Create and activate a virtual environment.
3. Install dependencies: `python -m pip install -r requirements.txt`.
4. Place the authorized `teleconnect.csv` file beside the notebook.
5. Open the notebook in JupyterLab or Jupyter Notebook.
6. Run all cells from top to bottom. The notebook writes model artifacts under `churn_model_outputs/`.

## Important evidence notes
The executed notebook supplied with this package records 7,043 rows and 21 columns, no duplicate rows, 20 predictors after excluding `customerID` and `Churn`, and target mapping `No=0`, `Yes=1`. The stratified partitions are 4,507 train, 1,127 validation and 1,409 test records.

The ANN held-out test metrics are accuracy 0.757275, precision 0.531250, recall 0.727273, F1 0.613995, ROC-AUC 0.835093 and average precision 0.613898 at threshold 0.51. Logistic Regression metrics in the notebook are validation metrics only; no Logistic Regression held-out test metrics or separately optimized ANN test metrics were present in the supplied notebook. Do not present validation results as test results.

The segment fairness audit was skipped because no segment column was configured. Segment performance is therefore not established. The ROI calculation is an illustrative scenario, not causal evidence of campaign impact.

## Dataset
The source notebook expects `teleconnect.csv`. The dataset file itself is not bundled here. Confirm the dataset's provenance, permitted use, and source citation before submission.
