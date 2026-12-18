# Code status

## T1 — baseline

The T1 notebook contains archive validation, assessment loading, feature extraction, grouped-fold evaluation, classical and deep multimodal models, counterfactual integrity detection and virtual-score-state simulation. The recorded baseline run completed its principal experiments.

## T2 — extended experiments

T2 adds sensor-configuration ablations, a training-fold-selected eight-item panel, counterfactual fault/attack tests, trust-aware state updates and exploratory exercise transfer. Patient/visit-dependent analyses were skipped without a verified manifest. Exercise transfer was skipped after a source file failed strict integrity validation.

## T3 — final validation

T3 contains the focused final assessment comparison, supervised/unsupervised integrity detector comparison and trust-controlled virtual-score-state update analysis. It completed with assessment-folder grouping. Patient-independent validation and recovery forecasting were not established.

## Reusable code and testing

The repository includes a small `src/precommit_twin/` utility package for validation, metrics, state-policy calculations and run manifests, with corresponding tests. These utilities are not yet wired into every original notebook function. The original Colab notebooks remain the experiment reference.

Any refactoring of notebook logic should be checked against the original functions using identical fixtures, followed by rerunning affected experiments and documenting numerical changes.
