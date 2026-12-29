# Six Workstreams

The six Workstreams define the data-preparation pipeline from raw MRI/DICOM input to annotation-ready data. They are not six model-development tracks.

1. **WS01 — Metadata Extraction & QC:** inspect DICOM metadata and series/record integrity; produce review evidence.
2. **WS02 — DICOM Anonymization:** de-identify metadata/identifiers and verify the resulting DICOM set; pixel-level PHI requires separate visual review.
3. **WS03 — Sequence Classification & Sorting:** classify MRI series using the approved taxonomy, preserve independent acquisitions, and route ambiguous cases to review.
4. **WS04 — DICOM-to-NIfTI Conversion:** convert approved DICOM series to NIfTI while preserving and validating geometry and provenance.
5. **WS05 — MRI Preprocessing:** harmonize registration, geometry, bias/contrast correction, normalization, resampling/cropping, and QC under an approved specification.
6. **WS06 — Annotation & Model Preparation:** prepare annotation-ready volumes, geometry-consistent masks/metadata, and handoff documentation. Model architecture/training is excluded from the present scope.

## Required design procedure
Before designing a Workstream, review its historical sources and upstream decisions. Reconfirm those decisions with the user. If an assumption should change, propose the change and wait for approval. The recovered archive is not the complete design boundary.

All six manifests are initial evidence-based drafts, not approved implementation specifications.
