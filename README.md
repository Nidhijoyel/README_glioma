# README_glioma
# Explainable Prognostic Modelling for Glioma Using Interpretable Machine Learning Techniques

 **Published** — International Conference on Advances in Intelligent Computing and Communication Technology (AICCT), 2025
 Co-authors: Nidhi Joyel Gaddala, VenkataSeshaiah Banka, Varshini Valiveti, Suresh Dara

---

## Overview

Gliomas are among the most aggressive brain tumors, and distinguishing **Low-Grade Glioma (LGG)** from **Glioblastoma Multiforme (GBM)** is critical for treatment planning. Most high-performing ML/DL classifiers are "black boxes," which limits clinical trust and adoption.

This project builds an **interpretable classification framework** that:
- Benchmarks 9 classical/ensemble ML models plus 2 deep learning architectures on LGG vs. GBM classification
- Integrates **SHAP (SHapley Additive exPlanations)** to make every prediction explainable at both the global (feature importance) and local (per-patient) level
- Aims to bridge the gap between predictive performance and clinical usability

## Models Benchmarked

| Category | Models |
|---|---|
| Classical ML | Logistic Regression, Decision Tree, K-Nearest Neighbors, SVM |
| Ensemble | Random Forest, AdaBoost, XGBoost, LightGBM, CatBoost |
| Deep Learning | Artificial Neural Network (ANN), Convolutional Neural Network (CNN) |

## Results

| Model | Accuracy | Best Parameters |
|---|---|---|
| **Random Forest** | **86.90%** | max_depth=10, min_samples_leaf=1, min_samples_split=2 |
| **CatBoost** | **86.90%** | depth=4, iterations=200, learning_rate=0.1 |
| LightGBM | 86.31% | learning_rate=0.01, max_depth=10, n_estimators=1000 |
| AdaBoost | 85.71% | learning_rate=0.1, n_estimators=100 |
| SVM | 85.71% | kernel=linear, C=0.1, gamma=scale |
| XGBoost | 85.71% | learning_rate=0.01, max_depth=3, n_estimators=1000 |
| Logistic Regression | 84.52% | C=10, solver=lbfgs |
| Decision Tree | 80.95% | max_depth=10, min_samples_leaf=2, min_samples_split=5 |
| KNN | 80.36% | n_neighbors=7, weights=uniform |

Random Forest and CatBoost achieved the best trade-off between accuracy and generalization, evaluated using accuracy, precision/recall, F1-score, ROC-AUC, and confusion matrices.

## Methodology

1. **Data collection & preprocessing** — MRI-derived features and patient metadata (age, tumor size, gene mutations) from repositories such as TCGA/Kaggle; missing-value imputation, Z-score normalization, stratified train/validation/test split.
2. **Feature selection** — ANOVA F-value (K-Best), correlation-based redundancy removal, and domain-informed inclusion of key biomarkers (e.g., IDH mutation status, 1p/19q co-deletion).
3. **Model development** — 9 ML models + ANN/CNN, tuned via GridSearchCV / KerasTuner, validated with 5-fold cross-validation.
4. **Explainability** — SHAP summary plots, force plots, and dependence plots to surface which features drive each prediction.
5. **Evaluation** — Accuracy, Precision, Recall, F1, ROC-AUC, Confusion Matrix.

## Tech Stack

`Python` · `scikit-learn` · `XGBoost` · `LightGBM` · `CatBoost` · `TensorFlow/Keras` · `SHAP` · `Pandas` · `NumPy`

## Repository Structure

```
├── data/                # dataset loading & preprocessing scripts
├── notebooks/           # EDA, model training, SHAP analysis
├── models/               # saved model artifacts
├── results/              # confusion matrices, ROC curves, SHAP plots
├── paper/                # published paper (PDF) and citation info
└── README.md
```

## Citation

If you use this work, please cite:
> N. J. Gaddala, V. Banka, V. Valiveti, S. Dara, "Explainable Prognostic Modelling for Glioma Using Interpretable Machine Learning Techniques," *International Conference on Advances in Intelligent Computing and Communication Technology (AICCT)*, 2025.

## Future Work

- Extend to multi-class glioma subtype classification
- Incorporate genomic/longitudinal patient data
- Deploy as a clinical decision-support prototype
