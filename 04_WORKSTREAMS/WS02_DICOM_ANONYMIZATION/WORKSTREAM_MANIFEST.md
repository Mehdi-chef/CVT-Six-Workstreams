# WS02 — DICOM Anonymization

**Status:** HISTORICAL SOURCES RECOVERED; DESIGN NOT APPROVED.

## Objective
De-identify DICOM metadata and identifiers under an approved policy while preserving image usability and traceability through secure, non-public mappings.

## Scope
Metadata de-identification; private-tag handling; UID remapping and consistency; independent post-anonymization verification; pixel-level PHI review as a separate concern.

## Historical sources
anonymize_cvt_dataset.py; anonymize_cvt_dataset(1).py; verify_cvt_anonymization.py.

## Historical evidence
Recovered scripts recursively remove or transform selected date/time/person-name/private metadata and remap non-class UIDs. The verifier checks metadata/UID behavior. The scripts warn that burned-in pixel PHI requires separate visual review.

## Inputs
QC-reviewed DICOM data and approved de-identification policy. Secure mapping files must never be published.

## Outputs
An anonymized DICOM dataset, verification report, and securely stored mapping artifact if required by the approved policy.

## Dependencies
WS01 QC outputs and user-approved rules for problematic files.

## QC / validation
Check residual identifying metadata, UID consistency, pixel-data preservation, file readability, and visual-review requirements. Metadata-only checks cannot certify absence of pixel PHI.

## Acceptance criteria
NOT YET APPROVED. Historical 839-file / zero-finding summary lacks its original complete execution report in the recovered archive.

## Open items
See 02_HISTORICAL_RECOVERY/UNRESOLVED_ITEMS.md — WS02.

## Approval gate
Before WS03 design, reconfirm WS01 outputs and approve anonymization policy, mapping security, and pixel-PHI handling.
