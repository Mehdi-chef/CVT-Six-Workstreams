# WS03 — Sequence Classification & Sorting

**Status:** HISTORICAL SOURCES RECOVERED; 23-CATEGORY BASELINE USER-CONFIRMED; DESIGN NOT APPROVED.

## Objective
Classify and organize DICOM series into the approved MRI taxonomy while preserving independent acquisitions, study boundaries, provenance, and review states.

## Historical sources
organize_dicom.py; organize_dicom_v4.py; organize_dicom_v4_1.py; organize_dicom_v4_2.py; organize_dicom_v4_3.py.

## Current taxonomy baseline
See 05_SHARED_RESOURCES/MRI_CATEGORY_SCHEMA/SEQUENCE_TAXONOMY_BASELINE.md. It consists of 20 historical main categories plus Flair 30, DWI_1, and DWI_2.

## Historical evidence
Later v4.x code uses review-aware classification and preserves orientation-specific FLAIR labels. Historical Flair30 must not be silently renamed. Earlier DWI behavior differs from later fixed-b-value/review-aware behavior. Independent DWI acquisitions must not be concatenated. Ambiguous repeated/directional diffusion volumes require review.

## Inputs
QC manifest, anonymized DICOM data, approved taxonomy, and user-confirmed classification rules.

## Outputs
Sorted/copy-organized DICOM series, classification manifest, review queue, and traceable mapping from input series to output category.

## Dependencies
WS01 and WS02. Their decisions must be re-confirmed before WS03 design.

## QC / validation
Check provenance, no source mutation, series/UID integrity, category coverage, unknown/review routing, acquisition separation, and output completeness.

## Acceptance criteria
NOT YET APPROVED. Category names are a baseline; the full classification algorithm and thresholds remain to be designed.

## Open items
See 02_HISTORICAL_RECOVERY/UNRESOLVED_ITEMS.md — WS03.

## Approval gate
Before WS04 design, reconfirm WS01/WS02 assumptions, approve taxonomy mappings and acquisition ordering, and review ambiguous-series policy.
