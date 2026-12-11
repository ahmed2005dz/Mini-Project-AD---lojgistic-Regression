# Student Performance Prediction Using Logistic Regression

University Mini Project

## Authors

- Ahmed Geudoura
- Mohamed Laid Ben Amor

University:Chahid Hamma Lakhdar University of El Oued
Professor: kholladi-nedjouahouda
Academic year: 2026/2027

## Project Description

This project uses **Logistic Regression** to predict whether a secondary school student will **pass or fail the Portuguese language course**, using personal, family and school information.

The pass/fail target is created from the final grade `G3`: **pass if G3 >= 10**, otherwise fail.

## Dataset

- **Name:** Student Performance (Cortez and Silva, 2008)
- **Source:** UCI Machine Learning Repository, https://archive.ics.uci.edu/dataset/320
- **File used:** `student-por.csv` (Portuguese language course)
- **Size:** 649 students from two schools in Portugal, 33 columns (30 attributes + grades `G1`, `G2`, `G3`)
- **Quality:** no missing values, no duplicated rows
- **Classes:** 549 pass, 100 fail (imbalanced)

## Files

| File | Description |
|---|---|
| `Student_Performance_Logistic_Regression.ipynb` | Google Colab notebook (full code) |
| `student-por.csv` | Dataset |
| `Student_Performance_Report.pdf` | Project report |
| `Student_Performance_Presentation.pptx` | Presentation slides |
| `README.md` | This file |

## How to Run (Google Colab)

1. Open https://colab.research.google.com and sign in with a Google account.
2. Choose **File > Upload notebook** and select `Student_Performance_Logistic_Regression.ipynb`.
3. Choose **Runtime > Run all**.
4. When the *Load Dataset* cell asks for a file, click **Choose Files** and select `student-por.csv` (keep its name).
5. Wait for all cells to finish; the results and charts appear under each cell.

No installation is needed: Colab already includes pandas, matplotlib, seaborn and scikit-learn.

## Methodology

1. Load the dataset and explore it (shape, missing values, duplicates, statistics, charts).
2. Create the target (`G3 >= 10`) and remove `G3` from the features to avoid data leakage.
3. Encode text columns with one-hot encoding (41 features).
4. Split the data: 80% training (519 students) and 20% testing (130 students), stratified, `random_state=42`.
5. Standardize the features with `StandardScaler`, fitted on the training data only.
6. Train `LogisticRegression(class_weight="balanced")`.
7. Evaluate with Accuracy, Balanced accuracy, Precision, Recall, F1-score, ROC AUC, confusion matrix and 5-fold cross-validation.
8. Run a second experiment without `G1` and `G2`.

## Results (test set, 130 students)

| Metric | Value |
|---|---|
| Accuracy | 85.38% (baseline "always pass": 84.62%) |
| Balanced accuracy | 79.09% |
| Precision (pass) | 94.17% |
| Recall (pass) | 88.18% |
| F1-score (pass) | 91.08% |
| ROC AUC | 0.893 |
| 5-fold CV balanced accuracy | 84.13% +/- 3.74% |

The model detects 14 of the 20 failing students, with 13 false alerts.

Without `G1` and `G2`, accuracy drops to 65.38% and recall of failing students from 70% to 45%.

Exact values may vary slightly with different library versions.

## Limitations

- Only 20 failing students in the test set.
- Data from only two schools and only the Portuguese language course.
- Correlated features; coefficients show associations, not causes.

## Requirements

Python 3, pandas, matplotlib, seaborn, scikit-learn (all pre-installed in Google Colab).

## References

- Cortez, P. and Silva, A. (2008). Using Data Mining to Predict Secondary School Student Performance. Proceedings of FUBUTEC 2008. UCI Machine Learning Repository, Student Performance.
- Pedregosa et al. (2011). Scikit-learn: Machine Learning in Python. JMLR 12, 2825-2830.
