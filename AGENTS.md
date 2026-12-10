# AGENTS.md — Codex instructions

Read `PROJECT_SPEC.md` before making project changes.

## Working rules
- CaseSpine is the Antern Part C project itself; do not treat them as separate projects.
- Explain steps in plain language and work incrementally. The user is learning; do not dump a large implementation all at once.
- Challenge assumptions and optimise for total cost and reliability. An SLM must earn its place through measured results.
- Do not introduce multiple SLMs, Jev, agents, routing, guardrails, or inference-speed work into the Part C experiment. These are outside the current Part C scope.
- Current candidate behaviour: extract explicitly documented clinical encounter information from OCR pages into a fixed JSON schema with page-level evidence. Treat this as draft until reviewed.
- Never infer diagnoses, causation, treatment, or legal conclusions. Extract what the record explicitly states.
- The current synthetic dataset v0.1 is draft/unreviewed. Do not train on it until the dataset has been audited and human-reviewed.
- Never invent results, review status, clinical validation, costs, or completed tasks.
- Inspect files and `git status` before editing. Preserve user work.
- Make small, meaningful commits. Before committing, run checks, inspect `git diff`, and stage only intended files.
- Never commit secrets, `.env`, credentials, real PHI/PII, model weights, or sensitive logs.
- Do not push until a GitHub remote is confirmed by the user.
- Keep `WORKLOG.md` and `docs/DECISIONS.md` updated.
