# Code status

## T1 — baseline RQ1–RQ4 pipeline

**Notebook:** `notebooks/PRECOMMIT_TWIN_T1_BASELINE.ipynb`  
**Script export:** `scripts/precommit_twin_t1_baseline.py`

Contains archive validation/extraction, assessment tensor loading, handcrafted feature extraction, grouped-fold model evaluation, classical models, deep multimodal models (1D CNN, bidirectional GRU and modality graph attention), synthetic sensor-integrity detection and virtual-score-state update simulation.

The recorded T1 run completed its main experiments. Movement-specific Extra Trees outperformed the tested deep architectures in the reported run. The validation grouping is assessment folder, not patient.

## T2 — extended experiments

**Notebook:** `notebooks/PRECOMMIT_TWIN_T2_EXTENDED_EXPERIMENTS.ipynb`  
**Script export:** `scripts/precommit_twin_t2_extended.py`

Adds sensor-configuration ablations, a training-fold-selected eight-item panel, optional patient-specific calibration and longitudinal prediction, counterfactual sensor fault/attack tests, trust-/uncertainty-/freshness-aware state updates, and exploratory exercise transfer.

The recorded T2 run completed assessment, counterfactual integrity and state-update experiments. Patient/visit-dependent experiments were skipped without a verified manifest. Exercise transfer was skipped because an exercise NPY file failed strict validation.

## T3 — final validation

**Notebook:** `notebooks/PRECOMMIT_TWIN_T3_FINAL_VALIDATION.ipynb`  
**Script export:** `scripts/precommit_twin_t3_final_validation.py`

Runs the final focused comparison for movement-specific Extra Trees, S1+S5, all-three-sensor assessment, supervised/unsupervised integrity detection and corrected trust-controlled virtual-score-state updates.

The T3 run completed. Patient-independent validation and recovery forecasting were skipped without a verified patient/visit crosswalk. Exercise transfer was not rerun because the damaged exercise file was not automatically repaired.

## Source organisation and staged modularisation

The original experiment entry points remain monolithic and Colab-oriented. Their saved code is preserved as the authoritative T1/T2/T3 reference so that this repository-improvement pass does not silently change experimental behaviour.

A separate, installable `src/precommit_twin/` package now provides independently tested utilities for sensor-array validation, T3 metrics, trust-aware virtual-state policy calculations, and configuration/environment manifests. These modules are not yet wired into every notebook function. Migrating core notebook logic requires differential tests against the original functions using identical fixtures, followed by rerunning the affected experiment and documenting any numerical differences.

Automated tests live in `tests/`; repository-integrity checks and figure/log tools live in `scripts/`; experiment settings live in `configs/`; CI is defined in `.github/workflows/ci.yml`.
