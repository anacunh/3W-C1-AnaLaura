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
- Develop strategies to improve model generalization.
- Investigate Deep Learning architectures.
- Apply Explainable Artificial Intelligence (XAI).
- Generate temporal saliency maps and sensor-level explanations.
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
- No source-file overlap between training and validation.
- Random seed: 42.

### Individual Experimental Extension

V4-C1 Enhanced is an individual feature representation developed exclusively for the C1 project.

This experimental extension preserves the official V4 partitioning, original labels and shared methodological protocol.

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
| Window overlap | 50% |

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

Preprocessing transformations requiring fitted parameters were adjusted exclusively on the training subset of each fold.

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

The reported metrics correspond to the mean performance across three well-independent folds.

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

Thirty new classifier fits were performed in the feature ablation experiments.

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

The 30 trained ablation pipelines and 15 Parquet files are preserved separately in Google Drive.

## 8. Session 15 — Feature Engineering and Model Improvement — V4-C1 Enhanced

**Status:** Computational stage completed.

### Experimental Activities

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

### Enhanced Feature Matrix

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

### Feature Engineering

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

### Feature Distribution Stability

| Representation | Mean KS distance |
|---|---:|
| Original statistical features | 0.4408 |
| New C1 Enhanced features | 0.2034 |

The new features exhibited lower average marginal distribution shift across the investigated folds. However, this finding did not translate into a substantial improvement in multiclass predictive performance.

### Multiclass Improvement Experiments

| Strategy | Experiment | Mean Macro F1 |
|---|---|---:|
| Original weighted baseline | C1E01_XGB_BAL | 0.2752 |
| Enhanced feature representation | C1E05_XGB_BAL | 0.2759 |
| Moderate weighting | C1E01_MOD_CLASSE | 0.2433 |
| Alternative imputation | IMP03 | 0.2659 |
| Hierarchical classification | HIER_BIN04_ESP01 | 0.2119 |
| Hyperparameter optimization | OT04 | 0.2465 |

The enhanced representation produced a marginal improvement over the original weighted baseline.

Moderate class-well weighting improved recognition of class 107 in selected configurations, although overall multiclass performance remained below the reference baseline.

Alternative imputation improved the corresponding class-well-weighted reference configuration but did not surpass the global baseline.

### Labeling Scenario Comparison

| Scenario | XGBoost Macro F1 | Weighted XGBoost Macro F1 |
|---|---:|---:|
| A — Without transients | 0.3848 | 0.4070 |
| B — Integrated transients | 0.3023 | 0.3034 |
| C — Independent transients | 0.2543 | 0.2752 |

The scenarios have different class definitions and sample compositions. Consequently, their original multiclass metrics are not directly comparable as measurements of the same classification task.

A controlled comparison between scenarios B and C was additionally performed using 303,991 common windows and a common six-class evaluation space.

| Strategy | XGBoost | Weighted XGBoost |
|---|---:|---:|
| Trained directly in scenario B | 0.3014 | 0.2953 |
| Trained in scenario C and converted to B | 0.3345 | 0.3547 |

Scenario C remains the main experimental scenario.

### Independent Binary Classification

An independent binary classification strategy was evaluated to distinguish normal operating conditions from undesirable events.

| Experiment | Mean Binary Macro F1 | Event Recall | False Alarm Rate |
|---|---:|---:|---:|
| BIN04 | 0.5848 | 0.6812 | 0.4814 |
| BIN01 | 0.5269 | 0.6544 | 0.5596 |
| BIN03 | 0.5080 | 0.6804 | 0.6233 |
| BIN02 | 0.5064 | 0.6765 | 0.6242 |
| Weighted multiclass reference converted to binary | 0.4977 | 0.3166 | 0.2181 |
| Multiclass reference converted to binary | 0.4731 | 0.3158 | 0.2116 |

BIN04 achieved the highest mean binary macro F1-score among the investigated configurations.

### BIN04 Performance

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
| Out-of-fold ROC-AUC | 0.6221 |
| Out-of-fold average precision | 0.6351 |
| Out-of-fold binary macro F1 | 0.6667 |

The independent binary classifier increased mean event recall by approximately 36.46 percentage points compared with the weighted multiclass reference converted to binary predictions.

However, this improvement was accompanied by a substantial increase in false alarms. The current discrimination and stability remain insufficient for operational deployment.

Binary and multiclass macro F1-scores represent different classification objectives and should not be directly compared.

### Hierarchical Classification

A two-stage classification architecture was evaluated:

1. Detection of normal conditions versus undesirable events.
2. Classification of the event type using specialized multiclass classifiers.

Six hierarchical configurations were investigated.

The best hierarchical configuration according to mean multiclass macro F1 was HIER_BIN04_ESP01, with a score of 0.2119.

Although hierarchical classification improved event detection, it did not surpass the direct multiclass baseline according to mean macro F1.

### Hyperparameter Optimization

Six regularized XGBoost configurations were evaluated through 18 new classifier fits.

The best optimization experiment, OT04, achieved:

| Metric | Result |
|---|---:|
| Mean training macro F1 | 0.9659 |
| Mean validation macro F1 | 0.2465 |
| Training-validation gap | 0.7194 |
| Out-of-fold macro F1 | 0.2798 |

The substantial training-validation gap indicates persistent limitations in generalization, consistent with overfitting and distribution differences between wells.

### Main Scientific Findings

- Feature engineering reduced marginal distribution differences but produced only marginal multiclass performance gains.
- Class-well weighting improved the representation and recognition of selected event classes.
- Alternative missing-value treatment did not consistently outperform median imputation.
- Preserving transient classes during training produced better results in the controlled six-class comparison.
- Independent binary classification substantially increased event detection.
- Higher event recall was accompanied by an increase in false alarms.
- Hierarchical classification did not overcome the limitations of event-type identification.
- The tested regularization and hyperparameter configurations did not resolve the generalization problem.

### Experimental Products

Prepared repository directory: `protocolo_v4/sessao_15/`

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

### Experimental Decisions

- The official shared V4 protocol remains unchanged.
- V4-C1 Enhanced remains an individual experimental extension.
- Scenario C remains the main multiclass scenario.
- Historical features remain exploratory.
- BIN04 remains a candidate for independent event detection.
- No definitive multiclass classifier has been selected.
- External validation and independent test data remain preserved.

## 9. Session 16 — Deep Learning

**Status:** Planned.

### Architectures

- CNN 1D.
- LSTM.
- InceptionTime.

### Training Protocol

- Temporal sequences derived from original sensor measurements.
- Preservation of well-independent partitioning.
- Training-only estimation of preprocessing parameters.
- Initial maximum of 200 epochs.
- Early Stopping.
- Best-weight restoration.
- Model checkpointing.
- Training and validation learning curves.
- Loss function consistency assessment.
- Architecture and prediction integrity assessment.
- Overfitting and generalization diagnostics.
- Evaluation of multiclass predictive performance.
- Comparison with conventional Machine Learning baselines.

Early Stopping will use an internal well-independent validation subset derived from the training partition, preserving the corresponding evaluation fold.

The actual number of training epochs will be determined by convergence behavior and the Early Stopping criterion.

## 10. Session 17 — Explainable Artificial Intelligence

**Status:** Planned.

### Interpretability Methods

- SHAP.
- Temporal saliency maps.
- Integrated Gradients.
- Grad-CAM 1D, when applicable.
- Sensor-level contribution analysis.
- Temporal contribution analysis.
- Correct and incorrect prediction analysis.
- Physical interpretation of model behavior.

Interpretability analyses will be conducted after verifying model architecture, training consistency and predictive performance.

Explanations of incorrect predictions will be distinguished from explanations of successful event recognition.

Model attribution results will not be interpreted as direct evidence of physical causality.

## 11. Session 18 — Robustness and Uncertainty

**Status:** Planned.

### Experimental Activities

- Controlled synthetic data experiments.
- Assessment of minority-class representativeness.
- Missing-sensor robustness.
- Instrumentation sensitivity.
- Controlled sensitivity analysis.
- Probability calibration.
- Decision-threshold assessment.
- Predictive uncertainty.
- Evaluation of the event detection and false alarm trade-off.

Synthetic samples will be restricted to experimental training subsets and will not be incorporated into external validation or independent test datasets.

## 12. Session 19 — Final Independent Evaluation

**Status:** Planned.

### Experimental Activities

- Consolidation of conventional and Deep Learning results.
- External validation.
- Final model selection according to predefined criteria.
- Model configuration freezing.
- Independent test evaluation.
- Final confusion matrices.
- Class-level and well-level performance assessment.
- Consolidation of interpretability results.
- Consolidation of robustness and uncertainty results.
- Scientific discussion of methodological limitations.
- Final reproducibility assessment.
- Preparation of final presentation materials.

The independent test set will not be used for model selection, hyperparameter optimization or decision-threshold adjustment.

## 13. Experimental Integrity

The following methodological principles are maintained throughout the project:

- Official well-independent V4 partitioning is preserved.
- Original labels are preserved.
- Training and internal validation wells remain independent within each fold.
- Fitted preprocessing parameters are estimated exclusively from training data.
- Class and sample weights are calculated from training subsets.
- Well identifiers are not used as predictive features.
- Fold identifiers are not used as predictive features.
- Random-window results are used exclusively for diagnostic purposes.
- Historical features remain subject to additional methodological assessment.
- External validation and independent test sets have not been accessed during the completed experiments.
- No final classifier has been selected.
- Current predictive performance remains preliminary.
- Unsuccessful experiments are retained for scientific transparency and reproducibility.

## 14. Reproducibility

Experimental notebooks, configuration files, tables, figures and computational dependencies are organized by session.

Large trained models and Parquet datasets are preserved separately in Google Drive.

The experimental workflow includes:

- Fixed random seeds.
- Reproducible experimental partitions.
- Explicit model configurations.
- Training and evaluation records.
- Individual experimental checkpoints.
- Computational dependency registration.
- SHA-256 inventories for product integrity verification.
- PNG figures for visualization.
- SVG figures for scientific publication and editing.

## 15. Project Progress

| Stage | Status |
|---|---|
| Sessions 01–12 | Completed |
| Session 13 — Baseline classifiers | Completed |
| Session 14 — Generalization diagnostics | Computationally completed |
| Session 15 — Feature engineering and model improvement | Computationally completed |
| Session 16 — Deep Learning | Planned |
| Session 17 — XAI and saliency maps | Planned |
| Session 18 — Robustness and uncertainty | Planned |
| Session 19 — Final independent evaluation | Planned |

**Computational progress:** 15 of 19 sessions completed (78.95%).

This percentage represents completed sessions rather than computational effort or predictive performance.

**Current stage:** Preparation for Session 16 — Deep Learning.

**Last update:** November 30, 2026.
