# Limitations and future work

## 1. Patient identity and validation

The completed experiments use assessment-folder/sample grouping. The dataset contains 222 assessment folders from 120 people, but the project did not have a verified sample-to-patient crosswalk. If individuals have multiple assessment folders, the same person could occur in both training and test folds. Therefore, the current metrics do not establish patient-independent generalisation.

**Future work:** obtain a provider-verified patient/visit mapping and rerun outer folds grouped by patient. Do not infer patient identity from folder numbers.

## 2. Clinical score coverage

The experiment retains 27 FMA-derived upper-limb assessment items. Their sum ranges from 0 to 54 and is not the complete 33-item FMA-UE.

**Future work:** establish score mapping and label completeness with dataset documentation and, if appropriate, a clinician/data-provider crosswalk before making full-scale FMA-UE claims.

## 3. No longitudinal recovery result

Baseline-to-discharge forecasting was skipped because patient and visit records could not be linked reliably. The code does not have a valid recovery-prediction outcome for the present run.

**Future work:** only attempt recovery forecasting once a verified mapping provides one unambiguous baseline and discharge record for each included participant. Use patient-grouped or nested patient-level validation.

## 4. Counterfactual attack realism

The integrity experiments inject controlled alterations into genuine processed rehabilitation movements. They do not use attacks captured from a deployed device, wireless channel, firmware stack or live clinical environment. Fault and cyber-attack labels are assigned by the experiment generator; the source dataset does not contain ground-truth attack labels.

**Future work:** test a broader severity range, sensor-specific fault signatures, low-amplitude and plausible false data, coordinated manipulation and temporal replay. If practical, add a controlled device/communication testbed with authenticated sequence numbers and timestamps.

## 5. Detector performance

At the target 5% clean false-rejection rate, the final HistGradientBoosting model detects 46.26% of the injected cyber-attack observations; the corresponding false-acceptance rate is 53.74%. This is a major limitation. Average precision is measured on a matched clean/corrupted test set with approximately 50% positive prevalence and should not be interpreted as a deployment prevalence.

**Future work:** explore more robust cross-sensor and temporal integrity features, report attack-family-specific performance, test prevalence sensitivity and evaluate calibration under distribution shift. Do not present the current detector as adequate for clinical security.

## 6. Freshness and authentication

The final state-update simulation uses an oracle stale flag for replay cases. It does not implement cryptographic authentication, packet nonces, sequence numbers, secure pairing or ZigBee/network replay protection.

**Future work:** implement a separate controlled communication-layer prototype and distinguish the performance of cryptographic freshness checks from learned signal anomaly detection.

## 7. Virtual state is not a full digital twin

The current virtual representation is a predicted movement-score state with a fixed prior used in the final simulation. It is not a persistent patient-specific anatomical, musculoskeletal or biomechanical model; it is not dynamically synchronised with a real patient in a clinical environment; and it is not validated for clinical decisions.

**Future work:** only with appropriate clinical collaboration and validated data, investigate persistent patient state, longitudinal synchronisation, biomechanical constraints, uncertainty calibration, clinician review and scenario simulation.

## 8. State-update contamination

The combined-trust 2-of-3 policy reduces update coverage. Under two- and three-sensor corruption, every accepted update in the evaluated scenarios remains contaminated. State shift can be larger than under no gate.

**Future work:** assess sensor-specific admissibility rather than simple voting, evaluate whether valid modalities can be retained while an unreliable modality is excluded, and test legitimate clinical improvement during detector operation. Report both coverage and erroneous state change.

## 9. Exercise transfer

The exercise branch was not fully validated because one file contained millions of UTF-8 replacement markers. Automatic repair was refused because the numerical payload could also have been damaged. E8 was skipped.

**Future work:** reacquire a validated copy from the dataset provider and compare checksums/file sizes before repeating exercise-transfer experiments. Do not use partially recovered exercise data as if complete.

## 10. Scope and claims

The project is a research prototype. It is not a medical device, clinical decision-support system, deployed security product or validated digital twin. The work is intended to demonstrate a reproducible research investigation and expose limitations, not claim to solve rehabilitation cybersecurity.
