# Behaviour Specification — Draft v0.1

## One-sentence behaviour
Given the OCR text and page identifiers for a multi-page clinical note, extract the explicitly documented encounter date, provider, facility, visit type, chief complaint, examination findings, diagnoses, treatment, and plan into a fixed JSON schema, preserving page-level evidence and marking missing or conflicting facts rather than inventing them.

## Why a prompt alone may not be enough (hypothesis)
The workflow repeats across many clinical notes with variable wording and layout. The desired output has a stable schema and strict evidence requirements. Fine-tuning may improve consistency and reduce correction effort, but this must be demonstrated against a prompted base Qwen model and a frontier-model baseline on unseen data.

## Input
- One clinical note, represented as one or more OCR pages.
- Each page has `page_id`, `page_number`, and `text`.
- Input may include a synthetic `case_id` or `document_id`.

## Output (draft)
- `encounter_date`: ISO date or null.
- `provider`: explicit provider or null.
- `facility`: explicit facility or null.
- `visit_type`: explicit visit type or null.
- `chief_complaint`: current complaint.
- `findings`: list of explicitly documented findings.
- `diagnoses`: list of explicitly documented diagnoses.
- `treatment`: list of documented treatments/interventions.
- `plan`: list of documented care-plan/follow-up instructions.
- `evidence`: field-keyed page IDs and verbatim supporting quotes.
- `uncertainties`: missing, conflicting, ambiguous, or OCR-related issues.

## Hard boundaries
- Do not infer a diagnosis from a symptom.
- Do not infer causation from temporal proximity.
- Do not turn historical conditions into current diagnoses.
- Do not invent absent dates, providers, facilities, or treatments.
- Preserve conflicts instead of choosing arbitrarily.
- Do not provide medical or legal advice.

## Open schema questions
See `docs/DECISIONS.md`. This specification is not frozen until the team approves field semantics and evidence rules.
