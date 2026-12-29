# Historical Preprocessing Variants

The following three scripts were supplied in the historical archive and are retained as independent alternatives. They were used in a prior preprocessing/annotation workflow, but their existence does not establish that one is the approved integrated pipeline.

## Variant A — preprocess_cvt_demo.py
- T1WAXI is the mandatory reference.
- Rigid registration is applied to selected sequences, including T2WAXI and Flair.
- T2WSAJ and T2WCOR are retained in native and header-resampled alternatives.
- N4 bias correction, percentile normalization, histogram matching, and registration QC overlays are described in the source README.

## Variant B — preprocess_cvt_demo_T1.py
- Adds a T1-only execution mode.
- In that mode histogram matching is limited to T1.
- Copies final T1 volumes into an annotation-oriented output directory with patient/label-based filenames.

## Variant C — preprocess_cvt_full.py
- Expands the output set to include GRE, mapped to the input folder GRE-FFE.
- Adds an end-of-run summary and HTML QC sheet.
- Also supports the T1-only mode.

## Shared historical choices (not approved global requirements)
The accompanying README records CPU SimpleITK processing, 0.5 mm in-plane spacing, 448×448 center crop, T1 z-geometry retention, selected rigid Mattes mutual-information registration, N4 correction, foreground percentile normalization, and a second-phase histogram-matching operation. The same README explicitly distinguishes researcher choices from claims about the Yang et al. paper.

## Important boundaries
- The scripts are not merged.
- The literal historical sequence key Flair is not automatically replaced by the newer category name Flair 30.
- T2WSAJ and T2WCOR behavior must be assessed rather than assumed to be equivalent to axial registration.
- No production pipeline is approved.
- No claim is made that these scripts have been re-run on the complete current dataset.
- The missing prepare setup script and complete annotation-tool protocol remain unresolved.
