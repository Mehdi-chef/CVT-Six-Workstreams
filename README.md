# CVT-Six-Workstreams

Central knowledge base, historical recovery, and execution framework for the six CVT MRI data-preparation Workstreams.

## Mission
Design a reproducible pipeline from raw MRI/DICOM input to annotation-ready data.

## Six Workstreams
1. Metadata Extraction & QC
2. DICOM Anonymization
3. Sequence Classification & Sorting
4. DICOM-to-NIfTI Conversion
5. MRI Preprocessing
6. Annotation & Model Preparation (annotation readiness only)

Model architecture comparisons and model training are outside the current pipeline scope. The annotation method (technician or automated system) remains undecided.

## Core governance
Historical sources are evidence and starting points—not a complete specification or a limit on future design. At the start of every Workstream, relevant upstream decisions must be reviewed and reconfirmed with the user. Redesign is allowed when justified and approved.

## Current baseline
The working MRI taxonomy is 20 main categories plus Flair 30, DWI_1, and DWI_2 (23 total). See [Sequence Taxonomy Baseline](05_SHARED_RESOURCES/MRI_CATEGORY_SCHEMA/SEQUENCE_TAXONOMY_BASELINE.md).

Three historical preprocessing variants are retained separately as comparison references; no production pipeline is approved yet.

## Navigation
- [Project Overview](00_PROJECT_GOVERNANCE/PROJECT_OVERVIEW.md)
- [Project Rules](00_PROJECT_GOVERNANCE/PROJECT_RULES.md)
- [Project Status](PROJECT_STATUS.md)
- [Project Instructions](01_PROMPTS_AND_INSTRUCTIONS/01_PROJECT_INSTRUCTIONS.md)
- [Master Chat Prompt](01_PROMPTS_AND_INSTRUCTIONS/02_MASTER_CHAT_PROMPT.md)
- [Archive Chat Prompt](01_PROMPTS_AND_INSTRUCTIONS/03_ARCHIVE_CHAT_PROMPT.md)
- [Historical Recovery Master](02_HISTORICAL_RECOVERY/HISTORICAL_RECOVERY_MASTER.md)
- [Unresolved Items](02_HISTORICAL_RECOVERY/UNRESOLVED_ITEMS.md)
- [Six Workstreams](04_WORKSTREAMS/README.md)

## Data safety
No patient data, masks, PHI, credentials, or private mapping files belong in this public repository.
