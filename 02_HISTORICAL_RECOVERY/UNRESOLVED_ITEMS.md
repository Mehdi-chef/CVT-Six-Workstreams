# Unresolved Items — Six Workstreams

This list intentionally excludes model-architecture and training questions.

## WS01 — Metadata Extraction & QC
- [ ] Recover actual QC outputs: protocol_review.csv, issues.csv, series_qc.csv, record_qc.csv, class_summary.csv, series_overview.csv, remaining_unknown.csv.
- [ ] Recover full historical execution logs and exact command lines.
- [ ] Review qc_summary.json against the intended current cohort; it is historical, not a current count.
- [ ] Define current QC acceptance thresholds with the user.

## WS02 — DICOM Anonymization
- [ ] Recover original full report/log for the historical 839-file / zero-finding result.
- [ ] Recover full context of the reported VR warning and determine whether resolved.
- [ ] Establish pixel-level PHI review evidence; metadata-only checks are insufficient.
- [ ] Confirm current anonymization policy and secure handling of UID/date mapping files.

## WS03 — Sequence Classification & Sorting
- [ ] Review the 23-category baseline and mapping to labels used by sorter v4.x.
- [ ] Recover flair_profiles.csv, protocol_review.csv, cross_group_candidates.csv, organize_report.csv, duplicate_instances.csv, and remaining_unknown.csv.
- [ ] Confirm how FlairAXI, FlairCOR, and FlairSAJ map to the canonical taxonomy.
- [ ] Define acquisition ordering and review behavior beyond three independent DWI acquisitions.
- [ ] Define handling of studies, repeated acquisitions, enhanced MR, missing b-values, and vendor-specific naming.
- [ ] Review compatibility across organizer v4.0–v4.3 and QC manifest versions.

## WS04 — DICOM-to-NIfTI Conversion
- [ ] Recover real-CVT conversion logs and representative output QC.
- [ ] Confirm dcm2niix version/options and provenance capture.
- [ ] Validate orientation, spacing, affine, dimensions, and series-to-output mapping on approved cases.
- [ ] Decide whether conversion remains a separate stage or is cleanly separated from preprocessing.

## WS05 — MRI Preprocessing
- [ ] Recover exact later runtime source/context for preprocess_cvt_full.py if it differs from archived variant.
- [ ] Compare all three supplied preprocessing scripts under a shared test matrix; do not merge before comparison.
- [ ] Verify registration on real CVT MRI, including T2W axial/coronal/sagittal and FLAIR variants.
- [ ] Define common target geometry, interpolation, bias correction, intensity normalization, histogram matching, cropping/resampling, and QC with the user.
- [ ] Reconcile CVT_Preprocessing_v1 with the later three-variant demo workflow.
- [ ] Preserve native and registered/resampled variants until geometry policy is approved.

## WS06 — Annotation Preparation
- [ ] Recover complete 3D Slicer / ITK-SNAP project, protocol, and mask-generation history.
- [ ] Recover the prepare setup script and its environment/configuration if still used.
- [ ] Confirm annotation-ready volume naming, geometry, orientation, and mask alignment requirements.
- [ ] Define handoff package and QC checks; do not decide manual vs automated annotation here.

## Cross-workstream
- [ ] Reconfirm upstream assumptions at the start of each Workstream.
- [ ] Keep historical implementations separate from the proposed integrated pipeline.
- [ ] Keep patient-level data and private logs out of the public repository.
