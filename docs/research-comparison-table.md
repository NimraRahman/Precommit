# Related-work comparison

The table below is contextual literature positioning, not a head-to-head benchmark. Cohorts, modalities, outcomes, label definitions, attack models and validation protocols differ. PRECOMMIT-TWIN is included as one consolidated project row; all of its measured results are grouped in the **Reported results** column.

| Study | Task / cohort | Reported results | Relevance |
|---|---|---|---|
| Zhou et al. (2025) | IMU-based upper-extremity FMA item scoring; 120 post-stroke participants | Item accuracy 92.66% | Related wearable assessment; protocol differs from the present 27-item subset. DOI: https://doi.org/10.1186/s12984-025-01625-9 |
| Zhou et al. (2026) | Eight selected FMA-UE items; 80 post-stroke participants | Total-score R² 0.950; Spearman 0.972 | Different cohort and score protocol; not a direct comparator. DOI: https://doi.org/10.1016/j.apmr.2025.12.018 |
| Lin et al. (2026) | sEMG-based FMA-UE score regression; 23 participants | RMSE 6.68 | Different modality and outcome. DOI: https://doi.org/10.1186/s12984-026-02156-7 |
| Privitera et al. (2026) | Post-intervention FMA-UL forecasting; 11 stroke participants, nested LOSO | RMSE 5.45 | Recovery forecasting, whereas this project's longitudinal experiment was skipped. DOI: https://doi.org/10.1186/s12984-025-01796-5 |
| Alkhammash et al. (2026) | IoMT false-data-injection detection; WUSTL-EHMS-2020 | F1 0.943 | Different physiological dataset and attack definition. DOI: https://doi.org/10.3390/bioengineering13080920 |
| Hasan et al. (2026) | Medical IoT sensor false-data-injection detection | Sensitivity gain 7.4 percentage points | Different datasets and Transformer baseline. DOI: https://doi.org/10.1016/j.csa.2026.100141 |
| Satamraju et al. (2026) | Cross-modal healthcare integrity | Attacked F1 0.914 | Different healthcare multimedia task. DOI: https://doi.org/10.1155/dsn/4232835 |
| **PRECOMMIT-TWIN (this project; T3)** | **Human-centred, cybersecurity-aware rehabilitation digital-twin research prototype:** multimodal upper-limb movement assessment, counterfactual sensor-integrity detection and trust-controlled virtual movement-score-state updates. 5,994 movement observations from 222 assessment folders; five-fold StratifiedGroupKFold grouped by assessment folder. | **Movement-item classification:** movement-specific Extra Trees — accuracy **0.9212**, balanced accuracy **0.9077**, macro-F1 **0.9078**, QWK **0.9379**. **Aggregate 27-item score regression:** S1+S5 — R² **0.9565**, RMSE **3.7933**, MAE **3.1153** (score range 0–54; not the full 33-item FMA-UE). **Counterfactual integrity detection:** HistGradientBoosting — ROC-AUC **0.8084**, average precision **0.8450**, clean FRR **0.0509**, cyber-manipulation recall **0.4626**, false-acceptance rate **0.5374**. **Trust-controlled 2-of-3 virtual-state updates:** coverage **0.9332** (clean), **0.7416** (one corrupted sensor), **0.4248** (two corrupted), **0.2082** (three corrupted); accepted-update contamination **0.4468**, **1.0000**, **1.0000** in the respective corrupted scenarios. | Folds are assessment-folder-grouped. See [methodology](methodology.md), [results](results.md), and [limitations](limitations-and-future-work.md). |

## PRECOMMIT-TWIN Summary

The movement-item classifier and aggregate-score regressor are different modelling tasks; the best classifier is not the best aggregate regressor. Three-sensor fusion did not outperform S1+S5 in the recorded T3 comparison. The integrity detector misses a substantial fraction of generated cyber-manipulations, and the trust policy can accept contaminated updates under multi-sensor corruption. These limitations are part of the reported contribution and should remain visible when interpreting the results.

PRECOMMIT-TWIN's results should not be ranked directly against the published values above. External studies use different cohorts, score definitions, modalities, threat models and validation units. In particular, assessment-folder grouping does not establish patient-independent generalisation.

The comparison is intended to position related research directions and evaluation gaps, not to claim state-of-the-art performance.
