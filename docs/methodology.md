# Methodology

## Research design

PRECOMMIT-TWIN is an offline, retrospective research prototype using multimodal wearable-sensor data. The work is organised into three experiment stages (T1 baseline, T2 extended, T3 final validation) and four research questions.

## RQ1 — Multimodal rehabilitation assessment

Forearm IMU (S1), upper-arm IMU (S2) and glove (S5) signals are transformed into movement-level feature representations. Experiments compare single-stream, pairwise and three-stream inputs, pooled and movement-specific estimators, and selected deep-learning baselines. Classification metrics include accuracy, balanced accuracy, macro-F1 and quadratic weighted kappa (QWK). Ordinal MAE is reported for score error. Aggregate-score regression uses R², RMSE, MAE and Spearman correlation.

## RQ2 — Sensor and task contribution

Ablations compare sensor configurations and movement-specific versus pooled modelling. A selected eight-item panel is chosen within training folds; it must not be interpreted as a fixed external clinical panel or as a replication of a separate published instrument.

## RQ3 — Sensor integrity

Controlled counterfactual signal alterations include additive noise, channel dropout, gain, offset and replay-like manipulation. Supervised HistGradientBoosting and Extra Trees detectors are compared with Isolation Forest. Thresholds are calibrated against a target clean false-rejection rate using validation data. Reported metrics include ROC-AUC, average precision, clean false-rejection rate, manipulation recall, false-acceptance rate, F1 and MCC.

These manipulations are synthetic experiments applied to recorded signals. They are not observed cyberattacks against deployed devices, firmware, communication links or clinical infrastructure.

## RQ4 — Trust-controlled virtual-score-state updates

The prototype simulates acceptance or rejection of predicted movement-score observations. Policies combine integrity risk, model uncertainty, cross-sensor disagreement and a simulated freshness signal. Outcomes include update coverage, accepted-update contamination, corrupted-sensor inclusion and deviation from a clean reference state.

The freshness signal is an oracle-style simulation, not cryptographic authentication. A trust gate is not assumed to guarantee safety; the multi-sensor corruption results demonstrate remaining failure modes.

## Validation protocol

T1–T3 use five-fold StratifiedGroupKFold with assessment-folder/sample ID as the group. This avoids placing the same assessment folder in both train and test folds, but it does not establish participant-level separation. No verified patient-to-folder crosswalk was available.

## Interpretation

The study is exploratory and comparative. Results should be interpreted within the recorded dataset, preprocessing and grouping protocol. No causal clinical benefit, patient-independent generalisation, prospective validity or deployable security guarantee is claimed.
