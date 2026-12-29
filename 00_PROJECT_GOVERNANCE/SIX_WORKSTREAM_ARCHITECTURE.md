# Six-Workstream Architecture

## Data flow
Raw MRI/DICOM → WS01 Metadata Extraction & QC → WS02 DICOM Anonymization → WS03 Sequence Classification & Sorting → WS04 DICOM-to-NIfTI Conversion → WS05 MRI Preprocessing → WS06 Annotation & Model Preparation → annotation-ready handoff.

The arrows describe the intended dependency order, not an already validated implementation. Workstream boundaries and ordering may be revisited with the user.

## Scope boundary
WS06 prepares data for annotation. The annotation execution method remains undecided. Model architecture and training are not part of this pipeline.

## Revalidation gates
At the start of WS02, reconfirm WS01 decisions. At WS03, reconfirm WS01–WS02. At WS04, reconfirm WS01–WS03. At WS05, reconfirm WS01–WS04. At WS06, reconfirm WS01–WS05. Redefine earlier decisions when justified and approved.
