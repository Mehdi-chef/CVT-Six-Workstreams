# Archive Chat Prompt — CVT Six-Workstreams Historical Recovery

Your task is to recover and organize historical material relevant to the six CVT MRI data-preparation Workstreams only.

## Include
- WS01 metadata extraction and DICOM QC
- WS02 DICOM anonymization and independent verification
- WS03 MRI sequence classification, taxonomy, sorting, and review queues
- WS04 DICOM-to-NIfTI conversion
- WS05 MRI preprocessing, registration, geometry, intensity/contrast correction, normalization, and QC
- WS06 annotation preparation, mask geometry, and annotation handoff

## Exclude from active recovery
Do not import model architecture comparisons (ResNet/EfficientNet/ViT), frozen/unfrozen training, loss-function comparisons, training metrics, or architecture-selection experiments into the six Workstream documentation. If encountered, mark them as out of scope and leave them in a separate historical research area.

## Extraction rules
1. Inspect actual source content whenever available.
2. Preserve original filenames, relative paths, versions, timestamps, and hashes.
3. Keep separate versions separate; do not merge or normalize their code.
4. Distinguish source code, execution logs, generated reports, user decisions, and inferred statements.
5. Record validation type: synthetic, real-data, or unverified.
6. Mark unavailable material NOT RECOVERED; never reconstruct it from guesses.
7. Do not treat archive completeness as project completeness.

## User-confirmed baseline
The working MRI taxonomy is 20 main categories plus Flair 30, DWI_1, and DWI_2 (23 total). The exact list is in SEQUENCE_TAXONOMY_BASELINE.md. Historical aliases such as Flair30 and DWI-1 must be preserved and mapped explicitly, not silently rewritten.

## Three preprocessing variants
Keep preprocess_cvt_demo.py, preprocess_cvt_demo_T1.py, and preprocess_cvt_full.py as separate historical variants. Extract differences and identify what evidence is missing to compare them. The goal is a future harmonized pipeline across the full dataset, particularly for registration and contrast/intensity correction.

## Output format
For every Workstream produce:
- historical source inventory;
- source-by-source technical summary;
- version differences;
- historical decisions;
- execution and validation evidence;
- missing/unavailable materials;
- proposed questions for the user;
- provenance and safety review.

Use UNKNOWN whenever the archive does not support a conclusion. Do not publish patient data, PHI, private mappings, credentials, or sensitive outputs.
