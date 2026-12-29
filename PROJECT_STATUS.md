# Project Status

**Last updated:** 2026-12-29  
**Repository:** CVT-Six-Workstreams  
**Current phase:** Historical recovery and Workstream architecture definition

## Objective
Design a reproducible data-preparation pipeline that takes raw CVT MRI/DICOM data through six preparation Workstreams and makes it ready for the annotation stage.

## In scope
WS01 Metadata Extraction & QC; WS02 DICOM Anonymization; WS03 Sequence Classification & Sorting; WS04 DICOM-to-NIfTI Conversion; WS05 MRI Preprocessing and harmonization; WS06 annotation/data preparation and handoff readiness.

## Explicitly out of scope
ResNet/EfficientNet/ViT architecture selection or comparison, model training, loss-function comparisons, frozen/unfrozen experiments, clinical model performance claims, and deciding manual vs automated annotation.

## Working principles
1. Historical material is evidence, not a complete or restrictive specification.
2. Each Workstream begins with a review and renewed confirmation of relevant upstream decisions.
3. Redesign is allowed; do not preserve a weak historical choice merely because it exists.
4. Historical code versions remain separate from any future approved integrated pipeline.
5. Unknown or unverified facts remain explicitly UNKNOWN.

## Sequence taxonomy baseline
The user has confirmed a working baseline of 23 categories: the 20-entry historical WANTED_CLASSES set from the earliest sorter, plus Flair 30, DWI_1, and DWI_2. See 05_SHARED_RESOURCES/MRI_CATEGORY_SCHEMA/SEQUENCE_TAXONOMY_BASELINE.md. This baseline is revisable by later explicit decision.

Orientation-specific labels such as FlairAXI, FlairCOR, and FlairSAJ occur in later sorter versions. Preserve and map them during WS03 review; do not silently change the 23-category count.

## Evidence status
Historical archive reviewed at inventory level. Core sources for WS01–WS05 and annotation-preparation utilities identified. Three preprocessing variants are preserved independently; none is declared the production pipeline. Full real-data execution evidence, some QC reports, and complete annotation-tool history remain incomplete.

## Next phase
Complete the Workstream-specific historical source catalog, review each Workstream in dependency order, reconfirm upstream assumptions, and develop an integrated design for user review.
