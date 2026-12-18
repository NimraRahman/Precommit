# T3 final validation execution summary

- Archive integrity test passed; 222 assessment folders loaded.
- 5,994 observations: S1 (5994,150,12), independent S2 (5994,150,12), S5 (5994,150,4).
- Five-fold grouping: assessment-folder ID only; no verified patient/visit manifest was supplied.
- Movement-specific Extra Trees: accuracy 0.921227, balanced accuracy 0.907697, macro-F1 0.907772, QWK 0.937905, ordinal MAE 0.081440.
- S1+S5: accuracy 0.908717, balanced accuracy 0.894738, macro-F1 0.894995, QWK 0.922655, aggregate R² 0.956531, RMSE 3.793272, MAE 3.115341.
- All-three-sensor fusion: accuracy 0.902566, macro-F1 0.887611.
- HistGradientBoosting integrity detector: ROC-AUC 0.808397, AP 0.845049, clean FRR 0.050905, cyber-manipulation recall 0.462644, false-acceptance rate 0.537356, F1 0.678889.
- Combined trust 2-of-3 update coverage: clean 0.933187; one sensor corrupted 0.741635 (contamination 0.446786); two corrupted 0.424785 (contamination 1.0); three corrupted 0.208182 (contamination 1.0).
- Patient-level validation and longitudinal prediction skipped because no verified patient/visit crosswalk was available.
- Exercise transfer was not rerun after the previously identified corrupted file.

These results do not establish patient-independent generalisation or clinical digital-twin validation.
