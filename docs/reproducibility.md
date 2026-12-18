# Reproducibility guide

## Recommended execution order

1. Obtain the REHAB dataset from Science Data Bank and review provider terms.
2. Open the T1 Colab notebook and run the baseline pipeline.
3. Run T2 for sensor ablations, counterfactual integrity and virtual-state policy experiments.
4. Run T3 for the focused final validation.
5. Preserve the console output, environment details, configuration and code revision for each run.

See `notebooks/README.md` for the exact notebook names and `results/experiment_logs/configs/` for recorded experiment settings.

## Environment and execution

The primary experiment entry points were developed for Google Colab and Google Drive. They retain Colab-specific data acquisition and execution assumptions. The notebooks are the current execution references. Python source exports have not yet been uploaded to `scripts/`.

The recorded runs used five-fold StratifiedGroupKFold grouped by assessment folder. Do not change the grouping or preprocessing and then report the resulting metrics as an exact reproduction.

## Data paths

The notebooks expect the downloaded archive under the user's Google Drive project data directory. Local paths may need to be adjusted for a different Colab account. Do not commit the archive or extracted sensor arrays.

## Reproducibility records

For every new run, record:

- notebook and Git commit;
- dataset DOI/version and archive checksum;
- Python and package versions;
- random seeds and configuration;
- fold assignments and grouping variable;
- skipped/failed experiments and reasons;
- aggregate metrics and confidence-interval procedure.

The configuration JSON files are records of the reported experiment settings; they do not necessarily parameterise every notebook cell. A configuration snapshot is not evidence that the notebook was executed with every field automatically applied.

## Integrity and privacy

Never include participant identifiers, raw patient records, access tokens, credentials or private dataset files in logs or commits. Check generated files before publishing them. Do not describe documentation checks or later repository-structure changes as new research experiments.
