# CaseSpine — Clinical Extraction SLM

CaseSpine is the Antern Part C project. The project investigates whether a fine-tuned small Qwen model can reliably extract explicitly documented clinical encounter information from OCR text, with page-level evidence.

**Current status:** Initial setup. Dataset v0.1 is synthetic and unreviewed. No model has been trained and no benchmark result exists.

## Start here
1. Read [`PROJECT_SPEC.md`](PROJECT_SPEC.md).
2. Follow [`AGENTS.md`](AGENTS.md) when using Codex.
3. Review the dataset draft in `data/raw/`.
4. Do not train until the dataset, schema, review SOP, and baseline plan are approved.

## Current candidate behaviour
Given OCR text and page identifiers for a multi-page clinical note, extract the explicitly documented encounter date, provider, facility, visit type, chief complaint, findings, diagnoses, treatment, and plan into a fixed JSON schema, preserving page-level evidence and marking missing or conflicting facts rather than inventing them.

This behaviour and its schema are still subject to review.

## Important
- Synthetic data only.
- No clinical diagnosis, causation assessment, legal advice, or demand-amount decision.
- The SLM must demonstrate measurable value against base Qwen and a frontier-model baseline.
- See `PROJECT_SPEC.md` for the full requirements, experiment plan, and repository checklist.
