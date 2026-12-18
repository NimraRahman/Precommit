# T2 extended execution summary

- Assessment observations: 5,994; S1 (5994,150,12), independent S2 (5994,150,12), S5 (5994,150,4).
- No verified patient/visit manifest was available. Patient-independent validation, patient-specific calibration and longitudinal forecasting were skipped.
- Movement-specific Extra Trees: accuracy 0.919753, balanced accuracy 0.906065, macro-F1 0.906176, QWK 0.937039; aggregate score R² 0.941853, RMSE 4.411994, MAE 3.959507.
- S1+S5 aggregate regression: R² 0.955993, RMSE 3.838253, MAE 3.150704.
- Training-fold-selected eight-item panel: accuracy 0.920608, balanced accuracy 0.918238, macro-F1 0.918096, QWK 0.935683; panel-score R² 0.956764 and RMSE 1.194397 on a 0–16 scale.
- Counterfactual detector: ROC-AUC 0.809604, AP 0.849109, observed clean FRR 0.051644; fault recall 0.654153 and cyber-manipulation recall 0.464972.
- Exercise transfer was skipped after an NPY file failed strict validation. No automatic repair was attempted.

See [results](../../docs/results.md) and [limitations](../../docs/limitations-and-future-work.md).
