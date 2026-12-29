# WS05 — MRI Preprocessing

**Status:** MULTIPLE HISTORICAL VARIANTS RECOVERED; NO PRODUCTION PIPELINE APPROVED.

## Objective
Develop a harmonized preprocessing specification for the MRI dataset, including registration, geometry handling, bias/contrast correction, normalization, and QC, so that all intended data are prepared consistently for annotation.

## Historical sources
CVT_Preprocessing_v1/cvt_preprocess.py; cvt_mask_tools.py; preprocess_cvt_demo.py; preprocess_cvt_demo_T1.py; preprocess_cvt_full.py.

## User context
The three demo/T1/full variants were used to preprocess data on which annotation work has already been performed. They are valuable comparison references. The current goal is to harmonize the entire dataset, including registration and contrast-related operations, not to assume one historical script is definitive.

## Historical distinctions
The three scripts remain separate. Documented differences include T1 reference handling, optional T1-only mode, GRE output inclusion, histogram-matching behavior, and QC outputs. The variants use CPU SimpleITK processing; their README records 0.5 mm in-plane spacing, 448×448 center crop, and T1 z-geometry retention. T2W coronal/sagittal handling differs from rigidly registered sequences; native and T1-grid/header-resampled alternatives are retained. These are historical implementation details, not automatically approved global requirements.

## Inputs
Validated NIfTI volumes from WS04, approved sequence mapping, and a versioned preprocessing specification.

## Outputs
Harmonized MRI volumes, geometry/provenance metadata, registration and intensity QC, and annotation-ready candidates.

## Dependencies
WS01–WS04. Reconfirm taxonomy, conversion geometry, and series selection before defining preprocessing.

## QC / validation
Compare registration overlays, transform plausibility, image geometry, intensity distributions, contrast consistency, interpolation effects, and native-vs-registered outputs.

## Acceptance criteria
NOT YET APPROVED. Must be designed with the user after a side-by-side audit of the historical variants and representative data.

## Open items
See 02_HISTORICAL_RECOVERY/UNRESOLVED_ITEMS.md — WS05.

## Approval gate
Before WS06 design, reconfirm upstream assumptions and approve the common geometry/intensity/registration specification.
