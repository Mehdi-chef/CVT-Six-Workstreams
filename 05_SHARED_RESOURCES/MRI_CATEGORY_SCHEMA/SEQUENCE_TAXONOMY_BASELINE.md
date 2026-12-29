# MRI Sequence Taxonomy — Working Baseline (23 Categories)

**Status:** USER-CONFIRMED WORKING BASELINE on 2026-12-29; revisable by explicit later decision.  
**Primary implementation evidence:** earliest historical organize_dicom.py WANTED_CLASSES.  
**Additional naming decisions:** 2026-12-29 final handoff addendum and decision-log addendum.

The user confirmed that work should proceed with 20 main categories plus three additional categories. This replaces the earlier archive statement that the 20-category candidate was awaiting confirmation. It does not mean every sorting behavior or alias is already specified.

## A. Twenty main categories
The following 20 names are reproduced from the historical WANTED_CLASSES set:

| # | Category |
|---:|---|
| 1 | ADC |
| 2 | DWI |
| 3 | dDWI |
| 4 | eDWI |
| 5 | Flair |
| 6 | GRE-FFE |
| 7 | MRVREC |
| 8 | MRVSource |
| 9 | T1WAXI |
| 10 | T1WCOR |
| 11 | T1WSAJ |
| 12 | T1WGADFFEAXI |
| 13 | T1WGADFFECOR |
| 14 | T1WGADFFESAJ |
| 15 | T1WGADSEAXI |
| 16 | T1WGADSECOR |
| 17 | T1WGADSESAJ |
| 18 | T2WAXI |
| 19 | T2WCOR |
| 20 | T2WSAJ |

## B. Three additional categories
| # | Canonical category | Rule currently established |
|---:|---|---|
| 21 | Flair 30 | Separate FLAIR category. Canonical name has one literal space before numeric 30. Not FlairC, Flair30, Flair_30, or Flair-30. |
| 22 | DWI_1 | Second independent DWI acquisition. Keep separate; do not concatenate with DWI. |
| 23 | DWI_2 | Third independent DWI acquisition. Keep separate; do not concatenate with DWI or DWI_1. |

## C. Orientation and historical aliases
- The 20 main categories encode axial/coronal/sagittal orientations for T1/T2 families (AXI/COR/SAJ).
- Later v4.x sorter versions also contain FlairAXI, FlairCOR, and FlairSAJ. These are historical/implementation labels that must be mapped and reviewed in WS03. They are not silently counted as additional members of the 23-category baseline.
- Historical Flair30 must be preserved in source provenance and mapped deliberately to canonical Flair 30 in a future integration layer.
- Historical DWI-1 is not automatically the canonical name for DWI_1. Preserve it as a historical label and map it deliberately after confirming series semantics.
- The 2026-12-29 decision specifies first, second, and third independent DWI acquisitions as DWI, DWI_1, DWI_2. Ordering beyond three acquisitions remains unspecified.

## D. Do not infer missing behavior
The 23-category baseline establishes working category names, not a complete classification algorithm. Vendor-specific rules, sequence thresholds, duplicate-series policy, study-level selection, and ambiguous-series resolution remain to be designed and approved in WS03.

## E. Change control
Any taxonomy change must identify affected categories and aliases, explain the reason, assess downstream impact, obtain user confirmation, and be recorded in the decision log.
