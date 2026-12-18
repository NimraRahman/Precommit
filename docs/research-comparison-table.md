# Related-work comparison

The table below is contextual literature positioning, not a head-to-head benchmark. Cohorts, modalities, outcomes, label definitions and validation protocols differ.

| Study | Task / cohort | Reported result | Relevance and caveat |
|---|---|---|---|
| Zhou et al. (2025) | IMU-based upper-extremity FMA item scoring; 120 post-stroke participants | Item accuracy 92.66% | Related wearable assessment; protocol differs from the present 27-item subset. DOI: https://doi.org/10.1186/s12984-025-01625-9 |
| Zhou et al. (2026) | Eight selected FMA-UE items; 80 post-stroke participants | Total-score R² 0.950; Spearman 0.972 | Different cohort and score protocol; not a direct comparator. DOI: https://doi.org/10.1016/j.apmr.2025.12.018 |
| Lin et al. (2026) | sEMG-based FMA-UE score regression; 23 participants | RMSE 6.68 | Different modality and outcome. DOI: https://doi.org/10.1186/s12984-026-02156-7 |
| Privitera et al. (2026) | Post-intervention FMA-UL forecasting; 11 stroke participants, nested LOSO | RMSE 5.45 | Recovery forecasting, whereas this project's longitudinal experiment was skipped. DOI: https://doi.org/10.1186/s12984-025-01796-5 |
| Alkhammash et al. (2026) | IoMT false-data-injection detection; WUSTL-EHMS-2020 | F1 0.943 | Different physiological dataset and attack definition. DOI: https://doi.org/10.3390/bioengineering13080920 |
| Hasan et al. (2026) | Medical IoT sensor false-data-injection detection | Sensitivity gain 7.4 percentage points | Different datasets and Transformer baseline. DOI: https://doi.org/10.1016/j.csa.2026.100141 |
| Satamraju et al. (2026) | Cross-modal healthcare integrity | Attacked F1 0.914 | Different healthcare multimedia task. DOI: https://doi.org/10.1155/dsn/4232835 |

## PRECOMMIT-TWIN context

T3 reports 0.9212 accuracy for movement-specific classification and R² 0.9565 for S1+S5 aggregate score regression. These should not be ranked against the published values above because the protocols and evaluation units differ. T3 integrity detection ROC-AUC is 0.8084 under generated counterfactual manipulations and should not be directly compared with studies using different attack prevalence, sensor domains or threat models.

The literature comparison is intended to identify adjacent research directions and evaluation gaps, not to claim state-of-the-art performance.
