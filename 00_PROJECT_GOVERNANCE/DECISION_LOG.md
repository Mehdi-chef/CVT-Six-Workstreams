# Decision Log

| Date | ID | Decision | Status | Notes |
|---|---|---|---|---|
| 2026-12-29 | SCOPE-001 | Active project scope is the six data-preparation Workstreams from raw MRI/DICOM to annotation readiness. | USER-CONFIRMED | Model architecture/training experiments excluded. |
| 2026-12-29 | SCOPE-002 | Annotation is the pipeline endpoint; manual vs automated annotation is undecided. | USER-CONFIRMED | Do not decide implementation modality in current phase. |
| 2026-12-29 | TAX-001 | Use 20 main categories plus Flair 30, DWI_1, and DWI_2 as the working 23-category baseline. | USER-CONFIRMED | Exact list in SEQUENCE_TAXONOMY_BASELINE.md; revisable. |
| 2026-12-29 | PREP-001 | Preserve preprocess_cvt_demo.py, preprocess_cvt_demo_T1.py, and preprocess_cvt_full.py as independent variants. | SOURCE-OBSERVED / USER-CONTEXT | No production variant approved. |
| 2026-12-29 | GOV-001 | Reconfirm relevant upstream decisions at the beginning of each Workstream; allow redefinition. | USER-CONFIRMED | Historical archive is evidence, not design boundary. |
