# Technical Design Document

## 1. Overview
This document outlines the architecture for `ocr-proofkit`, an experimental scaffold for validating structured data extracted via OCR. It focuses entirely on the post-extraction validation lifecycle.

## 2. Design Principles
* **Schema Agnosticism:** The core engine should not care if it is checking an invoice, a medical form, or a receipt.
* **Deterministic Proofing:** Checks should rely on math, regex, and date parsing, avoiding non-deterministic validation locally.
* **Traceable Failures:** A failure must clearly indicate *why* it failed for the human-in-the-loop.

## 3. System Boundaries
The system assumes OCR (e.g., bounding boxes and text) has already been performed. It handles normalization, structured mapping, and logical validation.

## 4. High-Level Architecture
```text
CLI / Python API
   ↓
OCRBlock loader
   ↓
Record normalizer
   ↓
ProofCheck runner
   ↓
ProofReport
   ↓
Optional review marker
```

## 5. Package Structure

```text
src/ocr_proofkit/
  __init__.py
  cli.py
  models.py
  normalizer.py
  checks.py
  report.py
tests/
  test_models.py
  test_checks.py
  test_cli.py
docs/
  FRD.md
  TDD.md
```

## 6. Core Data Models

* `OCRBlock`: A normalized representation of text, coordinates, and OCR engine confidence.
* `ExtractedRecord`: The parsed, schema-compliant data object.
* `ProofCheck`: An abstract definition of a logical rule (e.g., `SumCheck`, `DateContinuityCheck`).
* `ProofResult`: The outcome of a single `ProofCheck`.
* `ProofReport`: An aggregation of results for a single document.
* `ReviewStatus`: An enum indicating `PASSED`, `FAILED`, or `NEEDS_REVIEW`.

## 7. Main Components

* **Block Loader:** Adapters to ingest common OCR formats (e.g., Tesseract dicts) into `OCRBlock` objects.
* **Proof Runner:** Iterates over the defined `ExtractedRecord` and applies mapped `ProofCheck` instances.
* **Report Generator:** Serializes the results into a human/machine-readable format.

## 8. Control Flow

1. Data ingested via CLI or API.
2. Loader maps input to `OCRBlock`s.
3. Normalizer (or external mapped logic) structures data into an `ExtractedRecord`.
4. Proof Runner executes all registered checks sequentially.
5. If any check fails, `ReviewStatus` is updated to `NEEDS_REVIEW`.
6. A `ProofReport` is compiled and returned.

## 9. Storage Design

The scaffold defaults to returning objects in-memory. For local persistence of the review queue, a lightweight SQLite adapter is provided as an optional integration.

## 10. Configuration Design

Configuration is minimal, focusing on registering which `ProofCheck` classes apply to which schema fields.

## 11. CLI Design

Built to consume local JSON fixtures. Will feature rich terminal output (e.g., using `rich` library) to clearly highlight validation gaps in red.

## 12. Testing Strategy

* **Unit Tests:** `pytest` heavily focused on the `checks.py` module, feeding intentionally broken math and dates to verify accurate flagging.

## 13. Failure Modes

* **Null Values:** Proof checks must handle `None` values gracefully without throwing `TypeErrors`.
* **Zero-Confidence OCR:** Extremely poor OCR inputs should trigger a fast-fail review state rather than processing meaningless garbage.

## 14. Security and Privacy Considerations

No remote data calls. The scaffold is designed to run in air-gapped environments suitable for sensitive document testing.

## 15. Extensibility

Developers can subclass `BaseProofCheck` to implement highly specific regional validations (e.g., specific tax ID formatting).

## 16. Deferred Work

* Complex spatial relationship checks (e.g., validating layout heuristics).
* Integration with proprietary LLM extraction methods.

## 17. Open Questions

* How should confidence scores be mathematically weighted against logical proof checks?
