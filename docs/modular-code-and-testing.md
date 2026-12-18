# Code organization and validation status

## Current execution model

The T1, T2 and T3 Colab notebooks contain the recorded experimental implementations and remain the authoritative experiment entry points. They are retained as research records because a wholesale rewrite could change preprocessing, fold construction, counterfactual generation or virtual-state update semantics without an equivalence study.

## Python source exports

The `scripts/` directory is the intended home for Python exports and supporting utilities, following the organization used in the MIRAGE repository. At the time of this repository update, it contains its folder README only; the experiment scripts have not yet been uploaded.

The configuration snapshots under `results/experiment_logs/configs/` document selected run settings. They do not establish that every notebook parameter is centrally configured or automatically loaded from JSON.

## Tests and continuous integration

No executable test suite or GitHub Actions workflow is currently included in this repository. The folder structure has therefore been kept free of placeholder `src/` and `tests/` packages that would imply implemented code or tests.

After Python source files are added, useful checks would include input-shape and finite-value validation, sensor-alignment checks, ordinal-label-domain checks, metric unit tests and equivalence tests against the original notebook functions. These should be added only with actual implementations and fixtures.

Repository checks or future unit tests would validate software behaviour; they would not rerun training, establish patient-independent generalisation, demonstrate clinical validity or prove resistance to real-world cyberattacks.
