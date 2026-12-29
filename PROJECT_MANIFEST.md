# Project Manifest

## Project identity
- **Name:** CVT-Six-Workstreams
- **Purpose:** Design and document a reproducible CVT MRI data-preparation pipeline from raw DICOM/MRI to annotation-ready data.
- **Current phase:** Historical recovery and Workstream architecture definition.
- **Last updated:** 2026-12-29

## Workstream inventory
| ID | Name | Primary input | Intended output |
|---|---|---|---|
| WS01 | Metadata Extraction & QC | Raw DICOM | Metadata inventory and QC evidence |
| WS02 | DICOM Anonymization | QC-reviewed DICOM | De-identified DICOM and verification evidence |
| WS03 | Sequence Classification & Sorting | Reviewed/anonymized DICOM | Taxonomy-organized series and review manifest |
| WS04 | DICOM-to-NIfTI Conversion | Approved sorted DICOM | NIfTI volumes and geometry/provenance report |
| WS05 | MRI Preprocessing | Converted NIfTI | Harmonized volumes and preprocessing QC |
| WS06 | Annotation & Model Preparation | Harmonized volumes | Annotation-ready handoff package |

## Current confirmed constraints
- Active scope is the six data-preparation Workstreams only.
- Model architecture/training experiments are outside this pipeline.
- Annotation is the endpoint; manual vs automated annotation is undecided.
- The working taxonomy is 20 main categories plus Flair 30, DWI_1, and DWI_2.
- Three preprocessing variants are preserved independently; none is declared production-ready.
- Relevant upstream decisions must be reconfirmed at each Workstream boundary.
- Historical sources are evidence, not the full specification or a limit on redesign.

## Repository structure
See README.md and the project tree. Workstream-specific details are maintained in each WORKSTREAM_MANIFEST.md.

## Current limitations
The repository currently contains the governance layer, project prompts, Workstream manifests, taxonomy baseline, historical recovery summary, and source catalog. Individual historical code files and some generated reports still require a dedicated transfer and safety-review pass. No patient data or sensitive outputs are to be committed.
