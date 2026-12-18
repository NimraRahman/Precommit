# Limitations and future work

## 1. Patient identity and validation

The experiments group by assessment folder/sample ID, not verified patient identity. The dataset has 222 assessment folders from 120 people, but no verified sample-to-patient crosswalk was available. The same participant may therefore occur across folds. Current metrics do not establish patient-independent generalisation.

**Next step:** obtain an authoritative provider crosswalk and rerun patient-grouped outer validation. Never infer patient identity from folder numbers.

## 2. Clinical score coverage

The model uses 27 retained FMA-derived assessment items with a sum from 0–54, not the full 33-item FMA-UE.

**Next step:** verify item mapping and score completeness before making full-scale FMA-UE claims.

## 3. No longitudinal recovery result

Baseline-to-discharge forecasting was skipped because visits could not be linked reliably.

**Next step:** only run longitudinal forecasting with a verified patient/visit manifest and patient-level validation.

## 4. Counterfactual attack realism

Integrity experiments inject controlled changes into processed sensor signals. They do not test real device compromise, malicious firmware, authenticated transport, packet-level replay or adversarial access to a live clinical system.

**Next step:** build a controlled, ethically approved hardware-in-the-loop testbed with documented threat models and realistic benign variation.

## 5. Detector limitations

At the selected 5% clean false-rejection operating point, the best T3 detector has cyber-manipulation recall of about 46.3% and false acceptance of about 53.7%. This is not adequate evidence of a robust defence.

**Next step:** evaluate calibrated uncertainty, unseen manipulation families, temporal detection, sensor-specific fault models and prevalence-sensitive metrics.

## 6. Virtual state is not a full digital twin

The present state represents movement-score estimates and update metadata. It does not model patient-specific anatomy, joint kinematics, muscle dynamics or a clinically validated longitudinal recovery trajectory.

**Next step:** develop an anatomically grounded patient-specific representation with validated biomechanical constraints, uncertainty propagation and clinician review. Any extension should preserve privacy, integrity and safe update semantics.

## 7. Trust-gate limitations

The combined policy reduces update coverage and still accepts contaminated updates under multi-sensor corruption. The simulated freshness signal is an oracle, not cryptographic authentication.

**Next step:** evaluate correlated failures, compromised sensors, common-mode manipulation, cryptographic provenance and fail-safe review pathways.

## 8. Clinical and human-centred validation

No prospective clinical study, clinician-in-the-loop assessment, usability study or deployment safety case has been completed.

**Next step:** involve rehabilitation clinicians and people with lived experience in defining meaningful outputs, review workflows, consent, accessibility and acceptable uncertainty.

## 9. Exercise transfer

The recorded exercise-transfer experiment was skipped after strict validation detected a corrupted NPY file. No result should be inferred.

**Next step:** reacquire and independently validate the source file before rerunning transfer experiments.
