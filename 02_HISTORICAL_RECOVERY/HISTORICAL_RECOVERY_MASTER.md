# Historical Recovery Master — Six Data-Preparation Workstreams

**Recovery basis:** user-provided CVT_Historical_Archive_Final_Updated_20261229.zip and user's scope clarification on 2026-12-29.  
**Purpose:** recover the history needed to design the six-workstream raw-MRI-to-annotation-ready pipeline.  
**Limit:** curated Workstream recovery, not complete recovery of every CVT conversation or model experiment.

## 1. Pipeline boundary
Raw DICOM/MRI → metadata extraction/QC → anonymization → sequence classification/sorting → DICOM-to-NIfTI conversion → MRI preprocessing/harmonization → annotation-ready handoff.

Annotation execution modality (technician vs automated system) is undecided. Architecture design and model training are outside this pipeline's current scope.

## 2. Workstream recovery summary
| Workstream | Recovered sources | Main evidence gaps |
|---|---|---|
| WS01 Metadata Extraction & QC | qc_dicom.py v4.0; qc_summary.json snapshot | Referenced QC CSV/JSON outputs and complete review exports not recovered |
| WS02 DICOM Anonymization | Two anonymizer source versions; independent verifier | Original full run logs/report for reported 839-file run not recovered; pixel-level review evidence incomplete |
| WS03 Sequence Classification & Sorting | Initial sorter plus v4, v4.1, v4.2, v4.3; current 23-category baseline | Generated profile/review/unknown reports not recovered; historical-to-current label mapping requires review |
| WS04 DICOM-to-NIfTI | CVT_Preprocessing_v1/cvt_preprocess.py with dcm2niix integration | Real-CVT conversion execution evidence not recovered; package validation is synthetic-only |
| WS05 MRI Preprocessing | CVT_Preprocessing_v1 source; three separate demo/T1/full variants; mask utility | Variants not compared under one common test; no production pipeline approved |
| WS06 Annotation & Model Preparation | cvt_mask_tools.py; annotation handoff behavior in T1-focused preprocessing variant | Complete 3D Slicer/ITK-SNAP protocol and mask-generation history not recovered; model/architecture sources excluded |

## 3. Recovered decisions relevant to this pipeline
- Raw DICOM source is read-only; sorting copies rather than moves/renames source data.
- Header-only QC cannot certify anatomy, image quality, or clinical labels.
- Enhanced/multi-frame MR and ambiguous diffusion cases require review rather than silent assumptions.
- Metadata anonymization does not establish that burned-in pixel PHI is absent.
- Independent DWI acquisitions remain separate: DWI, DWI_1, DWI_2.
- Canonical category name is Flair 30 (space + numeric 30); historical Flair30 remains in historical source files.
- Three user-supplied preprocessing scripts remain separate alternatives until execution and QC evidence supports integration.
- Synthetic validation is not proof of conversion or registration quality on real CVT MRI.

## 4. Taxonomy
See 05_SHARED_RESOURCES/MRI_CATEGORY_SCHEMA/SEQUENCE_TAXONOMY_BASELINE.md. The current user-confirmed baseline is 20 historical main categories plus Flair 30, DWI_1, and DWI_2. Later sorter-only orientation labels must be mapped deliberately rather than silently counted or discarded.

## 5. Three preprocessing variants
The archive contains preprocess_cvt_demo.py, preprocess_cvt_demo_T1.py, and preprocess_cvt_full.py. They are preserved as separate historical variants. Documented differences include T1 reference handling, optional T1-only mode, GRE inclusion, histogram matching, and QC outputs. None is definitive. The user's broader objective is to harmonize registration, contrast correction, and preprocessing across the dataset, using these versions as evidence and test candidates.

## 6. Exclusions
ResNet/EfficientNet/ViT comparisons, frozen/unfrozen architecture experiments, loss-function comparisons, model performance, and model-training pipelines are not part of the current six-workstream design. Only reusable annotation/data-preparation utilities are in scope, subject to review.

## 7. Recovery limitations
- QC/organizer reports such as flair_profiles.csv, protocol_review.csv, issues.csv, series_qc.csv, record_qc.csv, remaining_unknown.csv, and duplicate/identity-link reports are referenced but were not present in the archive.
- Complete anonymization execution logs and pixel-PHI visual review evidence are not recovered.
- Real-data DICOM-to-NIfTI validation evidence is not recovered.
- Full annotation-tool protocol and historical masks are not recovered.
- Source code is not proof that every version was run successfully.

## 8. Design rule
Every Workstream must be re-reviewed in dependency order. Before designing a downstream Workstream, revisit and obtain user confirmation for relevant upstream decisions. Historical recovery is not a substitute for current requirements elicitation.
