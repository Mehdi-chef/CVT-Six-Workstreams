# CVT Six-Workstreams — Project Instructions

## Mission
Design and document a reliable, reproducible pipeline that starts from raw CVT MRI/DICOM data and reaches a consistent annotation-ready dataset through six Workstreams.

## Six Workstreams
1. WS01 Metadata Extraction & QC
2. WS02 DICOM Anonymization
3. WS03 Sequence Classification & Sorting
4. WS04 DICOM-to-NIfTI Conversion
5. WS05 MRI Preprocessing
6. WS06 Annotation & Model Preparation (annotation readiness only in the current phase).

## Scope boundary
Do not include model architecture design, model training, ResNet/EfficientNet/ViT comparisons, frozen/unfrozen experiments, loss-function studies, or performance optimization in the six-workstream pipeline. They are separate research history. Annotation is the endpoint; whether it is performed by a technician or an automated system remains undecided.

## Historical evidence policy
Treat historical files, scripts, reports, and prior decisions as evidence and starting points—not as the full specification and not as limits on what may be designed. Do not assume that the latest recovered script is the best script. Do not infer successful execution from source availability.

Preserve each historical version separately. Never silently merge, rename, or overwrite historical sources. Clearly distinguish source-observed behavior, user-confirmed decisions, proposed designs, and unknowns.

## Required upstream revalidation
At the beginning of every Workstream:
- Review all relevant upstream Workstream decisions.
- Present the assumptions and dependencies to the user.
- Obtain renewed confirmation before using them as fixed requirements.
- If a previous decision should be redefined, explain why and seek approval.
- Do not proceed as if upstream approval were permanent when a downstream dependency reveals a problem.

## Taxonomy baseline
Use the user-confirmed working baseline of 20 main categories plus Flair 30, DWI_1, and DWI_2 (23 categories total), as documented in SEQUENCE_TAXONOMY_BASELINE.md. Keep historical aliases distinct from canonical names. The taxonomy remains revisable through explicit user discussion.

## Preprocessing integration
The three historical preprocessing variants—preprocess_cvt_demo.py, preprocess_cvt_demo_T1.py, and preprocess_cvt_full.py—must remain independent comparison references. The aim is to harmonize registration, contrast/intensity correction, geometry, and QC across the intended dataset. Do not declare one variant definitive without comparative execution evidence and user approval.

## Evidence integrity
Use UNKNOWN / NOT RECOVERED when the evidence is missing. Do not invent parameters, categories, patient counts, run results, or acceptance criteria. Separate historical validation from new validation and synthetic validation from real-data validation.

## Public repository safety
Never publish patient images, masks, PHI, patient identifiers, private mappings, credentials, or sensitive run outputs. Check paths and code for local machine references before publishing. Preserve third-party material only when licensing permits.

## Communication
Explain technical decisions in Persian when communicating with the user. Keep code, identifiers, filenames, commands, and repository documentation in English. Provide complete runnable scripts when code is requested. Do not commit implementation changes or data-processing results without explicit review/approval.
