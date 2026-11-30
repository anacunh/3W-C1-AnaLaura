# Session 14 — Generalization Diagnostics

## Objective

Investigate the factors associated with poor classifier generalization across independent offshore wells using the 3W Dataset 2.0.0.

## Main Results

| Indicator | Result |
|---|---:|
| Eligible windows | 303,991 |
| Wells represented | 27 |
| Classes | 8 |
| Instrumentation patterns | 11 |
| Ablation classifier fits | 30 |
| Random-window classifier fits | 6 |
| K-means fits | 42 |
| Best well-independent macro F1 | 0.2752 |
| Diagnostic random-window macro F1 | 0.9743 |
| Maximum adjacent temporal overlap | 92.91% |

## Scientific Findings

- Limited effective well-level representativeness.
- Instrumentation heterogeneity.
- Feature distribution shift across wells.
- Temporal dependence between adjacent windows.
- Limited effectiveness of feature ablation alone.
- Greater association of natural clusters with wells than with event classes.

## Experimental Products

This directory contains diagnostic tables, figures, experimental protocols, computational dependencies and the SHA-256 inventory.

Trained pipelines and Parquet files are preserved separately in Google Drive.

## Experimental Integrity

The official V4 well-independent partitioning was preserved. External validation and test sets were not accessed.

## Next Stage

Session 15 — Feature Engineering and Conventional Model Improvement.
