# Reusable source utilities

The `src/precommit_twin/` package contains small reusable helpers for validation, metrics, trust-aware virtual-state calculations and run manifests. These utilities are not yet wired into every function in the original T1/T2/T3 notebooks.

The original Colab notebooks remain the authoritative experiment entry points. Any future refactor should be checked against the original functions using identical fixtures, then rerun affected experiments and document numerical differences.
