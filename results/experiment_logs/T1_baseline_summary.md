# T1 baseline execution summary

- Dataset branch: REHAB / assessment.
- Observations: 5,994 from 222 assessment folders × 27 retained movements.
- Grouping: assessment-folder grouped, not patient grouped.
- Five folds; deep models enabled on CPU in the recorded run.
- Movement-specific Extra Trees: accuracy 0.925592, balanced accuracy 0.912182, macro-F1 0.912513, QWK 0.942512, ordinal MAE 0.076410.
- Early-fusion Extra Trees: accuracy 0.912579, balanced accuracy 0.898167, macro-F1 0.898844, QWK 0.926069.
- Deep models: modality GAT macro-F1 0.764730; BiGRU 0.729319; CNN 0.722034.
- Integrity and state-update experiments used synthetic counterfactual corruptions.

See [results](../../docs/results.md) and the T1 notebook for full experiment definitions and limitations.
