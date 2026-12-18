# Modular code, quality checks, and CI

## Why the research notebooks remain intact

The T1, T2, and T3 notebooks contain the saved experimental implementation and are retained as the primary research execution records. A wholesale rewrite of the monolithic Colab cells during repository preparation would risk changing feature extraction, fold construction, counterfactual generation, or score-state semantics without an equivalence study. The notebooks and script exports are therefore preserved unchanged as experimental references.

## Reusable package modules

The `src/precommit_twin/` package begins a tested modular layer for reusable components:

- `validation.py`: checks sensor array dimensions, finite values, modality alignment, and the retained ordinal label domain `{0, 1, 2}`.
- `metrics.py`: aligns model probabilities to the three ordinal classes and implements the reported T3 classification and aggregated-score metric definitions.
- `twin_state.py`: exposes the T3 entropy, Jensen–Shannon disagreement, stale-flag mask, and per-observation virtual-state update calculations.
- `run_manifest.py`: writes a JSON manifest containing configuration hash, Python/platform details, and installed dependency versions.

These modules are tested independently. They do not yet replace every helper inside the Colab notebooks. Before replacing notebook implementations, compare module outputs against the original T3 functions on identical saved test fixtures and require exact or documented numerical agreement.

## Tests and continuous integration

Run locally:

```bash
python -m pip install -r requirements-test.txt
python -m pip install --no-deps -e .
python -m pytest
python scripts/validate_repository.py
python -m compileall -q scripts src
```

GitHub Actions runs the unit tests, repository integrity checks, and Python compilation on Python 3.10, 3.11, and 3.12 for pushes and pull requests.

The checks validate code utilities and repository assets. They do **not** rerun training, validate patient-independent generalisation, or establish clinical or real-world cybersecurity effectiveness.

## Result-figure regeneration

```bash
python scripts/generate_result_figures.py
```

This produces SVG files under `results/figures/generated/` from the checked-in summary CSV files. It is a visualisation operation only; no models are retrained and no raw patient data are loaded.

## Run manifests and logs

Before running a Colab experiment, create a configuration/environment manifest:

```bash
python scripts/create_run_manifest.py \
  --config configs/t3_final_validation.json \
  --output results/experiment_logs/t3_run_manifest.json \
  --output-dir /content/drive/MyDrive/Precommit-rehab_test1_final
```

For a command-line run, preserve console output with:

```bash
python scripts/run_with_log.py \
  --log results/experiment_logs/my_run.log \
  -- python your_experiment_entrypoint.py
```

The present T1/T2/T3 execution scripts still require Colab Drive setup; the generic logger does not remove that requirement.
