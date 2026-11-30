# 3W-C1 — Machine Learning for Undesirable Event Classification in Offshore Wells

## 1. Project Overview

This project investigates the application of Artificial Intelligence and Machine Learning techniques to the classification of undesirable events in offshore oil wells using the 3W Dataset 2.0.0.

**Author:** Ana Laura Ribeiro da Cunha  
**Institution:** Federal University of Pará (UFPA)  
**Graduate Program:** Geophysics  
**Course:** Special Topics in Processing — Artificial Intelligence  
**Individual Project:** C1  
**Academic Period:** 2026.2

## 2. Research Objectives

- Develop supervised classifiers for undesirable event recognition.
- Investigate temporal feature representations.
- Evaluate generalization across independent wells.
- Assess class imbalance and instrumentation heterogeneity.
- Investigate Deep Learning architectures.
- Apply Explainable Artificial Intelligence (XAI).
- Evaluate model robustness and predictive uncertainty.
- Establish a reproducible experimental workflow.

## 3. Dataset and Experimental Protocol

**Dataset:** 3W 2.0.0

### V4 Partitioning

| Dataset subset | Wells |
|---|---:|
| Training | 28 |
| External validation | 6 |
| Independent test | 6 |
| Total | 40 |

The extracted training feature matrix represents 27 wells.

The external validation and independent test sets remain preserved for subsequent evaluation.

### Internal Cross-Validation

- Three well-independent folds.
- 18 training wells per fold.
- 9 internal validation wells per fold.
- No well overlap between training and validation.
- Random seed: 42.

## 4. Session 11 — Feature Extraction

**Status:** Completed.

### Feature Matrix

| Indicator | Result |
|---|---:|
| Original temporal windows | 321,929 |
| Valid source files | 478 |
| Statistical features | 25 |
| Sensor availability indicators | 5 |
| Total predictors | 30 |
| Window length | 100 samples |
| Window stride | 50 samples |

### Sensors

- P-TPT
- T-TPT
- P-ANULAR
- P-JUS-CKGL
- P-MON-CKP

Statistical features include mean, standard deviation, slope, 10th percentile and 90th percentile.

## 5. Session 12 — Class Eligibility and Experimental Scenarios

**Status:** Completed.

Three labeling scenarios were established.

| Scenario | Description | Eligible windows |
|---|---|---:|
| A | Exclusion of transient classes | 160,770 |
| B | Integration of transient and corresponding event classes | 304,334 |
| C | Separate transient and event classes | 303,991 |

Scenario C was selected as the main preliminary experimental scenario.

**Eligible classes:** 0, 2, 4, 8, 102, 107, 108 and 109.

Class eligibility considered representation in at least three training wells.

Preprocessing transformations were fitted exclusively on the training subset of each fold.

## 6. Session 13 — Baseline Classifiers and Class Weighting

**Status:** Completed.  
**Period:** November 25–30, 2026.

Eight experimental configurations and 24 classifier fits were evaluated.

### Preliminary Results

| Model | Accuracy | Balanced Accuracy | Macro F1 | Macro F1 SD | MCC |
|---|---:|---:|---:|---:|---:|
| Weighted XGBoost | 0.4760 | 0.3297 | 0.2752 | 0.0715 | 0.2340 |
| KNN | 0.3573 | 0.3136 | 0.2701 | 0.0429 | 0.0314 |
| Logistic Regression | 0.3578 | 0.3087 | 0.2695 | 0.1249 | 0.0523 |
| XGBoost | 0.4313 | 0.3090 | 0.2543 | 0.0632 | 0.1627 |
| Weighted Logistic Regression | 0.3540 | 0.3474 | 0.2531 | 0.0740 | 0.1223 |
| Random Forest | 0.4747 | 0.2507 | 0.2170 | 0.0847 | 0.2260 |
| Weighted Random Forest | 0.4377 | 0.2323 | 0.2081 | 0.1025 | 0.1502 |
| Dummy Classifier | 0.2086 | 0.1250 | 0.0398 | 0.0336 | 0.0000 |

### Main Findings

- Weighted XGBoost achieved the highest preliminary mean macro F1-score.
- KNN achieved an out-of-fold macro F1-score of 0.3451.
- Conventional class weighting did not consistently improve all classifiers.
- Classes 2, 4, 8 and 107 presented substantial classification difficulties.
- Class 102 showed relatively consistent recognition.
- Generalization performance remains insufficient for operational deployment.

### Experimental Products

Directory: `protocolo_v4/sessao_13/`

The publication package contains 113 files:

- 94 CSV files, including the SHA-256 inventory.
- 13 PNG figures.
- 4 SVG figures.
- 1 experimental configuration JSON file.
- 1 requirements file.

The 21 trained pipelines and eight out-of-fold prediction datasets are preserved separately in Google Drive.

## 7. Session 14 — Generalization and Performance Diagnostics

**Status:** Computational stage completed.  
**Date:** November 30, 2026.

### Experimental Activities

- Sample representativeness across wells and classes.
- Sensor availability and instrumentation heterogeneity.
- Feature distribution shift.
- Feature ablation.
- Random-window versus well-independent cross-validation.
- PCA and UMAP.
- K-means clustering.
- Consolidation of improvement strategies.

### Sample Representativeness

| Class | Windows | Represented wells | Effective wells |
|---|---:|---:|---:|
| 0 | 138,404 | 27 | 3.22 |
| 2 | 299 | 5 | 1.33 |
| 4 | 20,211 | 3 | 1.56 |
| 8 | 1,856 | 7 | 3.58 |
| 102 | 1,401 | 5 | 1.59 |
| 107 | 80,939 | 3 | 1.85 |
| 108 | 57,124 | 7 | 4.78 |
| 109 | 3,757 | 6 | 3.04 |

Effective well counts were estimated from sample concentration and should not be interpreted as statistically independent sample sizes.

### Feature Ablation Results

| Feature configuration | XGBoost | Weighted XGBoost |
|---|---:|---:|
| All features | 0.2543 | 0.2752 |
| Statistical features only | 0.2695 | 0.2591 |
| Availability indicators only | 0.0881 | 0.0897 |
| Standard deviation and slope | 0.1784 | 0.1605 |
| Mean and percentiles | 0.2196 | 0.2276 |
| Temporal features and indicators | 0.1645 | 0.1613 |

Thirty new classifier fits were performed.

### Partitioning Comparison

| Model | Well-independent macro F1 | Random-window macro F1 |
|---|---:|---:|
| XGBoost | 0.2543 | 0.9743 |
| Weighted XGBoost | 0.2752 | 0.9712 |

Random-window partitioning exhibited substantial sample dependence, with adjacent temporal overlap reaching 92.91%.

These results are exclusively diagnostic and are not considered evidence of generalization to unseen wells.

### Unsupervised Analysis

- 8,041 temporal windows.
- 27 represented wells.
- Three feature configurations.
- Three PCA fits.
- Three UMAP fits.
- 42 K-means fits.
- 168 cluster association evaluations.

### Main Scientific Findings

- Limited effective well-level representativeness.
- Substantial instrumentation differences across wells.
- Negative association between feature distribution shift and classifier performance.
- Limited effectiveness of feature removal alone.
- Greater association of natural clusters with wells and instrumentation than with event classes in the complete feature configuration.
- Substantial performance inflation under random-window partitioning.

These findings are exploratory and do not establish isolated causal relationships.

### Experimental Products

Directory: `protocolo_v4/sessao_14/`

The prepared publication package contains 135 files:

- 68 CSV files, including the SHA-256 inventory.
- 32 PNG figures.
- 32 SVG figures.
- 2 JSON files.
- 1 requirements file.

The 30 trained pipelines and 15 Parquet files are preserved separately in Google Drive.

## 8. Session 15 — Feature Engineering and Model Improvement

**Status:** In progress.

Planned experiments:

- Extreme-value assessment.
- Relative and temporal feature engineering.
- Improved V5 feature representation.
- Moderate class weighting.
- Controlled well-level weighting.
- Robust normalization.
- Alternative imputation strategies.
- Comparison of labeling scenarios.
- Binary classification.
- Hierarchical classification.
- Hyperparameter optimization.

The official V4 well partitioning will remain unchanged.

## 9. Session 16 — Deep Learning

**Status:** Planned.

Architectures:

- CNN 1D.
- LSTM.
- InceptionTime.

Training protocol:

- Initial maximum of 200 epochs.
- Early stopping.
- Best-weight restoration.
- Training and validation learning curves.
- Architecture and prediction consistency assessment.
- Well-independent evaluation.

## 10. Session 17 — Explainable Artificial Intelligence

**Status:** Planned.

Interpretability methods:

- SHAP.
- Temporal saliency maps.
- Integrated Gradients.
- Grad-CAM 1D, when applicable.
- Sensor-level contribution analysis.
- Correct and incorrect prediction analysis.
- Physical interpretation of model behavior.

## 11. Session 18 — Robustness and Uncertainty

**Status:** Planned.

- Controlled synthetic data experiments.
- Missing-sensor robustness.
- Sensitivity analysis.
- Probability calibration.
- Predictive uncertainty.

## 12. Session 19 — Final Independent Evaluation

**Status:** Planned.

- External validation.
- Final model selection.
- Model configuration freezing.
- Independent test evaluation.
- Consolidation of scientific results.
- Final reproducibility assessment.

## 13. Experimental Integrity

- Official well-independent partitioning is preserved.
- Preprocessing parameters are estimated from training data.
- Random-window results are used exclusively for diagnostics.
- External validation and test sets have not been accessed.
- No final classifier has been selected.
- Current predictive performance remains preliminary.

## 14. Reproducibility

Experimental notebooks, configuration files, tables, figures and computational dependencies are organized by session.

Large trained models and Parquet datasets are preserved separately in Google Drive.

The experimental workflow includes SHA-256 inventories for product integrity verification.

## 15. Project Progress

| Stage | Status |
|---|---|
| Sessions 01–13 | Completed |
| Session 14 — Generalization diagnostics | Computationally completed |
| Session 15 — Feature engineering | In progress |
| Session 16 — Deep Learning | Planned |
| Session 17 — XAI | Planned |
| Session 18 — Robustness and uncertainty | Planned |
| Session 19 — Final evaluation | Planned |

**Computational progress:** 14 of 19 sessions completed (73.68%).

**Last update:** November 30, 2026.
