# Methodology

## 1. Research design

I developed PRECOMMIT-TWIN as an offline research prototype with three linked experimental stages. It combines wearable-sensor movement assessment, counterfactual integrity detection and trust-controlled virtual-score-state update simulations. These components are connected conceptually, but they do not form a clinically deployed digital-twin system.

## 2. Research questions

| Question | Investigation |
|---|---|
| RQ1 | Multimodal prediction of clinician-assigned movement scores from forearm, upper-arm and glove measurements |
| RQ2 | Contribution of sensor subsets, movement-specific modelling and task information |
| RQ3 | Detection of counterfactual faults and injected signal-integrity attacks |
| RQ4 | Impact of integrity, uncertainty, disagreement and freshness gates on virtual-score-state updates |

## 3. T1 — baseline assessment and RQ1–RQ4 experiments

The initial pipeline validates the processed assessment file grid and constructs 5,994 observations from 222 assessment folders and 27 movements. Each observation has three streams:

- S1: forearm, 150 time samples × 12 channels.
- S2: upper arm, 150 × 13 raw channels; a derived inter-sensor channel is excluded in independent-channel comparisons.
- S5: glove, 150 × 5 raw channels; four independent glove channels are used in the final feature comparison.

The label for each assessment movement is ordinal: 0, 1 or 2. The 27 retained scores sum to 0–54.

### Feature extraction

The original baseline uses handcrafted temporal, statistical and spectral descriptors. It compares single-modality models, early/late fusion, task-only baselines, movement-specific Extra Trees and deep multimodal architectures (1D CNN, bidirectional GRU and a modality graph-attention model).

### Validation

The five outer folds use `StratifiedGroupKFold`, grouped by assessment folder/sample ID. All 27 movement observations belonging to one assessment folder stay together in a fold. This does not establish patient-independent validation because a participant may have more than one assessment folder and a verified patient mapping was not supplied.

## 4. T2 — extended investigations

The T2 notebook adds E1–E8:

- **E1:** patient-grouped validation and patient-specific calibration, only if a verified patient/visit manifest is available.
- **E2:** seven sensor configurations, including single sensors, sensor pairs and all sensors, plus movement-specific assessment.
- **E3:** an eight-item panel selected inside each training fold using an entropy-based rule. This is a sensitivity experiment and is not the exact panel from the separate Zhou et al. 2026 cohort.
- **E4:** baseline-to-discharge score forecasting, only when a verified patient/visit mapping is available.
- **E5:** counterfactual sensor-integrity experiments separating simulated sensor faults from injected cyber manipulations.
- **E6:** trust-, uncertainty- and freshness-aware virtual-score-state update simulation.
- **E7:** sensor-efficiency analysis.
- **E8:** assessment-to-training representation/domain-transfer experiments. The exercise branch failed strict validation and E8 was skipped in the recorded run.

## 5. T3 — final validation

T3 narrows the final experiments to:
1. a repeated five-fold assessment comparison for movement-specific Extra Trees, S1+S5 and all-three-sensor fusion;
2. HistGradientBoosting, Extra Trees and Isolation Forest integrity-detector comparison;
3. corrected trust-controlled virtual-score-state update simulations.

The final validation again groups by assessment folder. No patient IDs are inferred from folder numbers.

## 6. RQ3 — counterfactual integrity detector

Clean rehabilitation movements are used as the source of counterfactual observations. The experiment generates sensor-level faults and cyber-style signal manipulations, including channel dropout, stuck channels, gradual drift, saturation, additive noise, offset, gain, replay, channel substitution and temporal shift.

The final T3 detector comparison includes:
- HistGradientBoosting classifier;
- Extra Trees classifier;
- Isolation Forest fitted to clean integrity descriptors.

The operating threshold is calibrated on a held-out validation group to target a 5% clean false-rejection rate. Results report ROC-AUC, average precision, observed clean FRR, fault/cyber recall, false acceptance, corruption F1 and MCC.

**Important:** matched clean/corrupted pairs produce approximately 50% corruption prevalence in the final binary detector test. Average precision must be interpreted against that prevalence. The injected cases are counterfactual experiments, not ground-truth attacks recorded from actual devices.

## 7. RQ4 — virtual-score-state update

For each observation, models estimate sensor-level movement-score probabilities. The experiment derives:
- integrity risk from the detector;
- prediction uncertainty from normalized class-probability entropy;
- cross-sensor disagreement from distribution divergence;
- simulated freshness flags for replay cases.

It compares no gate, risk, uncertainty, disagreement, freshness-oracle and combined-trust policies. It records update coverage, accepted-update contamination, corrupted sensor inclusion, score MAE and state shift relative to the clean counterfactual.

The prior implementation had a clean/stale mask inversion in the freshness experiment. T3 explicitly sets clean observations to `stale=False`; replay cases receive the simulated stale flag. This is an oracle upper-bound simulation, not cryptographic freshness verification.

## 8. Interpretation

I keep classification, aggregate-score estimation, integrity detection and virtual-state updating as separate evaluation tasks. Their metrics have different denominators and should not be merged into one project-wide score.
