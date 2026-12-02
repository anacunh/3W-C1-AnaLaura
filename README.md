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

- 8,041 temporal windows.
- 27 represented wells.
- Three feature configurations.
- Three PCA fits.
- Three UMAP fits.
- 42 K-means fits.
- 168 cluster association evaluations.

The analyses investigated whether the natural structure of the feature space was more strongly associated with event classes, individual wells, or instrumentation characteristics.

### 7.6. Main Scientific Findings

- Limited effective well-level representativeness.
- Substantial instrumentation differences across wells.
- Negative association between feature distribution shift and classifier performance.
- Limited effectiveness of feature removal alone.
- Greater association of natural clusters with wells and instrumentation than with event classes in the complete feature configuration.
- Substantial performance inflation under random-window partitioning.

These findings support the hypothesis that inter-well heterogeneity constitutes an important limitation of the classification task.

However, the analyses remain exploratory and do not establish isolated causal relationships.

### 7.7. Experimental Products

Repository directory: `protocolo_v4/sessao_14/`

The prepared publication package contains 135 files:

- 68 CSV files, including the SHA-256 inventory.
- 32 PNG figures.
- 32 SVG figures.
- 2 JSON files.
- 1 requirements file.

The 30 trained ablation pipelines and 15 Parquet files are preserved separately in Google Drive.

---

## 8. Session 15 — Feature Engineering and Model Improvement — V4-C1 Enhanced

**Status:** Computational stage completed.

### 8.1. Experimental Activities

- Recovery and verification of previous experimental protocols.
- Extreme-value and feature consistency assessment.
- Relative and temporal feature engineering.
- Construction of the individual V4-C1 Enhanced representation.
- Comparative evaluation of original and enhanced features.
- Moderate class weighting.
- Controlled class-well weighting.
- Robust normalization.
- Alternative missing-value treatment.
- Comparison of labeling scenarios.
- Independent binary classification.
- Hierarchical classification.
- Controlled hyperparameter optimization.
- Computational integrity assessment.

### 8.2. Enhanced Feature Matrix

| Indicator | Result |
|---|---:|
| Original temporal windows | 321,929 |
| Main scenario windows | 303,991 |
| Original predictors | 30 |
| New intrawindow features | 20 |
| New exploratory historical features | 25 |
| Total new features | 45 |
| Total potential predictors | 75 |
| Metadata columns | 9 |
| Total exported columns | 84 |
| Removed windows | 0 |
| Infinite feature values | 0 |

The Fold column is preserved exclusively as experimental metadata and is not included among the model predictors.

### 8.3. Feature Engineering

The enhanced representation includes:

- Intrawindow amplitude.
- Relative asymmetry.
- Relative dispersion.
- Trend direction.
- Historical mean differences.
- Relative mean differences.
- Relative standard deviation differences.
- Relative amplitude differences.
- Relative slope differences.

Historical references were restricted to preceding non-overlapping windows from the same source file.

Historical features remain exploratory pending confirmation of their suitability for the intended prediction workflow, including independence from label-dependent window selection.

### 8.4. Feature Distribution Stability

| Representation | Mean KS distance |
|---|---:|
| Original statistical features | 0.4408 |
| New C1 Enhanced features | 0.2034 |

The new features exhibited lower average marginal distribution shift across the investigated folds.

The reduction was approximately 53.9% relative to the original statistical representation.

However, improved marginal distribution stability did not translate into a substantial improvement in multiclass predictive performance.

### 8.5. Multiclass Improvement Experiments

| Strategy | Experiment | Mean Macro F1 |
|---|---|---:|
| Original weighted baseline | C1E01_XGB_BAL | 0.2752 |
| Enhanced feature representation | C1E05_XGB_BAL | 0.2759 |
| Moderate weighting | C1E01_MOD_CLASSE | 0.2433 |
| Alternative missing-value treatment | IMP03 | 0.2659 |
| Hierarchical classification | HIER_BIN04_ESP01 | 0.2119 |
| Hyperparameter optimization | OT04 | 0.2465 |

The enhanced representation produced a marginal improvement over the original weighted baseline.

The absolute improvement in mean macro F1 was approximately 0.0007.

This difference is descriptive and does not establish statistically significant superiority.

### 8.6. Moderate Class and Class-Well Weighting

Alternative weighting strategies were investigated to reduce excessive sample concentration.

The original balanced weighting produced relative effective sample sizes between approximately 1.12% and 5.65% of the corresponding training subsets.

Moderate class weighting increased these values to approximately 59.99–64.60%.

Moderate class-well weighting increased them to approximately 44.79–53.92%.

The moderate weighting strategies reduced weight concentration but did not consistently improve the primary multiclass performance metric.

Selected class-well-weighted configurations improved recognition of class 107, although this improvement was accompanied by performance deterioration in other classes.

Effective sample size estimates describe weight concentration and do not eliminate temporal dependence between overlapping windows.

### 8.7. Alternative Missing-Value Treatment

Four configurations were investigated using native XGBoost missing-value handling and robust normalization combined with median imputation.

| Experiment | Treatment | Mean Macro F1 |
|---|---|---:|
| IMP03 | Native missing-value handling with moderate class-well weighting | 0.2659 |
| IMP04 | Robust normalization and median imputation | 0.2506 |
| IMP02 | Native missing-value handling without availability indicators | 0.1927 |
| IMP01 | Native missing-value handling with availability indicators | 0.1927 |

IMP03 improved its corresponding reference configuration by approximately 0.0369 in mean macro F1.

Nevertheless, none of the alternative missing-value treatments surpassed the best global multiclass baseline.

### 8.8. Labeling Scenario Comparison

| Scenario | XGBoost Macro F1 | Weighted XGBoost Macro F1 |
|---|---:|---:|
| A — Without transients | 0.3848 | 0.4070 |
| B — Integrated transients | 0.3023 | 0.3034 |
| C — Independent transients | 0.2543 | 0.2752 |

The scenarios have different class definitions and sample compositions.

Consequently, their original multiclass metrics are not directly comparable as measurements of the same classification task.

A controlled comparison between scenarios B and C was additionally performed using 303,991 common windows and a common six-class evaluation space.

| Strategy | XGBoost | Weighted XGBoost |
|---|---:|---:|
| Trained directly in scenario B | 0.3014 | 0.2953 |
| Trained in scenario C and converted to B | 0.3345 | 0.3547 |

The controlled comparison suggests that preserving transient states as separate classes during training may benefit subsequent event classification after label aggregation.

Scenario C remains the main experimental scenario.

### 8.9. Independent Binary Classification

An independent binary classification strategy was evaluated to distinguish normal operating conditions from undesirable events.

| Binary class | Windows | Proportion (%) |
|---|---:|---:|
| Normal | 138,404 | 45.529 |
| Event | 165,587 | 54.471 |
| **Total** | **303,991** | **100.000** |

Four binary configurations were investigated and compared with binary predictions derived from existing multiclass classifiers.

| Experiment | Mean Binary Macro F1 | Event Recall | False Alarm Rate |
|---|---:|---:|---:|
| BIN04 | 0.5848 | 0.6812 | 0.4814 |
| BIN01 | 0.5269 | 0.6544 | 0.5596 |
| BIN03 | 0.5080 | 0.6804 | 0.6233 |
| BIN02 | 0.5064 | 0.6765 | 0.6242 |
| Weighted multiclass reference converted to binary | 0.4977 | 0.3166 | 0.2181 |
| Multiclass reference converted to binary | 0.4731 | 0.3158 | 0.2116 |

BIN04 achieved the highest mean binary macro F1-score among the investigated configurations.

### 8.10. BIN04 Performance

| Metric | Result |
|---|---:|
| Mean accuracy | 0.6700 |
| Mean balanced accuracy | 0.5999 |
| Mean binary macro F1 | 0.5848 |
| Mean event F1 | 0.6863 |
| Mean event precision | 0.7122 |
| Mean event recall | 0.6812 |
| Mean specificity | 0.5186 |
| Mean false alarm rate | 0.4814 |
| Mean missed-event rate | 0.3188 |
| Mean ROC-AUC | 0.5149 |
| OOF ROC-AUC | 0.6221 |
| OOF average precision | 0.6351 |
| OOF binary macro F1 | 0.6667 |

The independent binary classifier increased mean event recall by approximately 36.46 percentage points compared with the weighted multiclass reference converted to binary predictions.

However, this improvement was accompanied by a substantial increase in false alarms.

Exploratory decision thresholds of 0.3, 0.5, and 0.7 were evaluated. No definitive operational threshold was selected.

Binary and multiclass macro F1-scores represent different classification objectives and should not be directly compared.

### 8.11. Hierarchical Classification

A two-stage classification architecture was evaluated:

1. Detection of normal conditions versus undesirable events.
2. Identification of the event type using specialized multiclass classifiers.

Three specialist classifiers and six hierarchical configurations were investigated.

| Hierarchical configuration | Mean Macro F1 | OOF Macro F1 |
|---|---:|---:|
| HIER_BIN04_ESP01 | 0.2119 | 0.2468 |
| HIER_BIN04_ESP03 | 0.2096 | 0.3021 |
| HIER_BIN03_ESP03 | 0.2074 | 0.2710 |
| HIER_BIN03_ESP01 | 0.2017 | 0.1751 |
| HIER_BIN04_ESP02 | 0.2007 | 0.2498 |
| HIER_BIN03_ESP02 | 0.1817 | 0.1778 |

The best hierarchical configuration according to mean multiclass macro F1 was HIER_BIN04_ESP01.

Although hierarchical classification substantially improved event detection, it did not surpass the direct multiclass baseline according to the primary evaluation criterion.

The results indicate that detecting abnormal conditions and correctly identifying the corresponding event type represent distinct classification challenges.

### 8.12. Hyperparameter Optimization

Six regularized XGBoost configurations were evaluated through 18 new classifier fits.

The optimization investigated:

- Tree depth.
- Number of estimators.
- Learning rate.
- Minimum child weight.
- Row subsampling.
- Feature subsampling.
- L1 regularization.
- L2 regularization.
- Minimum loss reduction.

The best optimization experiment, OT04, achieved:

| Metric | Result |
|---|---:|
| Mean training macro F1 | 0.9659 |
| Mean validation macro F1 | 0.2465 |
| Training-validation gap | 0.7194 |
| OOF macro F1 | 0.2798 |

The substantial training-validation gap indicates persistent limitations in generalization, consistent with overfitting and distribution differences between wells.

The tested regularization strategies did not overcome the identified limitations.

### 8.13. Main Scientific Findings

- Feature engineering reduced marginal distribution differences but produced only marginal multiclass performance gains.
- Class-well weighting improved the representation and recognition of selected event classes.
- Alternative missing-value treatment did not consistently outperform median imputation.
- Preserving transient classes during training produced better results in the controlled six-class comparison.
- Independent binary classification substantially increased event detection.
- Higher event recall was accompanied by an increase in false alarms.
- Hierarchical classification did not overcome the limitations of event-type identification.
- The tested regularization and hyperparameter configurations did not resolve the generalization problem.

### 8.14. Experimental Products

Repository directory: `protocolo_v4/sessao_15/`

| Product | Quantity |
|---|---:|
| Newly trained models | 105 |
| Configurations with three folds | 35 |
| Audited computational products | 494 |
| CSV files in the audited inventory | 249 |
| Joblib files | 105 |
| Parquet files | 48 |
| JSON files | 11 |
| PNG figures | 40 |
| SVG figures | 40 |
| Requirements files | 1 |

The complete audited computational products occupy approximately 641.88 MB.

The prepared publication package contains 342 files:

- 250 CSV files, including the generated SHA-256 inventory.
- 40 PNG figures.
- 40 SVG figures.
- 11 JSON files.
- 1 requirements file.

The publication ZIP package occupies approximately 6.26 MB.

Trained models and Parquet datasets are preserved separately in Google Drive.

### 8.15. Experimental Decisions

- The official shared V4 protocol remains unchanged.
- V4-C1 Enhanced remains an individual experimental extension.
- Scenario C remains the main multiclass scenario.
- Historical features remain exploratory.
- BIN04 remains a candidate for independent event detection.
- No definitive multiclass classifier has been selected.
- External validation and independent test data remain preserved.

---

## 9. Session 16 — Deep Learning — V4-C1 Temporal

**Status:** Computational stage completed.  
**Completion Date:** December 2, 2026.

### 9.1. Objective

Investigate whether supervised Deep Learning architectures can improve undesirable event classification and generalization by learning directly from the original multivariate temporal signals.

Unlike conventional classifiers based on aggregated statistical attributes, temporal neural networks receive sequences of sensor measurements, allowing the investigation of local temporal patterns, sequential dependencies, and multiscale signal characteristics.

### 9.2. Recovery of Original Temporal Signals

The original temporal signals were recovered from the official Petrobras 3W repository.

| Indicator | Result |
|---|---:|
| Expected original files | 447 |
| Recovered original files | 447 |
| Missing files | 0 |
| Ambiguous files | 0 |
| Files with recovery errors | 0 |
| Represented wells | 27 |
| Associated temporal windows | 303,991 |
| Recovered data volume | 238.87 MB |

The source provenance and Git file integrity were recorded.

Recovered signals were preserved in Google Drive to support subsequent experiments and avoid unnecessary repeated downloads.

### 9.3. Temporal and Numerical Equivalence Audit

The recovered signals were compared with the original V4 statistical feature matrix.

| Verification | Result |
|---|---:|
| Audited original files | 447 |
| Valid temporal windows | 303,991 |
| Statistical feature comparisons | 7,599,775 |
| Sensor availability comparisons | 1,519,955 |
| Statistical feature divergences | 0 |
| Sensor availability divergences | 0 |
| Label divergences | 0 |
| Sensor count divergences | 0 |
| Removed windows | 0 |

All 25 statistical attributes and five instrumental availability indicators were equivalent to the corresponding V4 products according to the implemented numerical checks.

This audit established the consistency of the recovered temporal data with the statistical experiments conducted previously.

### 9.4. Temporal Tensor Construction

The main temporal tensor was constructed using the following dimensions:

| Component | Dimensions |
|---|---|
| Original temporal tensor | (303991, 100, 5) |
| Instrumentation mask | (303991, 5) |
| Encoded labels | (303991,) |
| Official fold identifiers | (303991,) |

Each temporal window consists of 100 consecutive samples from five selected sensors.

The original temporal tensor contains 151,995,500 potential sensor values.

The tensor was exported using the float32 numerical representation.

The four primary NPY products occupy approximately 612.24 MB.

### 9.5. Sensor Availability

| Sensor | Available windows | Availability (%) |
|---|---:|---:|
| P-TPT | 247,391 | 81.38 |
| T-TPT | 244,328 | 80.37 |
| P-ANULAR | 234,797 | 77.24 |
| P-JUS-CKGL | 197,766 | 65.06 |
| P-MON-CKP | 212,398 | 69.87 |

Instrumentation masks were preserved to distinguish unavailable measurements from valid numerical values after preprocessing.

No windows were removed during tensor construction.

### 9.6. Temporal Input Representations

Two temporal representations were investigated.

| Representation | Description | Samples | Channels |
|---|---|---:|---:|
| DL01 | Robustly normalized signals and instrumentation masks | 100 | 10 |
| DL02 | Robustly normalized signals, relative temporal components, and instrumentation masks | 100 | 15 |

DL01 preserves normalized signal magnitudes and sensor availability information.

DL02 additionally incorporates relative temporal components to investigate whether local signal variations can improve generalization across wells.

Robust normalization parameters were estimated exclusively from the corresponding training subsets.

Unavailable transformed measurements were represented using zero-filled inputs together with explicit instrumentation masks.

Twenty-four sampled transformation audits were performed without identifying NaN values, infinite values, mask inconsistencies, or incorrectly filled unavailable measurements.

### 9.7. Internal Validation and Early Stopping

The official evaluation folds were preserved.

An additional internal validation subset was constructed exclusively from the 18 training wells of each official fold.

| Component | Wells per fold |
|---|---:|
| Internal training | 14 |
| Internal validation | 4 |
| Official fold evaluation | 9 |

All eight classes were represented in each internal training and internal validation subset.

| Fold | Internal training windows | Internal validation windows | Official evaluation windows |
|---|---:|---:|---:|
| 1 | 147,076 | 43,605 | 113,310 |
| 2 | 124,906 | 97,957 | 81,128 |
| 3 | 161,452 | 32,986 | 109,553 |

There was no overlap of wells or source files between the corresponding experimental subsets.

The neural network training procedure consisted of:

1. Estimation of preprocessing parameters from internal training data.
2. Training using the internal training subset.
3. Monitoring of the corresponding internal validation subset.
4. Selection and restoration of the best recorded weights.
5. Reinitialization and refitting using the complete official training subset.
6. Evaluation using the nine previously unseen wells of the corresponding official fold.
7. Storage of model checkpoints, histories, predictions, and evaluation metrics.

The official evaluation fold was not used to determine the number of training epochs.

### 9.8. Training Configuration

| Parameter | Configuration |
|---|---|
| Random seed | 42 |
| Initial maximum epochs | 200 |
| Early Stopping patience | 15 |
| Number of official folds | 3 |
| Temporal representations | 2 |
| Output classes | 8 |
| Sample weighting | Moderate class-well weighting |
| Minimum sample weight | 0.25 |
| Maximum sample weight | 10.0 |
| Mean sample weight | 1.0 |

Weights were calculated exclusively from the corresponding training subsets.

The CNN used internal validation loss as the Early Stopping criterion.

The LSTM and compact InceptionTime used internal validation macro F1 as the Early Stopping criterion.

This methodological difference is explicitly retained in the experimental records and must be considered when comparing architectures.

### 9.9. CNN 1D

One-dimensional convolutional neural networks were investigated to evaluate the recognition of local temporal patterns in multivariate sensor measurements.

Both DL01 and DL02 were evaluated across the three official folds.

| Experiment | Trainable model size (total parameters) | Mean Macro F1 | OOF Macro F1 |
|---|---:|---:|---:|
| CNN_DL01 | 27,752 | 0.2390 | 0.2027 |
| CNN_DL02 | 28,872 | 0.2680 | 0.2735 |

The best recorded epoch according to internal validation loss was the first epoch in all six CNN experiments.

CNN_DL02 achieved the highest mean macro F1 among the temporal architectures evaluated in Session 16.

The incorporation of relative temporal components improved the CNN mean macro F1 by approximately 0.0290.

However, this improvement does not establish that the same representation will benefit other neural network architectures.

### 9.10. Long Short-Term Memory — LSTM

LSTM networks were investigated to evaluate the potential contribution of sequential dependencies within temporal windows.

The implemented architecture includes:

- An LSTM layer with 32 units.
- A dense layer with 32 units.
- Dropout regularization.
- L2 regularization.
- Gradient clipping.
- An eight-class classification output.

| Parameter | Configuration |
|---|---:|
| LSTM units | 32 |
| Dense units | 32 |
| LSTM output dropout | 0.25 |
| Final dropout | 0.30 |
| L2 regularization | 0.0001 |
| Learning rate | 0.0003 |
| Batch size | 512 |
| Gradient clipnorm | 1.0 |

| Experiment | Parameters | Mean Macro F1 | OOF Macro F1 |
|---|---:|---:|---:|
| LSTM_DL01 | 6,824 | 0.1485 | 0.1412 |
| LSTM_DL02 | 7,464 | 0.2075 | 0.2382 |

The best epochs selected through internal validation macro F1 were:

| Representation | Fold 1 | Fold 2 | Fold 3 |
|---|---:|---:|---:|
| DL01 | 8 | 23 | 6 |
| DL02 | 2 | 3 | 9 |

LSTM_DL02 outperformed LSTM_DL01 according to the primary multiclass evaluation criterion.

Nevertheless, neither configuration surpassed the conventional XGBoost reference or the best CNN configuration.

LSTM_DL01 achieved relatively high event detection recall, but its false alarm rate was also substantially elevated.

### 9.11. Compact InceptionTime

A compact InceptionTime-inspired architecture was implemented to investigate temporal patterns at different scales.

The architecture incorporates parallel convolutional branches with different kernel sizes, bottleneck transformations, residual connections, and regularization.

The implemented model is a single compact network rather than the complete original InceptionTime ensemble.

| Parameter | Configuration |
|---|---|
| Inception modules | 3 |
| Filters per convolutional branch | 16 |
| Kernel sizes | 10, 20, and 40 |
| Bottleneck filters | 16 |
| Residual connection | Enabled |
| Batch normalization | Enabled |
| Module dropout | 0.15 |
| Final dropout | 0.30 |
| Dense units | 32 |
| L2 regularization | 0.0001 |
| Learning rate | 0.0003 |
| Batch size | 512 |
| Ensemble | Not used |

| Experiment | Mean Macro F1 | OOF Macro F1 |
|---|---:|---:|
| INC_DL01 | 0.2584 | 0.2445 |
| INC_DL02 | 0.1677 | 0.1201 |

The best epochs selected through internal validation macro F1 were:

| Representation | Fold 1 | Fold 2 | Fold 3 |
|---|---:|---:|---:|
| DL01 | 1 | 33 | 31 |
| DL02 | 1 | 31 | 27 |

INC_DL01 achieved the best mean macro F1 among the InceptionTime configurations.

The addition of relative temporal components did not improve InceptionTime performance under the investigated experimental conditions.

The total execution time of the InceptionTime experiment was approximately 90.89 minutes.

### 9.12. Comparative Performance of Temporal Models

| Experiment | Accuracy | Balanced Accuracy | Macro F1 | Macro F1 SD | Worst Fold F1 | MCC |
|---|---:|---:|---:|---:|---:|---:|
| CNN_DL02 | 0.4859 | 0.3087 | 0.2680 | 0.0506 | 0.2333 | 0.2712 |
| INC_DL01 | 0.4958 | 0.2852 | 0.2584 | 0.1136 | 0.1646 | 0.2777 |
| CNN_DL01 | 0.4593 | 0.2930 | 0.2390 | 0.1397 | 0.0961 | 0.2209 |
| LSTM_DL02 | 0.3889 | 0.2238 | 0.2075 | 0.0659 | 0.1331 | 0.0627 |
| INC_DL02 | 0.2192 | 0.2096 | 0.1677 | 0.1341 | 0.0194 | -0.0614 |
| LSTM_DL01 | 0.2810 | 0.2254 | 0.1485 | 0.0376 | 0.1103 | 0.1234 |

CNN_DL02 achieved the highest mean macro F1 and the best worst-fold performance among the investigated temporal architectures.

INC_DL01 achieved the highest mean MCC and mean accuracy among these temporal configurations.

The differences between evaluation criteria demonstrate that no single metric fully describes classifier behavior.

### 9.13. Generalization Across Official Folds

| Experiment | Fold 1 | Fold 2 | Fold 3 |
|---|---:|---:|---:|
| CNN_DL02 | 0.3260 | 0.2447 | 0.2333 |
| INC_DL01 | 0.3847 | 0.2258 | 0.1646 |
| CNN_DL01 | 0.3754 | 0.2456 | 0.0961 |
| LSTM_DL02 | 0.2585 | 0.2308 | 0.1331 |
| INC_DL02 | 0.0194 | 0.2803 | 0.2034 |
| LSTM_DL01 | 0.1496 | 0.1855 | 0.1103 |

The results reveal substantial variability between independent evaluation folds.

CNN_DL02 exhibited comparatively consistent performance across the three folds.

However, the overall classification performance remained limited.

### 9.14. Mean Recall by Original Class

| Experiment | 0 | 2 | 4 | 8 | 102 | 107 | 108 | 109 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| CNN_DL01 | 0.6761 | 0.0238 | 0.0000 | 0.0316 | 0.7077 | 0.0000 | 0.5152 | 0.3899 |
| CNN_DL02 | 0.6364 | 0.0000 | 0.0000 | 0.0348 | 0.8545 | 0.0000 | 0.8749 | 0.0694 |
| LSTM_DL01 | 0.2787 | 0.0000 | 0.0000 | 0.0134 | 0.6721 | 0.1168 | 0.5203 | 0.2021 |
| LSTM_DL02 | 0.5518 | 0.0000 | 0.0782 | 0.0412 | 0.8740 | 0.0000 | 0.2387 | 0.0063 |
| INC_DL01 | 0.6375 | 0.0000 | 0.3333 | 0.0745 | 0.3886 | 0.1847 | 0.6577 | 0.0051 |
| INC_DL02 | 0.3149 | 0.0513 | 0.0104 | 0.0897 | 0.6033 | 0.0000 | 0.5490 | 0.0581 |

The temporal models exhibited heterogeneous classification performance across event classes.

CNN_DL02 achieved relatively high recall for classes 102 and 108 but failed to correctly identify classes 2, 4, and 107.

INC_DL01 improved recognition of classes 4 and 107 relative to several other temporal configurations, although its overall mean macro F1 remained below the best reference.

These differences motivate class-specific interpretability and robustness analyses.

### 9.15. Event Detection and False Alarms

| Experiment | Event Recall | Missed-event Rate | False Alarm Rate |
|---|---:|---:|---:|
| CNN_DL02 | 0.4538 | 0.5462 | 0.3636 |
| INC_DL01 | 0.4813 | 0.5187 | 0.3625 |
| CNN_DL01 | 0.4344 | 0.5656 | 0.3239 |
| LSTM_DL02 | 0.4149 | 0.5851 | 0.4482 |
| INC_DL02 | 0.3676 | 0.6324 | 0.6851 |
| LSTM_DL01 | 0.7237 | 0.2763 | 0.7213 |

LSTM_DL01 achieved the highest mean event detection recall among the temporal configurations.

Nevertheless, approximately 72.13% of normal windows were incorrectly classified as event windows on average across folds.

The results emphasize the importance of jointly evaluating event detection, false alarms, and correct event-type identification.

High event recall alone does not establish adequate operational performance.

### 9.16. Out-of-Fold Performance

| Experiment | OOF Accuracy | OOF Balanced Accuracy | OOF Macro F1 |
|---|---:|---:|---:|
| CNN_DL01 | 0.4997 | 0.2931 | 0.2027 |
| CNN_DL02 | 0.4998 | 0.3272 | 0.2735 |
| LSTM_DL01 | 0.2654 | 0.2516 | 0.1412 |
| LSTM_DL02 | 0.3958 | 0.2645 | 0.2382 |
| INC_DL01 | 0.5098 | 0.2937 | 0.2445 |
| INC_DL02 | 0.2050 | 0.1635 | 0.1201 |

Each temporal configuration produced OOF predictions for all 303,991 eligible windows.

The OOF predictions were generated by models for which the corresponding evaluation wells were excluded from training.

OOF metrics are complementary to the arithmetic mean of the official fold metrics and are not used to retrospectively redefine the primary ranking criterion.

### 9.17. Learning Curve and Early Stopping Audit

The training histories were consolidated to investigate convergence, overfitting, and consistency in the selection of training epochs.

| Audit component | Result |
|---|---:|
| Architectures evaluated | 3 |
| Temporal configurations | 6 |
| Official fold evaluations | 18 |
| Internal training histories | 18 |
| Final refitting histories | 18 |
| Total audited histories | 36 |
| Epoch selection divergences | 0 |
| Incorrect refitting epoch counts | 0 |

The recorded best epochs were independently recalculated from the saved training histories according to the corresponding monitoring criterion.

No inconsistencies were identified.

### 9.18. Training and Generalization Diagnostics

| Experiment | Refitting Training F1 | Evaluation F1 | F1 Gap |
|---|---:|---:|---:|
| CNN_DL02 | 0.6895 | 0.2680 | 0.4214 |
| INC_DL01 | 0.6995 | 0.2584 | 0.4411 |
| CNN_DL01 | 0.6601 | 0.2390 | 0.4211 |
| LSTM_DL02 | 0.6224 | 0.2075 | 0.4149 |
| INC_DL02 | 0.7343 | 0.1677 | 0.5666 |
| LSTM_DL01 | 0.7202 | 0.1485 | 0.5717 |

The reported training values correspond to the recorded macro F1 at the final refitting epoch.

All investigated temporal configurations exhibited substantially higher training performance than performance on previously unseen wells.

The learning curves frequently exhibited decreasing training loss and increasing internal validation loss, indicating persistent limitations consistent with overfitting.

Early Stopping prevented unnecessary continuation of training but did not resolve the underlying generalization problem.

The observed differences may also reflect inter-well distribution shift, unequal class representation, instrumentation heterogeneity, and temporal sample dependence.

### 9.19. Computational Integrity Assessment

| Product | Quantity |
|---|---:|
| Temporal architectures | 3 |
| Experimental configurations | 6 |
| Internal model trainings | 18 |
| Final model refits | 18 |
| Keras model files | 36 |
| JSON checkpoints | 36 |
| Training histories | 36 |
| Individual fold prediction files | 18 |
| OOF prediction datasets | 6 |
| Audited Parquet files | 27 |
| Verified NPY tensor products | 4 |
| Total inventoried products | 327 |

All six OOF prediction datasets passed the identifier and real-label consistency checks.

The four temporal tensor products passed SHA-256 integrity verification.

The structural integrity checks of the saved model files were successfully completed.

No additional model training was performed during the final computational audit.

### 9.20. Experimental Products

Prepared repository directory: `protocolo_v4/sessao_16/`

| File format | Quantity |
|---|---:|
| CSV | 140 |
| JSON | 46 |
| Keras | 36 |
| NPY | 4 |
| NPZ | 2 |
| Parquet | 27 |
| PNG | 35 |
| SVG | 35 |
| TXT | 2 |
| **Total** | **327** |

The audited computational products occupy approximately 910.57 MB.

The prepared GitHub publication package contains 259 files:

- 141 CSV files, including the generated SHA-256 inventory.
- 46 JSON files.
- 35 PNG figures.
- 35 SVG figures.
- 2 TXT files.

The publication ZIP package occupies approximately 4.72 MB.

Publication package:

`16_Deep_Learning_V4_C1.zip`

Large temporal tensors, trained models, internal partition products, and Parquet prediction datasets are preserved separately in Google Drive.

### 9.21. Main Scientific Findings

- The original temporal signals were successfully recovered and verified against the statistical feature matrix.
- Two reproducible temporal representations were developed.
- Relative temporal components improved the investigated CNN and LSTM configurations but did not improve the compact InceptionTime configuration.
- CNN_DL02 achieved the highest mean macro F1 among the temporal models.
- INC_DL01 exhibited complementary class recognition characteristics.
- More complex temporal architectures did not consistently provide better generalization.
- Substantial training-evaluation gaps persisted across all investigated architectures.
- Early Stopping and regularization were insufficient to overcome inter-well generalization limitations.
- The best conventional reference remained superior according to the primary mean multiclass macro F1 criterion.
- Current results remain insufficient for operational deployment.

### 9.22. Experimental Decisions

- V4-C1 Temporal remains an individual experimental representation.
- The official V4 partitioning remains unchanged.
- Scenario C remains the primary multiclass scenario.
- XGBoost Enhanced Ponderado remains the best conventional reference according to mean macro F1.
- CNN_DL02 remains the leading temporal candidate.
- Complementary temporal configurations may be investigated during interpretability and robustness analyses.
- No final classifier has been selected.
- External validation and independent test datasets remain preserved.

---

## 10. Consolidated Preliminary Model Comparison

The following ranking consolidates the principal conventional references and temporal architectures evaluated under scenario C.

The ranking uses mean multiclass macro F1 across the three official well-independent folds.

| Rank | Model | Architecture | Mean Macro F1 |
|---:|---|---|---:|
| 1 | Weighted Enhanced XGBoost | Conventional ML | 0.2759 |
| 2 | Weighted XGBoost | Conventional ML | 0.2752 |
| 3 | KNN | Conventional ML | 0.2701 |
| 4 | Logistic Regression | Conventional ML | 0.2695 |
| 5 | CNN_DL02 | CNN 1D | 0.2680 |
| 6 | INC_DL01 | Compact InceptionTime | 0.2584 |
| 7 | XGBoost | Conventional ML | 0.2543 |
| 8 | Weighted Logistic Regression | Conventional ML | 0.2531 |
| 9 | CNN_DL01 | CNN 1D | 0.2390 |
| 10 | Random Forest | Conventional ML | 0.2170 |
| 11 | Weighted Random Forest | Conventional ML | 0.2081 |
| 12 | LSTM_DL02 | LSTM | 0.2075 |
| 13 | INC_DL02 | Compact InceptionTime | 0.1677 |
| 14 | LSTM_DL01 | LSTM | 0.1485 |
| 15 | Dummy Classifier | Reference baseline | 0.0398 |

This consolidated ranking is not an exhaustive listing of every exploratory configuration investigated in Sessions 14 and 15.

### 10.1. Current Experimental Candidates

| Candidate | Intended investigation | Preliminary result |
|---|---|---:|
| C1E05_XGB_BAL | Enhanced multiclass classification | Macro F1: 0.2759 |
| C1E01_XGB_BAL | Original weighted multiclass reference | Macro F1: 0.2752 |
| CNN_DL02 | Temporal multiclass classification | Macro F1: 0.2680 |
| INC_DL01 | Multiscale temporal classification | Macro F1: 0.2584 |
| BIN04 | Independent binary event detection | Binary Macro F1: 0.5848 |

These models represent preliminary candidates rather than definitive selected classifiers.

Binary and multiclass results must be interpreted separately.

The leading multiclass models remain close according to the primary evaluation metric, and their descriptive differences do not establish statistically significant superiority.

### 10.2. Current Scientific Interpretation

The completed experiments demonstrate that increasing model complexity alone does not necessarily improve generalization across independent wells.

The combined evidence from class representativeness, feature distribution analysis, unsupervised clustering, partitioning comparisons, feature engineering, and neural network learning curves suggests that the principal challenge involves learning transferable event-related patterns rather than patterns associated with individual wells.

The main limitations currently identified are:

- Limited independent well-level representation.
- Unequal class distribution across wells.
- Temporal dependence between overlapping windows.
- Instrumentation heterogeneity.
- Missing sensor measurements.
- Inter-well feature distribution shift.
- Persistent training-evaluation performance gaps.
- Difficulties in minority-class recognition.
- Trade-offs between event detection and false alarms.

The relative contributions of these factors have not yet been fully isolated.

Subsequent interpretability and robustness analyses will investigate these hypotheses in greater detail.

---

## 11. Session 17 — Explainable Artificial Intelligence

**Status:** Planned.

### 11.1. Objective

Investigate the statistical, instrumental, and temporal characteristics associated with the predictions of conventional Machine Learning and Deep Learning models.

Interpretability will be used to investigate successful classifications, systematic classification errors, and potential dependencies on well-specific or instrumentation-related patterns.

### 11.2. Planned Methods

- SHAP — SHapley Additive exPlanations.
- Temporal saliency maps.
- Integrated Gradients.
- Grad-CAM 1D, where applicable.
- Global feature importance.
- Class-specific feature importance.
- Sensor-level contribution analysis.
- Temporal contribution analysis.
- Correct and incorrect prediction analysis.
- Physical interpretation of model behavior.

### 11.3. Planned Investigations

- Identification of influential statistical and temporal attributes.
- Investigation of sensor contributions to model predictions.
- Assessment of potential dependencies on instrumental availability.
- Comparison of explanations across correctly and incorrectly classified windows.
- Investigation of systematic errors involving critical event classes.
- Assessment of temporal regions associated with neural network predictions.
- Comparison of conventional and temporal model explanations.

Interpretability analyses will be conducted using verified experimental products.

Explanations of incorrect predictions will be distinguished from explanations of successful event recognition.

Model attribution results will not be interpreted as direct evidence of physical causality.

---

## 12. Session 18 — Robustness, Synthetic Data, and Predictive Uncertainty

**Status:** Planned.

### 12.1. Objective

Investigate whether alternative training conditions, controlled synthetic samples, instrumentation sensitivity analysis, and probability calibration can improve model robustness and predictive reliability.

### 12.2. Planned Experimental Activities

- Controlled synthetic data experiments.
- Minority-class representativeness assessment.
- Investigation of complementary event representations.
- Missing-sensor robustness.
- Instrumentation sensitivity.
- Controlled sensitivity analysis.
- Probability calibration.
- Decision-threshold assessment.
- Predictive uncertainty.
- Confidence and reliability analysis.
- Evaluation of event detection and false alarm trade-offs.

Synthetic samples will be restricted to experimental training subsets.

Synthetic data will not be incorporated into the external validation or independent test datasets.

Any fitted calibration parameters or optimized decision thresholds must be estimated without accessing the independent test set.

The objective is to investigate genuine improvements in robustness and generalization rather than artificial performance inflation.

---

## 13. Session 19 — Final Independent Evaluation

**Status:** Planned.

### 13.1. Objective

Consolidate the completed experiments and evaluate selected model configurations using the preserved external validation and independent test datasets.

### 13.2. Planned Experimental Activities

- Consolidation of conventional Machine Learning results.
- Consolidation of Deep Learning results.
- Consolidation of interpretability analyses.
- Consolidation of robustness and uncertainty analyses.
- Verification of external class and sensor coverage.
- External validation.
- Final model selection according to predefined criteria.
- Model configuration and preprocessing freezing.
- Independent test evaluation.
- Final confusion matrices.
- Class-level performance assessment.
- Well-level performance assessment.
- Scientific discussion of methodological limitations.
- Final computational integrity assessment.
- Final reproducibility assessment.
- Preparation of final scientific presentation materials.

The independent test set will not be used for model selection, hyperparameter optimization, preprocessing estimation, probability calibration, or decision-threshold adjustment.

The final assessment will report model performance and limitations regardless of whether the investigated approaches achieve substantial predictive improvements.

---

## 14. Experimental Integrity and Methodological Principles

The following principles are maintained throughout the project:

- Official well-independent V4 partitioning is preserved.
- Original labels are preserved.
- Training and evaluation wells remain independent within each official fold.
- Deep Learning internal validation subsets are derived exclusively from official training wells.
- Official evaluation folds are not used for Early Stopping.
- Fitted preprocessing parameters are estimated exclusively from training data.
- Class and sample weights are calculated from training subsets.
- Well identifiers are not used as predictive features.
- Fold identifiers are not used as predictive features.
- Random-window results are used exclusively for diagnostic purposes.
- Historical features remain subject to additional methodological assessment.
- Synthetic samples will be restricted to training experiments.
- External validation and independent test sets have not been accessed during the completed experiments.
- No final classifier has been selected.
- Current predictive performance remains preliminary.
- Unsuccessful experiments are retained for scientific transparency.
- Model complexity is not considered evidence of predictive superiority.
- Interpretability results will not be interpreted as direct physical causality.
- Computational integrity and predictive adequacy are treated as distinct evaluation criteria.

---

## 15. Reproducibility and Computational Environment

### 15.1. Reproducibility Strategy

Experimental notebooks, configuration files, tables, figures, protocols, and computational dependencies are organized by session.

The experimental workflow includes:

- Fixed random seeds.
- Reproducible experimental partitions.
- Explicit model configurations.
- Source provenance registration.
- Training and evaluation records.
- Individual experimental checkpoints.
- Training history preservation.
- Model configuration registration.
- Out-of-fold prediction preservation.
- Computational dependency registration.
- SHA-256 inventories for product integrity verification.
- PNG figures for visualization.
- SVG figures for scientific publication and editing.

Random seeds and recorded computational dependencies improve reproducibility but do not guarantee bitwise-identical model training across different hardware or software environments.

### 15.2. Recorded Computational Environment

The following versions were recorded during the final computational audit of Session 16.

| Dependency | Version |
|---|---|
| Python | 3.13.18 |
| NumPy | 2.4.6 |
| Pandas | 2.2.3 |
| SciPy | 1.16.3 |
| Scikit-learn | 1.6.1 |
| TensorFlow | 2.21.0 |
| Keras | 3.13.2 |
| XGBoost | 3.4.1 |
| PyArrow | 23.0.1 |
| Matplotlib | 3.10.0 |
| Joblib | 1.6.0 |
| TQDM | 4.67.3 |

### 15.3. Computational Infrastructure

The experimental workflow was developed primarily using Google Colaboratory.

GPU acceleration was used for neural network training.

Computational audits, result recovery, table generation, and publication package preparation were conducted without requiring GPU acceleration.

Intermediate checkpoints and persistent storage were implemented to support experimental recovery after runtime interruptions.

### 15.4. Data and Model Storage

Large computational products are preserved separately in Google Drive.

These products include:

- Original temporal signals.
- Statistical feature matrices.
- Enhanced feature matrices.
- Multivariate temporal tensors.
- Trained conventional pipelines.
- Trained Keras models.
- Parquet prediction datasets.
- Internal partition and preprocessing arrays.

The GitHub publication packages prioritize lightweight scientific and reproducibility products, including tables, figures, experimental protocols, and computational inventories.

---

## 16. Repository Organization

Experimental products are organized chronologically according to the corresponding research sessions.

The following directory structure represents the existing and intended organization of the advanced V4 experiments.

`protocolo_v4/`

- `sessao_13/` — Baseline classifiers and class weighting.
- `sessao_14/` — Generalization and performance diagnostics.
- `sessao_15/` — Feature engineering and model improvement.
- `sessao_16/` — Deep Learning and temporal classification.
- `sessao_17/` — Explainable Artificial Intelligence (planned).
- `sessao_18/` — Robustness and predictive uncertainty (planned).
- `sessao_19/` — Final independent evaluation (planned).

The complete computational products are preserved in Google Drive, while the corresponding publication packages support repository documentation and scientific reproducibility.

---

## 17. Current Limitations

Despite the methodological and computational advances achieved, the classification models continue to exhibit substantial limitations.

The main challenges include:

1. Limited representation of several event classes across independent wells.
2. High concentration of temporal windows within a small number of wells.
3. Differences in sensor availability and operating conditions.
4. Dependence between temporally overlapping windows.
5. Persistent overfitting and limited inter-well generalization.
6. Low recall for selected undesirable event classes.
7. Elevated false alarm rates in configurations with higher event detection recall.
8. Limited improvement from the investigated feature engineering strategies.
9. Limited improvement from the investigated hyperparameter configurations.
10. Lack of consistent superiority of the evaluated Deep Learning architectures.
11. Differences in Early Stopping criteria and training configurations across architectures.
12. Absence of final external validation and independent test results.
13. Pending verification of the operational suitability of exploratory historical features.
14. Uncertainty associated with performance comparisons based on three official folds.

These limitations motivate the remaining interpretability, robustness, and independent evaluation stages.

The current results do not support operational deployment of the investigated classifiers.

---

## 18. Project Progress

### 18.1. Session Status

| Stage | Status |
|---|---|
| Sessions 01–10 — Initial project development and protocol preparation | Completed |
| Session 11 — Feature extraction | Completed |
| Session 12 — Class eligibility and experimental scenarios | Completed |
| Session 13 — Baseline classifiers | Completed |
| Session 14 — Generalization diagnostics | Computationally completed |
| Session 15 — Feature engineering and model improvement | Computationally completed |
| Session 16 — Deep Learning | Computationally completed |
| Session 17 — Explainable Artificial Intelligence and saliency maps | Planned |
| Session 18 — Robustness, synthetic data, and uncertainty | Planned |
| Session 19 — Final independent evaluation | Planned |

### 18.2. Overall Computational Progress

| Indicator | Result |
|---|---:|
| Planned sessions | 19 |
| Computationally completed sessions | 16 |
| Remaining sessions | 3 |
| Computational progress | 84.21% |

This percentage represents the number of completed computational sessions rather than computational effort, predictive performance, or final scientific completion.

### 18.3. Current Project Status

- Official V4 experimental protocol preserved.
- Conventional Machine Learning experiments completed.
- Generalization diagnostics completed.
- Enhanced feature engineering experiments completed.
- Independent binary classification experiments completed.
- Hierarchical classification experiments completed.
- Controlled hyperparameter optimization completed.
- Temporal tensor construction completed.
- CNN 1D experiments completed.
- LSTM experiments completed.
- Compact InceptionTime experiments completed.
- Learning curve audits completed.
- Session 16 computational integrity assessment completed.
- Session 16 publication package prepared.
- Explainable Artificial Intelligence experiments pending.
- Robustness and uncertainty experiments pending.
- External validation pending.
- Final model selection pending.
- Independent test evaluation pending.

**Current stage:** Completion of Session 16 documentation and publication, followed by preparation for Session 17.

**Best preliminary multiclass reference:** Weighted Enhanced XGBoost — Mean Macro F1: 0.2759.

**Best preliminary temporal model:** CNN_DL02 — Mean Macro F1: 0.2680.

**Best preliminary independent binary detector:** BIN04 — Mean Binary Macro F1: 0.5848.

**Final model:** Not selected.

**Independent test performance:** Not evaluated.

---

## 19. Scientific and Academic Context

This repository documents the individual C1 research workflow developed within the graduate course Special Topics in Processing — Artificial Intelligence at the Federal University of Pará.

The individual experimental representations and complementary investigations are maintained separately from the official shared V4 protocol.

The project emphasizes methodological consistency, transparent reporting, reproducibility, and critical assessment of model generalization.

The preservation of unsuccessful experiments, computational diagnostics, and methodological limitations constitutes an integral part of the scientific investigation.

The final conclusions will be established after completing interpretability, robustness, external validation, and independent test evaluation.

---

**Project:** 3W-C1 — Machine Learning for Undesirable Event Classification in Offshore Wells

**Author:** Ana Laura Ribeiro da Cunha

**Institution:** Federal University of Pará (UFPA)

**Graduate Program:** Geophysics

**Academic Period:** 2026.2

**Last Update:** December 2, 2026

**Project Status:** In development — 16 of 19 computational sessions completed.
