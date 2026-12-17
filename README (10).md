# Diabetes Risk Classification: Random Forest vs XGBoost, built with ChatGPT and Claude

MLNN individual assignment. Random Forest and XGBoost classifiers predict a binary diabetes diagnosis from eight clinical measurements. The full workflow was built twice, once with code developed through **ChatGPT** and once through **Claude**, so the two generative-AI tools can be compared on data preparation, model implementation and final performance.

Project framing: **lifestyle intervention design**. Author: **Pranathi** (Student ID 24168913).

## Repository contents

| File | What it is |
|---|---|
| `Pranathi_chatgpt_code.ipynb` | ChatGPT build: the imputer sits inside a scikit-learn `Pipeline`, so it is re-fitted on every cross-validation fold |
| `Pranathi_claude_code.ipynb` | Claude build: split first, then fit the imputer on the training rows only |
| `MLNN_assignment_data_2026A.xlsx` | The dataset (776 raw records) |
| `figures/` | Every figure produced by the two notebooks (`chatgpt_*`, `claude_*`) |
| `requirements.txt` | Python packages, with the tested scikit-learn and XGBoost versions pinned |

Both notebooks are committed **with their outputs**, so every table and plot can be read on GitHub without running anything.

## How to run

**Google Colab (nothing to install)**

1. In Colab choose *File > Open notebook > GitHub*, paste this repository's URL and open either notebook.
2. Choose *Runtime > Run all*.
3. When the upload box appears under the loading cell, select `MLNN_assignment_data_2026A.xlsx` (download it from this repository first). Alternatively, drag the file into Colab's *Files* panel before running, and no prompt appears.

**Locally (Python 3.10 or later)**

```bash
git clone <this repository's URL>
cd MLNN-diabetes-classification
pip install -r requirements.txt
jupyter notebook        # open either notebook, then Run All
```

The notebooks find the dataset next to themselves, in `data/`, in `/content`, on a mounted Google Drive or in Kaggle inputs. Each run writes its figures to `figures/`.

Approximate run times on a standard Colab CPU: Claude build about 6 minutes, ChatGPT build about 15 to 20 minutes (80-candidate searches with imputation inside every fold). Peak memory stays under 2 GB and nothing large is written to disk.

## Method

| Step | Both notebooks |
|---|---|
| Data repair | Every cell is read as text. 380 of 474 badly formatted values are repaired (quoted numbers, comma decimals, unit suffixes); the other 94 are genuine "not recorded" codes. All 12 outcome spellings are mapped to 0/1. |
| Invalid values | Physiologically impossible zeros, and ages of 500 and -25, are set to missing so their rows are kept. |
| Duplicates | 8 exact duplicate records are removed, so no patient can appear in both train and test (776 to 768 rows). |
| Imputation | IterativeImputer with an ExtraTrees estimator, always fitted on training rows only. |
| EDA | Missingness, class balance (65.1% / 34.9%), feature distributions by outcome, correlation matrix. |
| Splits | Stratified 75:25 and 65:35 with seed 61, plus a 10-seed repeat of each to separate the split effect from noise. |
| Tuning | RandomizedSearchCV, 80 iterations, 5-fold stratified CV, scored by Balanced Accuracy; class weighting searched for both models. |
| Convergence | Random Forest: out-of-bag score against number of trees. XGBoost: re-trained with early stopping, and the final model uses the round with the lowest validation log loss. |
| Evaluation | Confusion matrices, ROC and PR curves, learning curves, repeated CV, McNemar test, impurity and permutation importance, error profile of missed cases, decision-threshold analysis. |

## Results (75:25 hold-out, 192 patients)

| Build | Model | CV Balanced Accuracy | Test Balanced Accuracy | Sensitivity | Specificity | ROC AUC |
|---|---|---|---|---|---|---|
| ChatGPT | Random Forest | 0.735 ± 0.030 | 0.730 | 0.82 | 0.64 | 0.852 |
| ChatGPT | XGBoost | **0.742** ± 0.024 | 0.738 | 0.84 | 0.64 | 0.845 |
| Claude | Random Forest | **0.743** ± 0.031 | **0.745** | 0.85 | 0.64 | 0.852 |
| Claude | XGBoost | 0.740 ± 0.030 | 0.738 | 0.84 | 0.64 | 0.844 |

The two algorithms are statistically indistinguishable (McNemar p = 1.00 in both builds). Random Forest is preferred for its best test result and higher ROC and PR AUC. The split fraction changes Balanced Accuracy by at most 0.015, within seed-to-seed variation. Glucose is the dominant predictor, followed by BMI and age.

## Reproducibility

- Seed 61 for every split, model, imputer and search.
- Tested with Python 3.13, scikit-learn 1.6.1 and xgboost 3.4.1. Repeated runs, in Colab and locally, gave identical results.
- Other library versions can change the numbers slightly, because tree construction and imputation differ between releases.
