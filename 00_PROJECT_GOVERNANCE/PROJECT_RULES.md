# Project Rules

## Active scope
The current project designs a six-workstream MRI data-preparation pipeline from raw DICOM/MRI input to annotation-ready data:
1. WS01 Metadata Extraction & QC
2. WS02 DICOM Anonymization
3. WS03 Sequence Classification & Sorting
4. WS04 DICOM-to-NIfTI Conversion
5. WS05 MRI Preprocessing
6. WS06 Annotation & Model Preparation (currently annotation/data preparation only).

Model architecture design, model training, ResNet/EfficientNet/ViT comparison, frozen/unfrozen experiments, and loss-function comparison are outside the current six-workstream scope. Annotation execution modality (technician vs automated system) is undecided.

## Historical evidence is not the design boundary
Recovered files and prior decisions are evidence and starting references, not an exhaustive specification and not a restriction on future design. The pipeline may be redesigned or redefined when appropriate.

At the beginning of each Workstream:
1. Review relevant historical sources and provenance.
2. Identify assumptions, conflicts, version differences, and missing evidence.
3. Revisit decisions from all upstream Workstreams that affect this stage.
4. Present those decisions to the user and obtain renewed confirmation.
5. Propose redefinition where needed; do not silently carry forward a weak historical choice.
6. Obtain approval before freezing the Workstream design or implementation plan.

A previous approval is not automatically permanent if a downstream dependency reveals a conflict.

## Evidence labels
- USER-CONFIRMED: explicitly confirmed by the user.
- SOURCE-OBSERVED: directly present in a recovered source.
- HISTORICAL-IMPLEMENTATION: behavior in a particular historical version.
- PROPOSED: new design awaiting approval.
- UNKNOWN / NOT RECOVERED: not established.
- SUPERSEDED: historically present but replaced by a later decision.

Never present a historical implementation as a current user-approved requirement without confirmation.

## Preserve history
Keep historical source versions separate and unchanged where practical. Do not silently merge, rename, or overwrite them. Store any future approved integrated implementation separately. Record provenance, version/date, SHA-256, and validation status. A source file is not proof of successful execution; synthetic validation is not real-data validation.

## Public repository safety
Never commit DICOM/NIfTI patient data, masks, patient-identifying information, private identifiers, credentials, de-identification mapping files, or sensitive execution outputs. Inspect code and logs for PHI, absolute paths, credentials, and machine-specific assumptions. Exclude bytecode, caches, temporary files, and generated outputs. Check licenses before publishing third-party material.

## Unknowns and changes
Do not invent missing steps, category names, parameters, execution outcomes, or acceptance criteria. Record UNKNOWN and the evidence needed to resolve it. Record changes in the decision log with date, rationale, affected Workstreams, and status.

## Approval lifecycle
Draft → source audit → upstream confirmation → user review → approved design → implementation plan. Do not mark a Workstream COMPLETE merely because a historical script exists.
