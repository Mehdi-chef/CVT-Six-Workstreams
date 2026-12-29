# Historical Source Catalog — Six Workstreams

**Source archive:** CVT_Historical_Archive_Final_Updated_20261229.zip  
**Scope:** WS01–WS06 data preparation and annotation readiness only.  
**Important:** this catalog identifies the recovered source artifacts and their original archive paths. It does not claim that every source file has already been published as a standalone file in this repository.

## WS01 — Metadata Extraction & QC
| Artifact | Original archive path | Evidence status |
|---|---|---|
| qc_dicom.py | CVT_Historical_Archive/01_Metadata_QC/qc_dicom.py | Source recovered; historical v4.0 |
| qc_summary.json | CVT_Historical_Archive/01_Metadata_QC/qc_summary.json | Historical QC snapshot; not current cohort data |

Referenced but not recovered as actual output files: protocol_review.csv, issues.csv, series_qc.csv, record_qc.csv, class_summary.csv, series_overview.csv, remaining_unknown.csv.

## WS02 — DICOM Anonymization
| Artifact | Original archive path | Evidence status |
|---|---|---|
| anonymize_cvt_dataset.py | CVT_Historical_Archive/02_Anonymization/anonymize_cvt_dataset.py | Source recovered |
| anonymize_cvt_dataset(1).py | CVT_Historical_Archive/02_Anonymization/anonymize_cvt_dataset(1).py | Separate source version |
| verify_cvt_anonymization.py | CVT_Historical_Archive/02_Anonymization/verify_cvt_anonymization.py | Independent verifier source |

The complete original execution report for the reported 839-file run was not recovered. Metadata checks do not prove absence of burned-in pixel PHI.

## WS03 — Sequence Classification & Sorting
| Artifact | Original archive path | Evidence status |
|---|---|---|
| organize_dicom.py | CVT_Historical_Archive/03_Sequence_Sorting/organize_dicom.py | Earliest sorter; defines 20-entry WANTED_CLASSES |
| organize_dicom_v4.py | CVT_Historical_Archive/03_Sequence_Sorting/organize_dicom_v4.py | Historical v4.0 source |
| organize_dicom_v4_1.py | CVT_Historical_Archive/03_Sequence_Sorting/organize_dicom_v4_1.py | Historical v4.1 source |
| organize_dicom_v4_2.py | CVT_Historical_Archive/03_Sequence_Sorting/organize_dicom_v4_2.py | Historical v4.2 source |
| organize_dicom_v4_3.py | CVT_Historical_Archive/03_Sequence_Sorting/organize_dicom_v4_3.py | Historical v4.3 source |

Referenced but not recovered as actual outputs: flair_profiles.csv, protocol_review.csv, cross_group_candidates.csv, organize_report.csv, duplicate_instances.csv, remaining_unknown.csv and related QC reports.

## WS04 — DICOM-to-NIfTI Conversion
| Artifact | Original archive path | Evidence status |
|---|---|---|
| cvt_preprocess.py | CVT_Historical_Archive/04_DICOM_to_NIfTI/cvt_preprocess.py | Recovered from CVT_Preprocessing_v1 package; integrates dcm2niix and downstream preprocessing |

The package validation is synthetic-data validation only. Real-CVT conversion execution evidence was not recovered.

## WS05 — MRI Preprocessing
| Artifact | Original archive path | Evidence status |
|---|---|---|
| cvt_preprocess.py | CVT_Historical_Archive/05_Preprocessing/cvt_preprocess.py | CVT_Preprocessing_v1 source |
| cvt_mask_tools.py | CVT_Historical_Archive/05_Preprocessing/cvt_mask_tools.py | Geometry/mask utility source; exact behavior requires review |
| requirements_cvt.txt | CVT_Historical_Archive/05_Preprocessing/Preprocessing_v1/CVT_Preprocessing_v1/requirements_cvt.txt | Historical package dependencies |
| VALIDATION.txt | CVT_Historical_Archive/05_Preprocessing/Preprocessing_v1/CVT_Preprocessing_v1/VALIDATION.txt | Synthetic validation notes |
| preprocess_cvt_demo.py | CVT_Historical_Archive/05_Preprocessing/Final_Mask_Preparation_Workflow/preprocess_cvt_demo.py | First supplied demo variant |
| preprocess_cvt_demo_T1.py | CVT_Historical_Archive/05_Preprocessing/Final_Mask_Preparation_Workflow/preprocess_cvt_demo_T1.py | T1-focused variant |
| preprocess_cvt_full.py | CVT_Historical_Archive/05_Preprocessing/Final_Mask_Preparation_Workflow/preprocess_cvt_full.py | Expanded variant with GRE mapping and QC sheet |

The three variants are independent and must remain separate until comparative review. The README and SHA-256 manifest are in the archive's Final_Mask_Preparation_Workflow directory. No production variant has been approved.

## WS06 — Annotation Preparation
| Artifact | Original archive path | Evidence status |
|---|---|---|
| cvt_mask_tools.py | CVT_Historical_Archive/05_Preprocessing/cvt_mask_tools.py | Recovered mask/geometry utility |
| preprocess_cvt_demo_T1.py | CVT_Historical_Archive/05_Preprocessing/Final_Mask_Preparation_Workflow/preprocess_cvt_demo_T1.py | Annotation-oriented T1 output behavior |
| Final_Mask_Preparation_Workflow/README.md | CVT_Historical_Archive/05_Preprocessing/Final_Mask_Preparation_Workflow/README.md | Source provenance and limitations |

The V2/V3 model and training source trees are intentionally excluded from the active six-Workstream pipeline. Full 3D Slicer/ITK-SNAP protocol and mask-generation history remain NOT RECOVERED.

## Excluded historical material
- CVT_T1_Frozen_Loss_Comparison source tree
- CVT V2/V3 model architecture and training packages
- ResNet/EfficientNet/ViT architecture comparison
- Loss-function comparisons, frozen/unfrozen training, model metrics and OOF reports

These are outside the current six-Workstream pipeline, not evidence that the broader research never occurred.

## Publication state
The archive was inspected and the catalog documented. Standalone source-code publication is a separate step: each source must be transferred, reviewed for PHI/local paths/secrets, and checked before it is committed to this public repository.
