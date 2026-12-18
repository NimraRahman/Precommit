# Reproducibility

## 1. Source notebooks

I preserve the experiment sequence in three Colab notebooks:

1. `notebooks/PRECOMMIT_TWIN_T1_BASELINE.ipynb`
2. `notebooks/PRECOMMIT_TWIN_T2_EXTENDED_EXPERIMENTS.ipynb`
3. `notebooks/PRECOMMIT_TWIN_T3_FINAL_VALIDATION.ipynb`

Each notebook has one main code cell. The corresponding `.py` file in `scripts/` is a source export of that code cell. These scripts retain the notebook's Google Colab and Google Drive assumptions.

## 2. Repository copies

The notebooks in this repository have their saved execution outputs cleared to reduce repository size and avoid duplicating large inline figures or console data. The code cells are preserved. The reported metrics are separately stored in `results/tables/`, summarized in `results/experiment_logs/`, and documented in `docs/results.md`.

The original uploaded Colab files and their saved outputs should be preserved separately by the researcher.

## 3. Environment

The experiments were developed in Google Colab with Python 3 and the libraries listed in `requirements.txt`. The baseline notebook uses PyTorch for the deep model comparisons; the later focused T2/T3 experiments primarily use scikit-learn.

The exact environment is not pinned to a full lockfile. Colab package versions can change over time, so a future strict reproduction should record the runtime version and installed package versions at execution time.

## 4. Data

Obtain the REHAB dataset directly from Science Data Bank and follow its terms. The notebooks expect the archive at:

`MyDrive/Precommit-rehab_test1_new/data/REHAB.rar`

The notebooks use official RARLAB UnRAR for extraction and validate the processed assessment file grid. Raw data are not included in this repository.

## 5. Randomness and folds

The documented seed is `20261218`; the final validation uses five outer folds. The grouping is by assessment folder ID, not patient. Do not describe this as patient-independent validation.

The detector threshold is calibrated on a validation partition targeting a 5% clean false-rejection rate. The final observed clean FRR is close to, but not exactly, 5%.

## 6. Expected outputs

The notebooks create CSV summaries, fold-level metrics, plots, run configuration files and optional fitted models in Google Drive. This repository retains summary result tables and vector figures, not raw sensor arrays or trained model binaries.

## 7. Reproducibility checklist

- [ ] Record the dataset download date/revision and verify the archive.
- [ ] Record Python, NumPy, pandas, SciPy, scikit-learn, PyTorch and joblib versions.
- [ ] Preserve the seed and fold assignment audit.
- [ ] Confirm the assessment label matrix has shape `(222, 27)`.
- [ ] Confirm all 17,982 processed assessment sensor files pass validation.
- [ ] Record whether a source-verified patient/visit manifest was supplied.
- [ ] Retain the output CSV files, run summary and plots.
- [ ] Keep synthetic corruption results clearly separated from real-world attack evidence.


## 8. Configuration, manifests, and logs

Experiment-specific JSON configurations are stored in `configs/`. They document the principal settings recorded in the corresponding source scripts; they are descriptive run specifications and do not currently parameterise every line of the Colab notebooks. Create an environment/configuration snapshot before or after a run with:

```bash
python scripts/create_run_manifest.py --config configs/t3_final_validation.json --output results/experiment_logs/t3_run_manifest.json
```

The manifest records the config SHA-256, Python/platform information, and installed package versions. It does not contain patient information or raw sensor data. Use `scripts/run_with_log.py` to preserve stdout/stderr for command-line experiments. Colab cell outputs or runtime logs should be exported separately and checked before public release.

## 9. Repository checks

Run `python -m pytest`, `python scripts/validate_repository.py`, and `python -m compileall -q scripts src`. GitHub Actions runs these checks on pull requests and pushes to the configured branches. Passing these checks verifies repository integrity and the isolated helper utilities only; it does not rerun T1/T2/T3 training or verify clinical claims.
