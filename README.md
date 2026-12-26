# PRECOMMIT-TWIN

**A human-centred, cybersecurity-aware digital-twin research prototype for upper-limb stroke rehabilitation.**

PRECOMMIT-TWIN investigates how multimodal wearable-sensor assessment can be combined with sensor-integrity evaluation and trust-controlled updates to a rehabilitation-oriented virtual patient score state.

> **Research status:** offline research prototype. The current implementation is a virtual movement-score-state prototype, not a complete anatomical or biomechanical digital twin, and it has not been clinically validated.

## Project overview

The project uses forearm IMU (S1), upper-arm IMU (S2) and glove (S5) measurements from the public REHAB dataset. It studies three connected components:

1. **Multimodal assessment:** prediction of clinician-assigned ordinal scores for 27 retained upper-limb assessment movements.
2. **Sensor integrity:** detection of controlled counterfactual sensor faults and injected signal manipulations.
3. **Trust-controlled virtual state:** evaluation of how integrity risk, uncertainty, sensor disagreement and simulated freshness affect acceptance of movement-score updates.

The project is human-centred in its intended clinical context: it is designed as decision-support research, not autonomous clinical decision-making. It does not claim to diagnose patients, prescribe treatment or replace a clinician.

**Project name:** PRECOMMIT-TWIN is retained as a project identifier. No formal expansion of “PRECOMMIT” is claimed.

## Research questions

| RQ | Question |
|---|---|
| RQ1 — Multimodal assessment | Does combining forearm IMU, upper-arm IMU and glove information improve prediction compared with individual sensors and fusion baselines? |
| RQ2 — Sensor and task contribution | How do sensor configuration and movement-specific modelling affect item-level prediction and aggregate-score estimation? |
| RQ3 — Sensor integrity | How well can supervised and unsupervised methods detect counterfactual faults and injected signal manipulations at a controlled clean false-rejection rate? |
| RQ4 — Trust-controlled state updates | How do integrity risk, uncertainty, disagreement and simulated freshness affect virtual-score-state update coverage and contamination? |

## Current final-validation results (T3)

T3 evaluated **5,994 movement observations** from **222 assessment folders** using five-fold StratifiedGroupKFold grouped by assessment folder. A verified patient-to-folder crosswalk was unavailable; these are **not patient-independent results**.

### Movement-item classification

| Model | Accuracy | Balanced accuracy | Macro-F1 | QWK |
|---|---:|---:|---:|---:|
| Movement-specific Extra Trees | **0.9212** | **0.9077** | **0.9078** | **0.9379** |
| Forearm + glove (S1+S5) | 0.9087 | 0.8947 | 0.8950 | 0.9227 |
| All three sensors | 0.9026 | 0.8873 | 0.8876 | 0.9178 |

### Aggregate 27-item score estimation

The retained 27-item sum ranges from 0–54; it is not the complete 33-item FMA-UE total.

| Model | R² | RMSE | MAE |
|---|---:|---:|---:|
| Movement-specific Extra Trees | 0.9414 | 4.4013 | 3.9645 |
| Forearm + glove (S1+S5) | **0.9565** | **3.7933** | **3.1153** |
| All three sensors | 0.9474 | 4.1664 | 3.4988 |

The best item classifier and best aggregate-score regressor differ. Three-sensor fusion did not outperform the two-sensor subset in these experiments.

### Counterfactual integrity detection

At a validation-calibrated target clean false-rejection rate of 5%, HistGradientBoosting achieved ROC-AUC **0.8084**, average precision **0.8450**, observed clean FRR **0.0509**, cyber-manipulation recall **0.4626**, and cyber-manipulation false-acceptance rate **0.5374**. The detector therefore misses a substantial fraction of generated manipulations. These are controlled signal-level counterfactuals, not attacks observed on deployed sensors or networks.

### Trust-controlled virtual-state updates

For the combined 2-of-3 policy, update coverage was 0.9332 on clean observations, 0.7416 with one corrupted sensor, 0.4248 with two corrupted sensors, and 0.2082 with three corrupted sensors. Accepted-update contamination was 0.4468, 1.0000 and 1.0000 in the respective corrupted scenarios. The policy is not a guarantee of safe updates.

Machine-readable metrics and experiment summaries are in [Results/](Results/README.md).

## Repository structure

The repository is organised into three main project folders:

Run the experiments in numerical order: [T1 baseline](<Codes/PRECOMMIT TWIN Baseline T1.ipynb>), [T2 extended experiments](<Codes/PRECOMMIT TWIN - Experiments T2.ipynb>), then [T3 final validation](<Codes/PRECOMMIT-TWIN T3 FINAL VALIDATION.ipynb>). See the [Documents index](Documents/README.md), [reproducibility guide](Documents/reproducibility.md) and [code status](Documents/code-status.md). The Codes folder currently contains the Colab notebooks; standalone Python package modules and tests have not been added.

## Dataset

The project uses the public REHAB wearable-sensor dataset:

- Dataset: [Science Data Bank, DOI 10.57760/sciencedb.37018](https://doi.org/10.57760/sciencedb.37018)
- Data descriptor: [Nature Scientific Data, DOI 10.1038/s41597-026-07802-2](https://doi.org/10.1038/s41597-026-07802-2)

Raw data, extracted arrays and patient-level records are intentionally excluded. Obtain the data from the provider and follow its access, licence and citation terms. See [dataset and protocol](Documents/dataset-and-protocol.md).

## Important limitations

- Grouping is by assessment folder, not verified patient identity.
- The retained 27-item score is not the full 33-item FMA-UE.
- No patient-independent generalisation or longitudinal recovery forecasting has been established.
- Integrity manipulations are synthetic/counterfactual attacks.
- The virtual state represents movement scores.
- Under multi-sensor corruption, accepted state updates can remain contaminated.

See [limitations and future work](Documents/limitations-and-future-work.md) before interpreting or extending the results.

## Research comparison

See the [literature discussion](Documents/literature-comparison.md), [research comparison table](Documents/research-comparison-table.md) and machine-readable [comparison CSV](Results/tables/research_comparison.csv). Published metrics come from different cohorts, tasks and validation protocols; they are contextual comparisons, not head-to-head benchmarks.

## Citation

See [CITATION.cff](CITATION.cff). If using this work, cite the repository and identify the notebook, experiment stage, dataset version and code revision used.

## License

The repository code and documentation are released under the MIT License. This does not relicense the external REHAB dataset; the dataset provider's terms apply independently.

## Relationship to the Evidence-Assured AI Cyber Defence Research Programme

PRECOMMIT-TWIN contributes cross-domain experience to my wider research interest in **observation integrity, uncertainty and trustworthy state updates**. It investigates multimodal wearable-sensor assessment, controlled sensor manipulation and the effect of integrity and uncertainty signals on rehabilitation-oriented virtual movement-score updates.

The connection to evidence-assured cyber defence is methodological: both settings raise the question of whether a system should trust an observation before updating an internal representation or making a downstream decision. PRECOMMIT-TWIN provides a sensor-integrity case study, not a host-telemetry security experiment.

**Current boundary:** the work is an offline research prototype using controlled counterfactual sensor manipulations. The reported grouping is by assessment folder rather than verified patient identity; the virtual state is a movement-score state, not a complete anatomical or biomechanical digital twin; and the system has not been clinically validated. Its metrics do not establish cybersecurity detection performance.

The overarching research questions and project map are available in the [Evidence-Assured AI Cyber Defence research programme](https://github.com/NimraRahman/NimraRahman/tree/main/research-programme).

## Reproducibility audit

See the [PRECOMMIT-TWIN reproducibility audit](Documents/reproducibility-audit.md) alongside the existing [reproduction guide](Documents/reproducibility.md). The audit distinguishes folder-grouped cross-validation from patient-level generalisation and records the remaining environment, seed-repeat and sensor-robustness requirements.

For each T-stage or follow-up experiment, retain a completed copy of the [run-manifest template](run-manifest.template.yaml) with the run outputs.
