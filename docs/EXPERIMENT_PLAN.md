# Experiment Plan — Draft

## Objective
Test whether LoRA fine-tuning a small Qwen model on Tinker improves the selected clinical encounter extraction behaviour on unseen examples compared with:
1. Base Qwen with a fixed best prompt.
2. One frontier model with the same task prompt.
3. Fine-tuned Qwen.

## Before training
- Approve behaviour and schema.
- Audit and human-review the dataset.
- Freeze train/validation/test split by case/document, not page.
- Protect the test set from prompt tuning and training.
- Define normalisation and scoring.
- Define success criteria before observing test scores.
- Select a Tinker-available Qwen model.
- Set LoRA config and cost cap.
- Run Tinker dry run and inspect estimated cost.

## Candidate metrics
- Field-level exact/normalised match.
- Complete-record exact match.
- Field-level scores for date, provider, facility, visit type, complaint, findings, diagnoses, treatment, plan.
- Evidence quote/page validity.
- Evidence support.
- Unsupported-field rate.
- Correct missing/conflict handling.

## Reporting
- Use the same frozen test examples and scoring rules for all three models.
- Save raw predictions and model identifiers.
- Report per-field and aggregate scores.
- Analyse at least five fine-tuned-model failures.
- Report cost and token usage where available.
- State dataset limitations and avoid claims beyond the evidence.
