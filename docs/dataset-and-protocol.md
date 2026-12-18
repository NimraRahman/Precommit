# Dataset and experimental protocol

## Dataset source

The project uses the public REHAB wearable-sensor dataset:

- Science Data Bank: https://doi.org/10.57760/sciencedb.37018
- Data descriptor: https://doi.org/10.1038/s41597-026-07802-2

The descriptor reports recordings from 120 post-stroke participants, including 27 standardised assessment movements and 16 rehabilitation training movements. Raw data are not included in this repository.

## Assessment branch

The processed assessment branch contains 222 assessment folders, 27 retained movement labels per folder and three sensor streams: 5,994 movement observations and 17,982 processed sensor files.

| Stream | Position | Processed shape per movement |
|---|---|---|
| S1 | Forearm | (150, 12) |
| S2 | Upper arm | (150, 13) raw; 12 independent channels used after excluding a derived channel |
| S5 | Glove | (150, 5) raw; 4 independent channels used in final comparison |

Final arrays: S1 (5994, 150, 12), S2 (5994, 150, 12), S5 (5994, 150, 4).

## Labels and score range

Each retained movement has an ordinal clinician-assigned label in {0, 1, 2}. The retained 27-item sum ranges from 0 to 54. It is not the complete 33-item FMA-UE. T3 label counts: class 0 = 2,703; class 1 = 1,620; class 2 = 1,671.

## Validation

Five-fold StratifiedGroupKFold is grouped by assessment folder/sample ID. No verified participant crosswalk was available. The correct description is assessment-folder-grouped evaluation, not patient-independent evaluation.

Patient-level validation, patient-specific calibration and longitudinal recovery forecasting require a provider-verified manifest containing sample_id, patient_id, visit and mapping_source_or_evidence. Patient identity must never be inferred from folder numbers.

## Exercise branch

The exercise branch uses a separate movement vocabulary from the 27 assessment-item labels. The recorded T2 run skipped exercise-transfer experiment E8 after one exercise NPY file failed strict integrity validation. No results were fabricated or recovered by automatic repair.

## Data handling

Obtain the dataset from the provider and follow its access, licence and citation terms. Do not commit raw archives, extracted sensor arrays, patient-level records or restricted data to GitHub.
