# STUCK_FAILURES.md

*Written by Sentinel — BLOCK-tier violations.*

## [BLOCK] P0-hardcoded-local-path
- **Location:** `.zenodo.json:3`
- **Detail:** pattern matched: "description": "Zenodo release metadata for the ICU Hemodynamic Trial Landscape software package stored under C:/Models/
- **Fix hint:** Replace absolute paths with relative paths, config-driven roots, or environment variables. Use candidate-root discovery for data snapshots.

- **Source:** lessons.md#code-quality
- **When:** 2026-12-26T21:42:06.291779+00:00

## [BLOCK] P0-hardcoded-local-path
- **Location:** `E156-PROTOCOL.md:165`
- **Detail:** pattern matched: _Auto-generated from the workbook by `C:/E156/scripts/create_missing_protocols.py`. If something is wrong, edit `rewrite
- **Fix hint:** Replace absolute paths with relative paths, config-driven roots, or environment variables. Use candidate-root discovery for data snapshots.

- **Source:** lessons.md#code-quality
- **When:** 2026-12-26T21:42:06.412142+00:00
