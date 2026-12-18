# Literature comparison and research context

This document positions PRECOMMIT-TWIN alongside related wearable rehabilitation assessment and healthcare-sensor integrity research. The comparison is methodological: cohorts, sensor modalities, endpoints, label definitions, attack models and validation protocols differ. The reported values below are not a head-to-head benchmark.

## Wearable upper-limb assessment

### Zhou et al. (2025) — IMU-based upper-extremity FMA item scoring

The study reports IMU-based upper-extremity FMA item scoring in 120 post-stroke participants, with item accuracy of 92.66%.

**Relationship to PRECOMMIT-TWIN:** this is a close comparator for the movement-assessment objective. PRECOMMIT-TWIN's T3 result is measured over a retained 27-item subset and assessment-folder-grouped folds. It is not a replication of the study's complete protocol or a direct accuracy comparison.

Source: [Journal of NeuroEngineering and Rehabilitation (2025)](https://doi.org/10.1186/s12984-025-01625-9).

### Zhou et al. (2026) — selected-item FMA-UE scoring

The study reports an eight-item FMA-UE panel in 80 post-stroke participants, with total-score R² of 0.950 and Spearman correlation of 0.972.

**Relationship to PRECOMMIT-TWIN:** T2 explored a training-fold-selected eight-item panel, but that panel is not claimed to reproduce the external study's fixed item set, cohort or protocol. The T3 primary result uses the 27 retained assessment items.

Source: [Archives of Physical Medicine and Rehabilitation (2026)](https://doi.org/10.1016/j.apmr.2025.12.018).

### Lin et al. (2026) — sEMG-based FMA-UE regression

The study reports sEMG-based FMA-UE score regression in 23 participants, with RMSE of 6.68.

**Relationship to PRECOMMIT-TWIN:** this provides a related physiological-sensing perspective, but it uses sEMG rather than the same forearm/upper-arm IMU and glove modalities and has a different evaluation unit and score protocol.

Source: [Journal of NeuroEngineering and Rehabilitation (2026)](https://doi.org/10.1186/s12984-026-02156-7).

### Privitera et al. (2026) — post-intervention FMA-UL forecasting

The study reports post-intervention FMA-UL forecasting in 11 stroke participants using nested leave-one-subject-out validation, with RMSE of 5.45.

**Relationship to PRECOMMIT-TWIN:** this is relevant to future longitudinal digital-twin work. PRECOMMIT-TWIN did not establish longitudinal recovery forecasting because a verified patient/visit mapping was unavailable.

Source: [Journal of NeuroEngineering and Rehabilitation (2026)](https://doi.org/10.1186/s12984-025-01796-5).

## Healthcare sensor and data integrity

### Alkhammash et al. (2026) — IoMT false-data-injection detection

The related-work record reports F1 of 0.943 on the WUSTL-EHMS-2020 dataset.

**Relationship to PRECOMMIT-TWIN:** this is adjacent to RQ3, but it uses a different physiological dataset and threat definition. PRECOMMIT-TWIN's integrity experiments use generated counterfactual manipulations of rehabilitation sensor signals, so the metric values should not be ranked directly.

Source: [Bioengineering (2026)](https://doi.org/10.3390/bioengineering13080920).

### Hasan et al. (2026) — medical IoT false-data-injection detection

The related-work record reports a 7.4 percentage-point sensitivity gain against its Transformer baseline.

**Relationship to PRECOMMIT-TWIN:** this work is relevant to medical IoT integrity detection, but its datasets, model and attack protocol differ from PRECOMMIT-TWIN's controlled sensor-level experiments.

Source: [Computational Systems and Applications (2026)](https://doi.org/10.1016/j.csa.2026.100141).

### Satamraju et al. (2026) — cross-modal healthcare integrity

The related-work record reports attacked F1 of 0.914 for a cross-modal healthcare integrity task.

**Relationship to PRECOMMIT-TWIN:** the work motivates cross-modal consistency as an integrity signal. Its healthcare multimedia task is different from wearable rehabilitation sensing and the current trust-controlled virtual score-state prototype.

Source: [2026](https://doi.org/10.1155/dsn/4232835).

## PRECOMMIT-TWIN's current position

T3 reports 0.9212 accuracy for movement-specific classification and R² of 0.9565 for aggregate 27-item score regression using S1+S5. These measurements should not be ranked against the external values above because the cohorts, score definitions and validation units differ.

For the counterfactual integrity experiment, T3 reports ROC-AUC of 0.8084 at a validation-calibrated target clean false-rejection rate of 5%. The corresponding cyber-manipulation recall is 0.4626, so a substantial portion of generated manipulations remain undetected. This does not establish real-world attack detection.

The current contribution is an exploratory integration of multimodal rehabilitation assessment, controlled sensor-integrity analysis and trust-aware virtual movement-score updates. It is not a clinically validated digital twin or a complete cybersecurity solution.

See [research-comparison-table.md](research-comparison-table.md) and [results/tables/research_comparison.csv](../results/tables/research_comparison.csv) for the compact, machine-readable comparison.
