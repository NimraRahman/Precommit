# Results

## 1. Reporting principles

I report the results of each experiment separately because item classification, aggregate-score estimation, integrity detection and virtual-state updates are different tasks. I do not calculate one combined PRECOMMIT-TWIN accuracy.

The latest completed run is T3 — Final Validation. It used five assessment-folder-grouped folds over 5,994 movement observations. It is not patient-independent validation.

## 2. T1 baseline

The first completed baseline run reported:

| Model | Accuracy | Balanced accuracy | Macro-F1 | QWK | Ordinal MAE |
|---|---:|---:|---:|---:|---:|
| Movement-specific Extra Trees | 0.9256 | 0.9122 | 0.9125 | 0.9425 | 0.0764 |
| Early-fusion Extra Trees | 0.9126 | 0.8982 | 0.8988 | 0.9261 | 0.0928 |
| Early-fusion Random Forest | 0.9112 | 0.8975 | 0.8978 | 0.9267 | 0.0933 |
| Multimodal GAT model | 0.7930 | 0.7645 | 0.7647 | 0.8204 | 0.2199 |
| Multimodal BiGRU | 0.7664 | 0.7327 | 0.7293 | 0.8137 | 0.2462 |
| Multimodal CNN | 0.7534 | 0.7219 | 0.7220 | 0.8019 | 0.2544 |

In this run, the movement-specific classical model outperformed the tested deep models. This is a result of this particular dataset split and implementation, not a general claim that tree ensembles are better than deep learning.

## 3. T2 extended assessment and sensor ablations

| Model | Accuracy | Balanced accuracy | Macro-F1 | QWK | Total-score R² | Total-score RMSE | Total-score MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| Movement-specific Extra Trees | 0.9198 | 0.9061 | 0.9062 | 0.9370 | 0.9419 | 4.4120 | 3.9595 |
| S1 + S5 | 0.9032 | 0.8885 | 0.8887 | 0.9201 | 0.9560 | 3.8383 | 3.1507 |
| All three sensors | 0.9022 | 0.8871 | 0.8875 | 0.9166 | 0.9469 | 4.2164 | 3.5290 |

T2's training-fold-selected eight-item panel reported accuracy 0.9206, balanced accuracy 0.9182, macro-F1 0.9181 and QWK 0.9357. Its panel sum was on a 0–16 scale, with RMSE 1.1944, MAE 0.9542 and R² 0.9568. This is not an exact replication of the separate 2026 Zhou study's chosen eight items.

## 4. T3 final assessment results

### Item-level classification

| Model | Accuracy | 95% fold interval | Balanced accuracy | Macro-F1 | 95% fold interval | QWK | Ordinal MAE |
|---|---:|---:|---:|---:|---:|---:|---:|
| Movement-specific Extra Trees | 0.9212 | 0.9109–0.9316 | 0.9077 | 0.9078 | 0.9016–0.9140 | 0.9379 | 0.0814 |
| S1 + S5 | 0.9087 | 0.8904–0.9270 | 0.8947 | 0.8950 | 0.8790–0.9109 | 0.9227 | 0.0968 |
| All three sensors | 0.9026 | 0.8874–0.9177 | 0.8873 | 0.8876 | 0.8767–0.8985 | 0.9178 | 0.1033 |

### 27-item aggregate score estimation

| Model | R² | 95% fold interval for R² | RMSE | MAE | Spearman |
|---|---:|---:|---:|---:|---:|
| Movement-specific Extra Trees | 0.9414 | 0.9335–0.9494 | 4.4013 | 3.9645 | 0.9909 |
| S1 + S5 | **0.9565** | 0.9507–0.9624 | **3.7933** | **3.1153** | 0.9897 |
| All three sensors | 0.9474 | 0.9373–0.9576 | 4.1664 | 3.4988 | 0.9886 |

The fold intervals are t-intervals calculated over five fold-level metric values. They are not patient-level confidence intervals.

## 5. T3 integrity detector comparison

The threshold was calibrated to target a 5% clean false-rejection rate. The test set used approximately matched numbers of clean and corrupted observations.

| Detector | ROC-AUC | Average precision | Observed clean FRR | Cyber-attack recall | Cyber-attack false acceptance | Corruption F1 | MCC |
|---|---:|---:|---:|---:|---:|---:|---:|
| HistGradientBoosting | 0.8084 | 0.8450 | 0.0509 | 0.4626 | 0.5374 | 0.6789 | 0.5360 |
| Extra Trees | 0.7218 | 0.7759 | 0.0507 | 0.4543 | 0.5457 | 0.5465 | 0.4138 |
| Isolation Forest | 0.5691 | 0.5560 | 0.0501 | 0.0914 | 0.9086 | 0.1337 | 0.0523 |

The binary test's average-precision baseline is approximately 0.50 because clean and corrupted observations are paired. AP values should not be compared with different-prevalence datasets without qualification.

## 6. T3 virtual-score-state updates

| Scenario | Policy | Update coverage | Accepted updates contaminated | Mean absolute state shift from clean |
|---|---|---:|---:|---:|
| Clean | No gate | 1.0000 | 0.0000 | 0.0000 |
| Clean | Combined trust 1-of-3 | 0.9972 | 0.0000 | 0.0000 |
| Clean | Combined trust 2-of-3 | 0.9332 | 0.0000 | 0.0000 |
| One sensor corrupted | No gate | 1.0000 | 1.0000 | 0.0210 |
| One sensor corrupted | Combined trust 2-of-3 | 0.7416 | 0.4468 | 0.0506 |
| Two sensors corrupted | No gate | 1.0000 | 1.0000 | 0.0342 |
| Two sensors corrupted | Combined trust 2-of-3 | 0.4248 | 1.0000 | 0.0809 |
| Three sensors corrupted | No gate | 1.0000 | 1.0000 | 0.0489 |
| Three sensors corrupted | Combined trust 2-of-3 | 0.2082 | 1.0000 | 0.1012 |

The combined gate lowers coverage. It reduces accepted-update contamination in the one-sensor-corrupted case, but all accepted updates remain contaminated in the two- and three-sensor-corrupted scenarios. State shift is also higher for the combined gate than for no gate in those scenarios. This is a limitation, not evidence that the current gate improves virtual-state accuracy.

## 7. Skipped experiments

- Patient-independent validation and patient-specific calibration: skipped because no verified participant crosswalk was available.
- Baseline-to-discharge recovery prediction: skipped for the same reason.
- Exercise movement recognition and assessment-to-training transfer: skipped because an exercise file failed strict validation. The file was not repaired automatically.

## 8. Machine-readable tables

The summary tables are under `results/tables/`. Experiment-stage console summaries are under `results/experiment_logs/`. The notebooks retain the executable experiment source; outputs are cleared in their repository copies.
