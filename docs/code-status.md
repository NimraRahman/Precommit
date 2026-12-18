# Code status

## T1 — baseline

The T1 notebook contains archive validation, assessment loading, feature extraction, grouped-fold evaluation, classical and deep multimodal models, counterfactual integrity detection and virtual-score-state simulation. The recorded baseline run completed its principal experiments.

## T2 — extended experiments

T2 adds sensor-configuration ablations, a training-fold-selected eight-item panel, counterfactual fault/attack tests, trust-aware state updates and exploratory exercise transfer. Patient/visit-dependent analyses were skipped without a verified manifest. Exercise transfer was skipped after a source file failed strict integrity validation.

## T3 — final validation

T3 contains the focused final assessment comparison, supervised/unsupervised integrity detector comparison and trust-controlled virtual-score-state update analysis. It completed with assessment-folder grouping. Patient-independent validation and recovery forecasting were not established.

## Repository code layout

The T1, T2 and T3 Colab notebooks are the current experiment entry points. The `scripts/` directory is reserved for Python exports and supporting utilities, but those source files have not yet been uploaded. The repository does not currently contain an implemented `src/` package, test suite or continuous-integration workflow.

Configuration snapshots are stored under `results/experiment_logs/configs/`. They record experiment settings and scientific safeguards; they do not necessarily parameterise every notebook cell.

Any future extraction or refactoring of notebook logic should be checked against the original functions using identical fixtures, followed by rerunning affected experiments and documenting numerical changes.
