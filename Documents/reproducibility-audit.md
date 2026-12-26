# PRECOMMIT-TWIN Reproducibility Audit

## Research questions and boundaries

PRECOMMIT-TWIN studies multimodal wearable-sensor movement assessment, sensor/task contributions, controlled sensor-integrity evaluation and trust-controlled updates to a rehabilitation-oriented virtual movement-score state.

It is an offline research prototype, not a complete anatomical/biomechanical digital twin, clinically validated device, patient-independent recovery model or experiment on observed cyberattacks.

## Existing evidence

The repository contains T1/T2/T3 Colab notebooks; reproduction, methodology, dataset/protocol, results and limitation documents; JSON configuration snapshots; five-fold StratifiedGroupKFold grouped by assessment-folder/sample ID; sensor-fusion and estimator comparisons; counterfactual noise, channel-dropout, gain, offset and replay-like manipulations; validation-calibrated integrity thresholds; and virtual-state update experiments under clean and corrupted sensor conditions.

The documented baselines include individual sensors, pairwise and three-stream fusion; pooled and movement-specific models; Extra Trees and selected deep models (including modality GAT, BiGRU and CNN in earlier stages); HistGradientBoosting and Extra Trees integrity detectors against Isolation Forest; and alternative trust/update policies.

## Current reproducibility gaps

1. **Grouping level:** five-fold validation groups assessment folders, not verified participants. A patient-to-folder crosswalk was unavailable, so patient-independent generalisation is not established.
2. **Seed stability:** folds describe variation under the recorded grouping, not repeated independent-seed stability.
3. **Configuration execution:** JSON snapshots record settings, but the existing guide notes they may not automatically parameterise every notebook cell.
4. **Environment:** execution relies on Colab/Drive assumptions; a full historical lock and standalone Python package/tests are absent.
5. **Counterfactual validity:** perturbations are generated from recorded sensor signals, not observed attacks against deployed sensors, firmware or links.
6. **Freshness assumption:** the freshness signal is simulated/oracle-style, not cryptographic authentication.
7. **Multi-sensor corruption:** accepted updates can remain contaminated under multiple corrupted sensors.
8. **Clinical validity:** no prospective clinical validation, longitudinal recovery evaluation or causal treatment benefit is established.

## Required next checks

### Data provenance and leakage
Record dataset DOI/release, archive checksum, download date, extraction procedure, non-identifying session manifest, preprocessing and feature exclusions. Audit participant overlap. If a verified patient-to-folder crosswalk becomes available, use participant-level grouping; otherwise retain the folder-level qualification.

### Independent repeats and intervals
Run model training with independent seeds while preserving the same fold protocol. Save per-fold and per-seed results. Use intervals based on the correct independent unit; do not interpret five fold values as patient-level confidence intervals. Report variability in threshold selection and operating-point performance.

### Fair baselines and ablations
Freeze preprocessing, folds and threshold rules across sensor/model comparisons. Compare single streams, pairwise combinations and full fusion using identical folds. Ablate sensor streams, movement-specific modelling, feature groups and integrity components individually. Separate architecture from training-schedule/preprocessing changes.

### Robustness and failure analysis
Extend noise, dropout, gain, offset and replay-like tests with time-correlated, sensor-specific and coordinated multi-sensor faults. Include delayed, reordered, duplicated and stale observations. Report clean false rejection, manipulation false acceptance, missed corruption, update contamination and clean coverage together.

### Reproduction package
Record commit, notebook, runtime, Python/library versions, seeds, fold IDs, dataset checksum, configuration, logs, skipped/failed runs and result hashes. Confirm that configuration files are consumed by execution code. Preserve a clean Colab run path and add tested standalone modules where practical.

## Reproduction status

**Documented:** dataset source, T1/T2/T3 stages, folder-grouped five-fold validation, model/sensor comparisons, counterfactual corruption families, configuration snapshots and recorded results.

**Still required:** patient-level split evidence if available, independent-seed stability, complete environment capture, verified configuration-driven execution and broader realistic multi-sensor failure tests.

See [existing reproduction guide](reproducibility.md), [methodology](methodology.md), [results](results.md) and [limitations](limitations-and-future-work.md).
