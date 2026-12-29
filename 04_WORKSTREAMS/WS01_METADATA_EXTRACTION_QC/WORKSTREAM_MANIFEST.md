# WS01 — Metadata Extraction & QC

**Status:** HISTORICAL SOURCES RECOVERED; DESIGN NOT APPROVED.

## Objective
Inspect raw DICOM metadata and structural consistency to produce traceable QC evidence before downstream anonymization and sorting.

## Scope
Metadata extraction; study/series/instance inventory; structural consistency and duplicate detection; protocol/sequence review evidence; enhanced/multi-frame MR identification; QC report generation.

## Historical sources
qc_dicom.py (historical v4.0); qc_summary.json (historical snapshot dated 2026-10-27).

## Historical evidence
Read-only QC is documented. Header QC does not establish anatomy, image quality, or clinical labels. Enhanced/multi-frame MR is flagged for review. The historical snapshot reports 98,986 files and 133 records; these are historical values, not current dataset counts.

## Inputs
Raw DICOM directory and approved configuration. Current input layout is not fixed.

## Outputs
Proposed file/series/record inventories, issues, protocol review, and QC summary. Exact schema requires review.

## Dependencies
None upstream within this pipeline.

## QC / validation
Reconcile file counts, unique identifiers, series/instance relationships, metadata completeness, duplicate candidates, and unreadable files. Thresholds require user approval.

## Acceptance criteria
NOT YET APPROVED.

## Open items
See 02_HISTORICAL_RECOVERY/UNRESOLVED_ITEMS.md — WS01.

## Approval gate
Before WS02 design, reconfirm raw-data immutability, QC outputs, scope, and acceptance criteria.
