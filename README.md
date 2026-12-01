# ENGG 680 – Cross-Site Generalization of Machine Learning Models for Coronary Artery Disease

## Project Overview

This project was completed for **ENGG 680 – Introduction to Digital Engineering** at the University of Calgary (Group 05, Fall 2026).

The goal is to test whether machine-learning models trained to detect **coronary artery disease (CAD)** at one hospital still work on patients from hospitals they have never seen. Most CAD models are only checked on patients from the hospital they were trained on, so this project focuses on **cross-site generalization**.

The analysis uses the four hospitals in the UCI Heart Disease dataset:

- Cleveland (USA)
- Hungary (Budapest)
- Switzerland (Zurich and Basel)
- VA Long Beach (USA)

## Repository Structure

```
src/
  ENGG 680_Project Model_Group 05.ipynb   <- complete analysis (Google Colab notebook)
  data/
    processed.cleveland.csv
    processed.hungarian.csv
    processed.switzerland.csv
    processed.va.csv                       <- VA Long Beach
README.md
```

When the notebook runs, it creates a `results` folder with the output tables (for example `performance.csv`, `feature_importance.csv`, `hospital_summary.csv`, `missingness_all_features.csv`). Figures are displayed in the notebook.

## How to Run

1. Open `src/ENGG 680_Project Model_Group 05.ipynb` in **Google Colab**.
2. Upload the four files from `src/data/` to a folder in your Google Drive.
3. In the cell titled **"Connect Colab to Google Drive"**, change `work_folder` to the Drive folder that holds the four files, for example:
   ```python
   work_folder = Path("/content/drive/MyDrive/your-folder-name/")
   ```
4. Choose **Runtime → Run all**. With the fixed random seed (42), the notebook reproduces the results in the report.

## Experimental Design

**Setup A1**
- Train on Cleveland
- Test separately on Hungary, Switzerland and Long Beach

**Setup A2**
- Train on Cleveland + Hungary
- Test separately on Switzerland and Long Beach

All preprocessing (imputation, scaling, encoding) is fitted only on the training hospital(s) inside a scikit-learn pipeline, so test-hospital patients are never used during training.

## Models and Feature Tiers

Three models (no hyperparameter tuning):

- Logistic Regression
- Random Forest
- Gradient Boosting

Four feature tiers:

| Tier | Variables |
|---|---|
| accessible (main analysis) | age, sex, chest-pain type, resting blood pressure, cholesterol, fasting blood sugar |
| accessible_no_chol | accessible tier without cholesterol |
| +ecg | accessible tier + resting ECG |
| full | accessible tier + resting ECG, maximum heart rate, exercise-induced angina, ST depression |

`slope`, `ca` and `thal` were excluded because they are largely missing at the external hospitals; `ca` and `thal` also require imaging.

## Evaluation

- Discrimination: area under the ROC curve (AUC)
- Classification at a 0.50 cutoff: accuracy, sensitivity, specificity, balanced accuracy
- Calibration: mean predicted risk vs. observed CAD rate, calibration slope and intercept, Brier score
- Uncertainty: 95% stratified bootstrap confidence intervals (1,000 resamples)
- Internal baseline: repeated stratified 5-fold cross-validation (3 repeats) on the training hospital(s)
- Feature importance: permutation importance (drop in AUC when a feature is shuffled)

## Main Findings

- **Ranking (AUC):** about 0.84 at Hungary (no loss compared with internal validation), 0.70–0.72 at Long Beach (a drop of about 0.12–0.14), and 0.77–0.81 at Switzerland (very wide intervals, because only 8 patients there did not have CAD).
- **Risk estimates (calibration):** predicted risks rose only partly with each hospital's CAD rate, so the models under-estimated risk at Long Beach (0.66 predicted vs. 0.745 observed) and Switzerland (0.67 vs. 0.935). They would need recalibration before use at a new hospital.
- **Adding a second training hospital (A2)** changed AUC by no more than about 0.03 and did not fix the calibration problem.
- **Model choice:** the three models were within about 0.04 AUC of each other, with overlapping confidence intervals, so more complex models did not clearly outperform Logistic Regression.
- **Features:** chest-pain type was the most important accessible-tier feature at every hospital. Adding exercise-test variables gave only small gains.

Full results, tables and supplementary figures are in the final report and its Appendix.

## Software

Run in Google Colab (default versions, November 2026):

- Python 3.13.18
- pandas 2.2.3
- NumPy 2.4.6
- scikit-learn 1.6.1
- Matplotlib 3.10.0

## Data Source

UCI Machine Learning Repository – Heart Disease Dataset:

A. Janosi, W. Steinbrunn, M. Pfisterer, and R. Detrano, "Heart Disease," UCI Machine Learning Repository, 1989. DOI: [10.24432/C52P4X](https://doi.org/10.24432/C52P4X)

Original study: R. Detrano et al., "International application of a new probability algorithm for the diagnosis of coronary artery disease," *Am. J. Cardiol.*, vol. 64, no. 5, pp. 304–310, 1989.

## Team (Group 05)

- Anushka Basu
- Nahom Berhane Hailemariam
- Mirha Kanwal
- Qurat Ul Ain Khalid

## Note

This project was completed for academic purposes. The models are experimental and are **not intended for clinical diagnosis or medical decision-making**.
