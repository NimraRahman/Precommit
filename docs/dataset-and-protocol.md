# Dataset and experimental protocol

## 1. Dataset source

I use the public **REHAB** wearable-sensor dataset:

- Science Data Bank record: https://doi.org/10.57760/sciencedb.37018
- Data descriptor: https://doi.org/10.1038/s41597-026-07802-2

The data descriptor describes recordings from 120 post-stroke participants collected during a two-week rehabilitation programme. It includes 27 standardized assessment movements and 16 rehabilitation training movements. The repository does not include raw data or patient-level records.

## 2. Assessment branch used in this project

The processed assessment branch contains 222 assessment folders, 27 movement labels per folder and three sensor streams. This yields 5,994 movement observations and 17,982 processed sensor files.

| Stream | Sensor position | Processed array per movement |
|---|---|---|
| S1 | Forearm | `(150, 12)` |
| S2 | Upper arm | `(150, 13)` raw; one derived channel is omitted in independent-channel feature comparisons |
| S5 | Glove | `(150, 5)` raw; four independent channels are used in the final assessment comparison |

The final loader constructs S1 `(5994, 150, 12)`, S2 `(5994, 150, 12)` after derived-channel exclusion, and S5 `(5994, 150, 4)` after independent-channel selection.

## 3. Labels and score range

Each retained assessment movement has a clinician-assigned ordinal label in `{0, 1, 2}`. The 27-item sum therefore ranges from 0 to 54. This is a retained 27-item FMA-derived assessment subset and must not be described as the complete 33-item FMA-UE.

Final T3 label counts across 5,994 observations:

| Label | Count |
|---:|---:|
| 0 | 2,703 |
| 1 | 1,620 |
| 2 | 1,671 |

## 4. Exercise branch

The dataset descriptor lists 16 rehabilitation training movement categories. The T2 loader treats 13 as upper-limb training categories and 3 as lower-limb categories; exercise labels are a separate movement-recognition vocabulary, not the 27 clinical assessment-item scores.

In the recorded T2 run, one exercise file (`Rehab_exercise/d02_processed_data/014_1.npy`) contained millions of UTF-8 replacement markers. The notebook refused to repair the payload automatically and skipped E8. The repository does not include or fabricate exercise-transfer results.

## 5. Validation protocol

- Five outer folds.
- `StratifiedGroupKFold`.
- Group variable: assessment folder/sample ID.
- No verified patient-to-assessment crosswalk was available.
- The protocol prevents the same assessment folder from crossing train/test folds, but it does not prove that the same patient cannot occur in multiple folders.

The correct description is *assessment-folder-grouped five-fold evaluation*. Patient-independent validation is not established.

## 6. Patient/visit manifest

Patient-level validation, patient-specific calibration and longitudinal recovery forecasting require a verified `patient_visit_manifest.csv` with:
- `sample_id`
- `patient_id`
- `visit`
- `mapping_source_or_evidence`

The mapping must come from a documented data-provider crosswalk or another authoritative source. Patient IDs must never be guessed from folder numbers 001–222.

## 7. Data handling

The raw REHAB archive and extracted `.npy` arrays are excluded from GitHub. To reproduce the work, obtain the dataset from Science Data Bank and follow its access, citation and usage terms. Do not commit patient-level or restricted data to this repository.
