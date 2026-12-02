# 3W-C1 — Machine Learning for Undesirable Event Classification in Offshore Wells

## 1. Project Overview

This project investigates the application of Artificial Intelligence, Machine Learning (ML), Deep Learning (DL), and Explainable Artificial Intelligence (XAI) techniques to the classification of undesirable events in offshore oil wells using the 3W Dataset 2.0.0.

The investigation emphasizes the development of reproducible classification workflows, temporal signal representation, class imbalance mitigation, instrumentation heterogeneity, and model generalization across independent wells.

In addition to predictive performance, the project investigates the methodological limitations associated with transferring learned patterns between wells with different operating conditions and sensor availability.

**Author:** Ana Laura Ribeiro da Cunha  
**Institution:** Federal University of Pará (UFPA)  
**Graduate Program:** Geophysics  
**Course:** Special Topics in Processing — Artificial Intelligence  
**Individual Project:** C1  
**Academic Period:** 2026.2  
**Dataset:** 3W 2.0.0  
**Official Experimental Protocol:** V4  
**Last Update:** December 2, 2026

---

## 2. Research Objectives

### 2.1. General Objective

Investigate the performance, generalization capacity, interpretability, and robustness of supervised Machine Learning and Deep Learning models applied to undesirable event classification in offshore oil wells.

### 2.2. Specific Objectives

- Develop supervised classifiers for undesirable event recognition.
- Investigate statistical and temporal feature representations.
- Evaluate model generalization across independent wells.
- Assess class imbalance and effective well-level representativeness.
- Investigate instrumentation heterogeneity and missing sensor measurements.
- Quantify feature distribution differences between experimental subsets.
- Develop feature engineering strategies to improve model generalization.
- Evaluate alternative class-weighting and preprocessing strategies.
- Investigate independent binary and hierarchical classification approaches.
- Evaluate Deep Learning architectures for multivariate time series.
- Investigate overfitting and training convergence.
- Apply Explainable Artificial Intelligence techniques.
- Generate temporal saliency maps and sensor-level explanations.
- Evaluate model robustness and predictive uncertainty.
- Establish a transparent and reproducible experimental workflow.

---

## 3. Dataset and Experimental Protocol

### 3.1. Dataset

The project uses the 3W Dataset 2.0.0, developed by Petrobras for the investigation of undesirable events in oil production wells.

Official dataset repository:

https://github.com/petrobras/3W

The main experimental workflow uses real well data. Controlled experiments involving synthetic data are planned for subsequent robustness investigations.

### 3.2. Official V4 Partitioning

The official experimental partitioning consists of 40 real wells.

| Dataset subset | Wells |
|---|---:|
| Training | 28 |
| External validation | 6 |
| Independent test | 6 |
| **Total** | **40** |

The extracted training feature matrix represents 27 wells.

The external validation and independent test sets remain preserved and have not been accessed during the completed experiments described in this README.

### 3.3. Internal Cross-Validation

The internal experimental protocol consists of three well-independent folds.

| Experimental component | Configuration |
|---|---|
| Number of folds | 3 |
| Training wells per fold | 18 |
| Evaluation wells per fold | 9 |
| Well overlap | 0 |
| Source-file overlap | 0 |
| Random seed | 42 |

The separation of wells prevents temporal windows extracted from the same well from being distributed simultaneously between the training and evaluation subsets of a given fold.

This strategy is intended to provide a more realistic assessment of generalization to previously unseen wells.

### 3.4. Individual Experimental Extensions

Two individual experimental representations were developed exclusively for the C1 project:

- **V4-C1 Enhanced:** statistical, relative, and exploratory historical feature representations.
- **V4-C1 Temporal:** multivariate temporal representations derived directly from the original sensor measurements.

Both representations preserve the official V4 partitioning and original labels.

Neither representation replaces or modifies the shared experimental protocol.

### 3.5. Evaluation Criteria

The primary model comparison criterion is the mean multiclass macro F1-score across the three official well-independent folds.

Complementary evaluation metrics include:

- Accuracy.
- Balanced accuracy.
- Macro precision.
- Macro recall.
- Weighted F1-score.
- Matthews Correlation Coefficient (MCC).
- Cohen's Kappa.
- Class-specific precision, recall, and F1-score.
- Confusion matrices.
- Standard deviation across folds.
- Worst-fold performance.
- Out-of-fold (OOF) metrics.
- Event detection recall.
- Missed-event rate.
- False alarm rate.

Mean fold metrics and pooled OOF metrics are reported separately because they represent different aggregation procedures.

The primary classification experiments are conducted at the temporal-window level. Event detection metrics therefore describe the recognition of event-labeled windows rather than independent operational event episodes.

---

## 4. Session 11 — Feature Extraction

**Status:** Completed.

### 4.1. Feature Matrix

| Indicator | Result |
|---|---:|
| Original temporal windows | 321,929 |
| Source files evaluated | 535 |
| Valid source files | 478 |
| Statistical features | 25 |
| Sensor availability indicators | 5 |
| Total predictors | 30 |
| Window length | 100 samples |
| Window stride | 50 samples |
| Window overlap | 50% |

### 4.2. Selected Sensors

The following five sensors were included:

- P-TPT.
- T-TPT.
- P-ANULAR.
- P-JUS-CKGL.
- P-MON-CKP.

### 4.3. Statistical Features

Five statistical attributes were extracted from each sensor:

- Mean.
- Standard deviation.
- Linear slope.
- 10th percentile.
- 90th percentile.

Binary sensor availability indicators were included to represent instrumentation differences and missing measurements.

Temporal windows were constructed using homogeneous original labels and a minimum of two available sensors.

The extracted feature matrix established the basis for conventional Machine Learning experiments.

---

## 5. Session 12 — Class Eligibility and Experimental Scenarios

**Status:** Completed.

### 5.1. Labeling Scenarios

Three labeling scenarios were established to investigate alternative treatments of transient operating states.

| Scenario | Description | Eligible windows | Classes |
|---|---|---:|---:|
| A | Exclusion of transient classes | 160,770 | 4 |
| B | Integration of transient and corresponding event classes | 304,334 | 6 |
| C | Separate transient and event classes | 303,991 | 8 |

Scenario C was selected as the main preliminary experimental scenario.

Class eligibility considered representation in at least three training wells.

### 5.2. Main Scenario Class Distribution

| Class | Windows | Wells | Proportion (%) |
|---|---:|---:|---:|
| 0 | 138,404 | 27 | 45.5290 |
| 2 | 299 | 5 | 0.0984 |
| 4 | 20,211 | 3 | 6.6486 |
| 8 | 1,856 | 7 | 0.6105 |
| 102 | 1,401 | 5 | 0.4609 |
| 107 | 80,939 | 3 | 26.6255 |
| 108 | 57,124 | 7 | 18.7913 |
| 109 | 3,757 | 6 | 1.2359 |
| **Total** | **303,991** | **27 unique wells** | **100.0000** |

The class distribution reveals substantial imbalance and unequal representation across wells.

Class 107, despite its relatively large number of temporal windows, is represented by only three wells. Consequently, its sample volume does not necessarily indicate broad geological or operational representativeness.

### 5.3. Official Fold Distribution

| Fold | Training windows | Evaluation windows | Training wells | Evaluation wells |
|---|---:|---:|---:|---:|
| 1 | 190,681 | 113,310 | 18 | 9 |
| 2 | 222,863 | 81,128 | 18 | 9 |
| 3 | 194,438 | 109,553 | 18 | 9 |

All eight eligible classes are represented in the training and evaluation subsets of each official fold.

Preprocessing transformations requiring fitted parameters are adjusted exclusively on the corresponding training subsets.

---

## 6. Session 13 — Baseline Classifiers and Class Weighting

**Status:** Completed.  
**Period:** November 25–30, 2026.

### 6.1. Experimental Activities

Eight experimental configurations and 24 classifier fits were evaluated.

The following conventional classifiers were investigated:

- Dummy Classifier.
- Logistic Regression.
- K-Nearest Neighbors (KNN).
- Random Forest.
- XGBoost.

Class-weighted versions of Logistic Regression, Random Forest, and XGBoost were additionally evaluated.

Median imputation was performed using training data. Standardization was applied to models for which feature scaling was required.

### 6.2. Preliminary Results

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

The reported metrics correspond to the mean performance across the three well-independent folds.

### 6.3. Main Findings

- Weighted XGBoost achieved the highest preliminary mean macro F1-score.
- KNN achieved an OOF macro F1-score of 0.3451.
- Conventional class weighting did not consistently improve all classifiers.
- Classes 2, 4, 8, and 107 presented substantial classification difficulties.
- Class 102 showed relatively consistent recognition.
- Model performance varied considerably across independent wells.
- Generalization performance remained insufficient for operational deployment.

These findings motivated the subsequent investigation of sample representativeness, instrumental heterogeneity, and feature distribution shift.

### 6.4. Experimental Products

Repository directory: `protocolo_v4/sessao_13/`

The publication package contains 113 files:

- 94 CSV files, including the SHA-256 inventory.
- 13 PNG figures.
- 4 SVG figures.
- 1 experimental configuration JSON file.
- 1 requirements file.

The 21 trained pipelines and eight OOF prediction datasets are preserved separately in Google Drive.

---

## 7. Session 14 — Generalization and Performance Diagnostics

**Status:** Computational stage completed.  
**Date:** November 30, 2026.

### 7.1. Experimental Activities

- Sample representativeness across wells and classes.
- Sensor availability and instrumentation heterogeneity.
- Feature distribution shift.
- Feature ablation.
- Random-window versus well-independent cross-validation.
- Principal Component Analysis (PCA).
- Uniform Manifold Approximation and Projection (UMAP).
- K-means clustering.
- Consolidation of model improvement strategies.

### 7.2. Sample Representativeness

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

Effective well counts were estimated from sample concentration.

These estimates quantify how strongly the temporal windows of each class are concentrated in a limited number of wells. They should not be interpreted as statistically independent sample sizes.

### 7.3. Feature Ablation Results

| Feature configuration | XGBoost | Weighted XGBoost |
|---|---:|---:|
| All features | 0.2543 | 0.2752 |
| Statistical features only | 0.2695 | 0.2591 |
| Availability indicators only | 0.0881 | 0.0897 |
| Standard deviation and slope | 0.1784 | 0.1605 |
| Mean and percentiles | 0.2196 | 0.2276 |
| Temporal features and indicators | 0.1645 | 0.1613 |

Thirty new classifier fits were performed in the feature ablation experiments.

The results indicate that sensor availability alone provides insufficient information for reliable event classification. Nevertheless, instrumentation characteristics may contribute to learned patterns and affect generalization.

### 7.4. Partitioning Comparison

| Model | Well-independent Macro F1 | Random-window Macro F1 |
|---|---:|---:|
| XGBoost | 0.2543 | 0.9743 |
| Weighted XGBoost | 0.2752 | 0.9712 |

Random-window partitioning exhibited substantial sample dependence, with adjacent temporal overlap reaching 92.91%.

The considerable performance difference demonstrates the importance of evaluating classifiers using independent wells.

Random-window results are retained exclusively for methodological diagnosis and are not considered evidence of generalization to unseen wells.

### 7.5. Unsupervised Analysis

The unsupervised investigation included:

- 8,041 temporal
