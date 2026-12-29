# WS04 — DICOM-to-NIfTI Conversion

**Status:** HISTORICAL SOURCE RECOVERED; REAL-DATA VALIDATION NOT RECOVERED; DESIGN NOT APPROVED.

## Objective
Convert approved sorted DICOM series to NIfTI while preserving image geometry, orientation, acquisition identity, and provenance.

## Historical sources
CVT_Preprocessing_v1/cvt_preprocess.py (dcm2niix integration); historical package requirements and synthetic validation notes.

## Historical evidence
The recovered package integrates dcm2niix with downstream preprocessing operations. Documented validation is synthetic-data validation only; the archive does not establish a successful real-CVT conversion run.

## Inputs
Approved sorted DICOM series from WS03 and a versioned conversion configuration.

## Outputs
NIfTI volumes, conversion manifest, logs, and geometry QC report.

## Dependencies
WS01–WS03. Confirm input taxonomy and anonymization decisions before conversion design.

## QC / validation
Validate dimensions, spacing, orientation, affine, slice count, series-to-output identity, missing/duplicate outputs, and readable NIfTI files.

## Acceptance criteria
NOT YET APPROVED. Real-data validation and conversion options remain to be confirmed.

## Open items
See 02_HISTORICAL_RECOVERY/UNRESOLVED_ITEMS.md — WS04.

## Approval gate
Before WS05 design, reconfirm upstream category/series decisions and approve geometry/provenance requirements.
