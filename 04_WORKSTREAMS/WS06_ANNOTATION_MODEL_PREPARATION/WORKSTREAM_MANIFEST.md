# WS06 — Annotation & Model Preparation

**Status:** ANNOTATION-PREPARATION SOURCES PARTIALLY RECOVERED; DESIGN NOT APPROVED.

## Objective
Prepare harmonized MRI data and associated metadata/geometry for a controlled annotation handoff.

## Current scope
Annotation-ready image organization and naming; geometry/orientation consistency; mask geometry utilities and alignment checks; annotation handoff metadata and QC.

## Explicit exclusions
Choosing ResNet/EfficientNet/ViT or another architecture; model training, loss design, frozen/unfrozen experiments, and performance comparison; deciding whether annotation is performed by a technician or an automated system.

## Historical sources
cvt_mask_tools.py; the three preprocessing variants, especially the T1-focused variant's annotation output behavior; Final_Mask_Preparation_Workflow README.

## Historical evidence and limitations
The T1-focused variant copies final T1 volumes into annotate_T1/ with patient/label-based filenames. The archive does not contain the associated prepare setup script, generated NIfTI outputs, QC images, or complete 3D Slicer/ITK-SNAP protocol. The scripts are source evidence, not proof of a completed run.

## Inputs
Approved harmonized volumes and geometry/provenance reports from WS05.

## Outputs
Annotation-ready handoff package, image/mask geometry specification, manifest, and QC checklist. Exact schemas require user approval.

## Dependencies
WS01–WS05. Reconfirm upstream category, geometry, and intensity decisions before designing annotation preparation.

## QC / validation
Verify orientation, affine, voxel spacing, dimensions, image/mask alignment, filename-to-manifest consistency, and absence of patient-identifying public metadata.

## Acceptance criteria
NOT YET APPROVED.

## Open items
See 02_HISTORICAL_RECOVERY/UNRESOLVED_ITEMS.md — WS06.

## Approval gate
This Workstream ends at annotation readiness. Annotation execution modality remains undecided.
