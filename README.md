## Session 13 — Baseline Classifiers and Class Weighting (V4)

**Status:** Completed  
**Period:** November 25–30, 2026

### Experimental Configuration

- Dataset: 3W 2.0.0.
- Real data from the V4 partition.
- Original feature matrix: 321,929 temporal windows.
- Main experimental scenario: Scenario C.
- Eligible windows: 303,991.
- Wells represented in the training matrix: 27.
- Predictors: 30 (25 statistical features and 5 sensor availability indicators).
- Classes: 0, 2, 4, 8, 102, 107, 108 and 109.
- Three-fold well-independent cross-validation.
- 18 training wells and 9 internal validation wells per fold.
- Random seed: 42.

### Evaluated Models

- Dummy Classifier.
- Logistic Regression.
- K-Nearest Neighbors (KNN).
- Random Forest.
- XGBoost.
- Class-weighted Logistic Regression.
- Class-weighted Random Forest.
- Class-weighted XGBoost.

A total of eight experimental configurations and 24 independent classifier fits were evaluated.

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

- Weighted XGBoost achieved the highest preliminary mean macro F1-score (0.2752).
- KNN achieved the highest out-of-fold macro F1-score (0.3451).
- Class weighting improved XGBoost performance but did not improve the mean macro F1-score of Logistic Regression or Random Forest.
- Significant performance variability was observed across independent wells.
- Classes 2, 4, 8 and 107 presented substantial classification difficulties.
- Class 102 showed relatively consistent recognition across multiple classifiers.
- The binary diagnostic revealed substantial difficulties in distinguishing undesirable-event windows from normal operating conditions.
- Current performance remains insufficient for reliable operational deployment.

### Identified Limitations

- Class imbalance and limited well-level representation.
- Uneven distribution of temporal windows across wells and classes.
- Missing sensor measurements.
- Potential instrumentation-related bias.
- Limited temporal representation of statistical features.
- Low generalization performance across independent wells.

### Reproducibility and Experimental Products

The Session 13 experimental products are available in:

`protocolo_v4/sessao_13/`

The published package contains:

- 93 CSV result files.
- 1 SHA-256 inventory CSV file.
- 13 PNG figures.
- 4 SVG figures.
- 1 experimental configuration JSON file.
- 1 computational requirements TXT file.

A total of 113 files were published.

The 21 trained pipelines and eight complete out-of-fold prediction datasets are preserved separately in Google Drive.

The external validation and test sets remain untouched. No final classifier has been selected.

### Next Steps

- In-depth diagnosis of critical wells and poorly recognized classes.
- Sensor availability and instrumentation bias assessment.
- Feature ablation experiments.
- Unsupervised analysis
