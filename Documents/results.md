# Results and interpretation

This document summarises the recorded T1, T2 and T3 notebook runs. Packaging and documentation work did not retrain models.

## T1 baseline

Movement-specific Extra Trees: accuracy 0.925592, balanced accuracy 0.912182, macro-F1 0.912513, QWK 0.942512 and ordinal MAE 0.076410. Early-fusion Extra Trees accuracy was 0.912579. Deep-model macro-F1: modality GAT 0.764730, BiGRU 0.729319 and CNN 0.722034. Evaluation was grouped by assessment folder, not patient.

## T2 extended

Movement-specific Extra Trees: accuracy 0.919753, balanced accuracy 0.906065, macro-F1 0.906176 and QWK 0.937039. Aggregate 27-item score regression: R² 0.941853, RMSE 4.411994, MAE 3.959507 and Spearman 0.993521.

S1+S5 regression: R² 0.955993, RMSE 3.838253 and MAE 3.150704. A training-fold-selected eight-item panel reached accuracy 0.920608 and panel-score R² 0.956764 on a 0–16 scale; this is not an external fixed-panel replication.

Counterfactual detector: ROC-AUC 0.809604, AP 0.849109, clean FRR 0.051644, fault recall 0.654153 and cyber-manipulation recall 0.464972. Exercise transfer was skipped after a file-integrity failure.

## T3 final validation

Five-fold assessment-folder-grouped evaluation over 5,994 observations and 222 folders.

| Model | Accuracy | Balanced accuracy | Macro-F1 | QWK | Ordinal MAE |
|---|---:|---:|---:|---:|---:|
| Movement-specific Extra Trees | 0.921227 | 0.907697 | 0.907772 | 0.937905 | 0.081440 |
| S1+S5 | 0.908717 | 0.894738 | 0.894995 | 0.922655 | 0.096786 |
| All three sensors | 0.902566 | 0.887259 | 0.887611 | 0.917781 | 0.103266 |

Aggregate 27-item score regression:

| Model | R² | RMSE | MAE | Spearman |
|---|---:|---:|---:|---:|
| Movement-specific Extra Trees | 0.941448 | 4.401286 | 3.964479 | 0.990881 |
| S1+S5 | 0.956531 | 3.793272 | 3.115341 | 0.989714 |
| All three sensors | 0.947431 | 4.166367 | 3.498844 | 0.988630 |

The best item classifier and best aggregate-score regressor differ. Three-sensor fusion did not outperform S1+S5 in these experiments.

## Integrity detection

At a target clean FRR of 5%, HistGradientBoosting achieved ROC-AUC 0.808397, AP 0.845049, observed clean FRR 0.050905, cyber-manipulation recall 0.462644, false-acceptance rate 0.537356, F1 0.678889 and MCC 0.536043. A substantial fraction of generated manipulations remained undetected.

## Virtual-score-state update simulation

Combined trust 2-of-3 coverage was 0.933187 (clean), 0.741635 (one corrupted sensor), 0.424785 (two corrupted) and 0.208182 (three corrupted). Accepted-update contamination in corrupted scenarios was 0.446786, 1.0 and 1.0. Thus the policy does not guarantee safe updates, particularly under multi-sensor corruption.

## Statistical and clinical caveats

Fold confidence intervals describe fold variation, not patient-level uncertainty. Comparisons with external studies involve different datasets, cohorts, outcomes and validation protocols and are not head-to-head benchmarks. No patient-independent validation, prospective clinical evaluation or longitudinal recovery result is established.
