# WildfireWatch shared data release

Release: 2026-11-18

This folder contains a copy of the existing project `data/` tree. Source files in the repository were not modified. `SHA256SUMS.csv` records each copied file's relative path, byte size, and SHA-256; the copied file hashes were checked against the source during staging.

For model training and evaluation, the required inputs are:

- `data/processed/ml/township_day_dataset.parquet`
- `data/processed/ml/feature_columns.csv`

The full tree also includes the approved study-area list, the validated full-weather dataset and completeness sidecar, source/intermediate data, and existing pilot artifacts. The pilot artifacts are historical; use the `study_area_full` weather output and final ML panel for current work.

## Use with a Git checkout

1. Sync or download this release from the shared OneDrive folder.
2. Copy its `data/` folder into the root of your `Wildfire-Watch` checkout, alongside `config/`, `scripts/`, and `src/`.
3. Verify the files against `SHA256SUMS.csv` if needed.
4. Do not add the copied data to Git; the repository intentionally ignores these datasets.

The OneDrive folder owner still needs to grant teammates access using OneDrive's Share controls.
