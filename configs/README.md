# Experiment configurations

The JSON files record the principal hyperparameters and scientific safeguards reported in the original T1/T2/T3 scripts. They are human-readable run specifications used by the manifest utility; they do not yet drive every parameter in the Colab notebooks. Keep them synchronised with any future experiment changes and document the commit/config hash in each new run log.

- `t1_baseline.json`: initial RQ1–RQ4 run, including deep comparison settings.
- `t2_extended.json`: sensor-ablation, counterfactual integrity, and virtual-state extension.
- `t3_final_validation.json`: focused final assessment/integrity/state-update validation.
