# Historical Code History

This area is reserved for source snapshots that directly support WS01–WS06. Preserve original code byte-for-byte where practical and retain version-specific directories. Do not copy model-training or architecture-comparison code into the active six-Workstream source history.

The source inventory is maintained in ../WORKSTREAM_SOURCE_CATALOG.md. The initial recovery archive remains the provenance source until each individual file is reviewed and published.

## Publication requirements
- Preserve original filename and version.
- Record original archive-relative path, source date/version if known, and SHA-256.
- Exclude __pycache__, .pyc, generated data, logs with PHI, and private mappings.
- Do not silently edit code to remove local paths; sanitize only in a separate reviewed copy and retain a provenance note.
- Mark execution status separately from source recovery status.
