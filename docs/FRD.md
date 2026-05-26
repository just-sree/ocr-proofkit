# Functional Requirements Document

## 1. Overview
`ocr-proofkit` is an early scaffold for producing local proof reports around OCR-extracted structured data. It provides the plumbing to take raw OCR outputs, map them to expected schemas, and run logical consistency checks to generate a "proof report."

## 2. Goals
* Provide schema-neutral primitives for structuring OCR data.
* Enable programmatic verification of extracted fields (e.g., total vs. subtotals, date validity).
* Flag internally inconsistent records for human review locally.

## 3. Non-Goals
* This project is not a state-of-the-art OCR engine; it relies on existing tools (like Tesseract) for text extraction.
* It does not contain proprietary extraction models or AI vision algorithms.
* It is not a commercial document processing platform.

## 4. Target Users
* **Researchers:** Building and evaluating local document AI pipelines.
* **Open-Source Builders:** Creating local-first data entry tools for community clinics or personal use.
* **Developers:** Looking for a post-OCR validation layer to experiment with.

## 5. Core User Stories
* As a developer, I want to normalize OCR-derived text into structured blocks so that downstream validation is easier.
* As a developer, I want a proof report that explains which checks passed or failed.
* As a reviewer, I want records with failed checks to be marked for manual review.
* As a contributor, I want schema-neutral primitives so that new document types can be added later.

## 6. Functional Requirements
* **FR-OP-001:** The system must accept OCR-derived text blocks (e.g., text, bounding boxes, confidence scores).
* **FR-OP-002:** The system must normalize these text blocks into a consistent internal structure.
* **FR-OP-003:** The system must represent extracted fields as structured objects based on user-defined schemas.
* **FR-OP-004:** The system must run simple, localized proof checks against the extracted records.
* **FR-OP-005:** The system must return a structured proof report detailing pass/fail checks.
* **FR-OP-006:** The CLI must read a local JSON fixture of OCR data and print the resulting proof report.
* **FR-OP-007:** The package must not require external OCR APIs for its default proofing operation.

## 7. Inputs and Outputs
| Component | Input | Output |
| :--- | :--- | :--- |
| **Normalizer** | Raw OCR Output | List of `OCRBlock` |
| **Proof Engine** | `ExtractedRecord` | `ProofResult` |
| **Reporter** | List of `ProofResult`s | `ProofReport` |

## 8. CLI Requirements
The CLI will allow users to test the proofing engine locally: `ocr-proofkit run --input sample.json --schema generic_invoice`. It should output a clear, terminal-friendly report highlighting validation failures.

## 9. Configuration Requirements
Users should be able to define which proof checks are active via a simple configuration dictionary or local file.

## 10. Error Handling Requirements
* Missing required fields in the extraction phase should not crash the system; they should generate a `ProofResult` indicating a schema failure.
* Unparseable dates or numbers should fail safely and be flagged for manual review.

## 11. Observability Requirements
Each proof report acts as its own observability artifact, detailing the exact logic that failed.

## 12. Security and Privacy Requirements
* **Offline Processing:** No document data is sent externally during the proofing phase.
* **Local Scope:** PII (Personally Identifiable Information) extracted from documents remains entirely in local memory or local developer-defined storage.

## 13. Accessibility and Developer Experience
The project prioritizes a clean, easily readable codebase to serve as an educational scaffold. Schemas will be defined using standard Python dataclasses or Pydantic.

## 14. Milestones
* **M1:** Normalization interfaces and core data models.
* **M2:** Basic schema mapping and initial proof checks (math/dates).
* **M3:** CLI implementation and local review queue markers.

## 15. Open Questions
* Should the review queue simply be an SQLite database, or just a state flag on the `ProofReport` object?
