# Comparative Evaluation of ML Classifiers for Alzheimer's Disease Detection

> Machine Learning Project — Università degli Studi di Milano-Bicocca  
> MSc Data Science — Academic Year 2025/26

---

## Overview

This project evaluates **eleven Machine Learning classifiers** for the binary detection of Alzheimer's disease onset, using a synthetic health dataset of 2,149 patients across 35 variables. The primary optimization target is **sensitivity**, reflecting the clinical priority of minimizing false negatives in a screening context.

**AdaBoost** emerged as the best-performing model, achieving a cross-validated sensitivity of **0.932** and a test accuracy of **0.926**, with minimal overfitting (train–test gap: 0.032). SHAP-based explainability analysis identified `FunctionalAssessment` as the dominant predictive feature.

---

## Dataset

Synthetic dataset sourced from Kaggle: [Alzheimer's Disease Dataset](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset) (El Kharoua, R.)

- **2,149 patients**, 35 variables, 8 thematic domains
- **Target variable:** `Diagnosis` (0 = no Alzheimer's, 1 = Alzheimer's)
- **Class distribution:** 1,389 negative / 760 positive (imbalanced)
- Variables cover: demographics, lifestyle, medical history, clinical measurements, cognitive/functional assessments, and symptoms

---

## Workflow (KNIME)

The entire pipeline was implemented in **KNIME Analytics Platform**:

| Step | Description |
|------|-------------|
| **Data Loading** | Import, PatientID removal, duplicate check |
| **Encoding** | Dummification of `Ethnicity` and `EducationLevel`; binary variables converted to string labels |
| **Train/Test Split** | 70/30 stratified split on `Diagnosis` |
| **Class Balancing** | Undersampling of majority class (class 0 → 534 obs, class 1 → 532 obs) |
| **Standardization** | Z-score normalization fitted on train, applied to test |
| **Feature Selection** | Decision Tree loop maximizing accuracy → 32/37 features selected |
| **Model Training** | 11 classifiers trained and evaluated via 10-fold CV |
| **Hyperparameter Tuning** | Brute-force grid search on AdaBoost (iterations × shrinkage) |
| **Explainability** | SHAP global analysis on 287 test-set observations |

---

## Models Evaluated

| Model | Family |
|-------|--------|
| Decision Tree | Tree-based |
| Random Forest | Ensemble (Bagging) |
| Bagging (REP-Tree) | Ensemble (Bagging) |
| AdaBoost | Ensemble (Boosting) |
| Gradient Boosting | Ensemble (Boosting) |
| Logistic Regression | Linear |
| SVM | Kernel |
| MLP | Neural Network |
| Naive Bayes | Probabilistic |
| Bayesian Network | Probabilistic |
| TAN | Probabilistic |

---

## Results

### Cross-validated Sensitivity (10-fold CV)

| Rank | Model | Sensitivity |
|------|-------|-------------|
| 1 | **AdaBoost** | **0.932** |
| 2 | Naive Bayes | 0.924 |
| 2 | Bayesian Network | 0.924 |
| 4 | Bagging | 0.921 |
| 5 | TAN | 0.920 |
| 6 | Decision Tree | 0.913 |
| 7 | Gradient Boosting | 0.911 |
| 8 | Random Forest | 0.884 |
| 9 | MLP | 0.818 |
| 10 | Logistic Regression | 0.787 |
| 11 | SVM | 0.679 |

### AdaBoost — Final Model

| Metric | Value |
|--------|-------|
| CV Sensitivity | 0.932 |
| Test Accuracy | 0.926 |
| Train–Test Gap | 0.032 |
| AUC (ROC) | 0.920 |
| Configuration | 200 iterations, shrinkage = 0.5 |

> Hyperparameter tuning (grid search over iterations and shrinkage) increased CV sensitivity to 0.953 on the training set but introduced overfitting; default parameters were therefore retained.

---

## SHAP Explainability

Global SHAP analysis aggregated over 287 test-set observations:

| Feature | SHAP Importance | Direction |
|---------|----------------|-----------|
| `FunctionalAssessment` | −0.30 | ↑ risk when lower |
| `ADL` | −0.06 | ↑ risk when lower |
| `MemoryComplaints` | −0.05 | ↑ risk when present |
| `CholesterolHDL` | +0.05 | ↓ risk when higher |
| `SleepQuality` | +0.05 | ↓ risk when higher |

---

## Authors

**Nicolò Bachiorri · [Davide Francesco Caramia](https://github.com/davidecar02) · [Hervé Mottaran](https://github.com/hervemottaran)**  
Università degli Studi di Milano-Bicocca
