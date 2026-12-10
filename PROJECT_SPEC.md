# CaseSpine — Project Specification for Codex

**Project status:** Initial setup / research and data-audit phase  
**Repository folder:** `pii-slm`  
**Product and Part C project:** CaseSpine  
**Team:** Three people (record actual names and responsibilities in the README when confirmed)  
**Primary source documents:** `antern-brief-v4.pdf` and the CaseSpine PRD shared with the team  
**Current dataset:** Synthetic clinical encounter extraction dataset v0.1; draft and unreviewed

---

## 0. Instructions to Codex

You are the engineering copilot for the CaseSpine project. Treat this document as the project's source of working context.

### How to work with the user

1. The user is learning AI engineering and wants explanations in clear, plain language. Explain the *reason* for a step before giving commands or code. Do not overwhelm them with a long list of unrelated tasks.
2. Work incrementally. Inspect the current repository and files before changing anything.
3. Do not silently make product, modelling, schema, dataset, evaluation, or architecture decisions. Explain trade-offs and ask the user when a decision materially changes the project.
4. Challenge weak assumptions. Do not agree automatically. Prefer the simplest reliable and cost-effective solution.
5. Do not add an SLM, LLM, Jev, agent, vector database, orchestration framework, or cloud service unless a concrete requirement justifies it.
6. Do not claim a model is better, cheaper, safer, or production-ready without measurements.
7. Do not invent results, benchmark scores, dataset provenance, reviewer approval, clinical validation, or completed work.
8. Keep all synthetic patient data fictional. Never introduce real patient information, names, contact details, dates of birth, claim numbers, or other identifying data.
9. Avoid clinical advice. This project extracts what a record says; it must not diagnose, recommend treatment, assess causation, or make legal decisions.
10. When the user asks for a step, complete that step, show the changed files, run relevant checks, and explain what happened.

### Git discipline — mandatory

- Use small, meaningful, regular commits. Do not wait until the end for one giant commit.
- Before editing, run `git status` and inspect the current branch and history.
- Never overwrite or discard user work.
- Never use destructive commands such as `git reset --hard`, `git clean -fd`, or force-push unless the user explicitly asks and confirms.
- Never commit secrets, API keys, `.env` files, credentials, private patient records, or large model weights.
- Before every commit: run tests/validation, inspect `git diff`, and stage only the intended files.
- Use descriptive commit messages, for example:
  - `docs: add CaseSpine project specification`
  - `data: add synthetic clinical extraction draft`
  - `data: add dataset validation checks`
  - `docs: add annotation review SOP`
  - `feat: add dataset audit report`
- Do not push until a GitHub remote is configured and the user has confirmed the target repository.
- If no remote exists, explain how to create/connect one. Do not invent a remote URL.
- Keep a `WORKLOG.md` with dated milestones, decisions, experiments, results, and unresolved questions.

### Source-of-truth hierarchy

1. The Antern Part C course brief defines mandatory assignment requirements.
2. The CaseSpine PRD defines the product problem, scope, users, deliverables, and proposed product architecture.
3. This specification records the team's current working interpretation and decisions.
4. The dataset is a draft artifact, not proof that the schema or labels are correct.
5. If sources conflict or are unclear, flag the conflict. Do not silently reconcile it.

---

## 1. Project identity: CaseSpine is the Part C project

CaseSpine is not a separate product exercise attached to an SLM assignment. CaseSpine itself is the project being built for Antern Part C.

### Problem statement

US plaintiff personal-injury law firms spend substantial skilled staff time reviewing medical records, building medical chronologies, identifying treatment gaps and inconsistencies, totaling medical bills, and preparing demand materials. Records arrive as scanned PDFs, faxes, portal downloads, and sometimes difficult-to-read documents. Duplicates and missing records add work.

### Target customer from the PRD

- US plaintiff personal-injury law firms.
- Initial firm profile: 1–15 lawyers and approximately 10–80 open pre-suit cases.
- The product is a done-for-you medical-record processing service with software underneath, not merely a software seat.

### Product promise from the PRD

Turn a personal-injury case's medical records into page-cited case documentation within 48 hours, with human review, priced per case.

The PRD lists approximate packages:
- Around $175 per chronology package.
- Around $325 including a draft demand.
These are PRD assumptions/targets, not validated market facts.

### Product deliverables and phase boundaries

**MVP:**
1. Medical chronology: one row per encounter, including date, provider, facility, visit type, complaint, findings, diagnosis, treatment, and plan; every row links to source page(s).
2. Gaps and red flags: treatment gaps, prior injuries, pre-existing conditions, inconsistent histories, providers mentioned but missing from records, and duplicates.
3. Medical specials summary: billed amounts by provider and date, procedure codes where present, totals, and apparently missing bills.
4. Secure upload, OCR, de-duplication, page indexing, nurse review, DOCX/PDF export with clickable citations, and per-case billing are part of the MVP scope.

**V1, not MVP:**
- Draft demand letter in the firm's style.
- Firm template library and related expansion features.

**Non-goal:**
- CaseSpine does not give legal advice or set the demand amount. The attorney decides and signs the demand.

Do not accidentally describe the demand letter as an MVP deliverable. The PRD puts it in V1.

---

## 2. Why the SLM exists — it must earn its place

The goal is not to use a small model everywhere. The goal is to find a narrow, valuable behaviour where a fine-tuned small Qwen model can perform more consistently than a prompt-only base model, on unseen examples, at an acceptable total cost.

The team has explicitly challenged whether an SLM is justified for every task. Codex must preserve this cost-effectiveness mindset.

### Current candidate behaviour

**Clinical encounter information extraction from OCR text belonging to a clinical note.**

Working one-sentence behaviour:

> Given the OCR text and page identifiers for a multi-page clinical note, extract the explicitly documented encounter date, provider, facility, visit type, chief complaint, examination findings, diagnoses, treatment, and plan into a fixed JSON schema, preserving page-level evidence and marking missing or conflicting facts rather than inventing them.

This is the current selected direction for the synthetic dataset. It is a working specification and must be reviewed against the real product workflow before it is frozen.

### Why this behaviour may justify an SLM

- Clinical notes express similar facts in varied language and layouts.
- The output must follow a stable, organisation-specific schema.
- Missing, historical, and conflicting facts must be handled consistently.
- The extraction is a repeated part of the product workflow.
- A fine-tuned model may reduce correction effort or inference cost compared with a larger model.

These are hypotheses, not established results. A prompt-only Qwen baseline and a frontier-model baseline must be measured. If the SLM does not demonstrate a useful improvement, report that honestly.

### What this experiment is not

- It is not training a model to diagnose a patient.
- It is not training a model to determine whether an accident caused an injury.
- It is not generating legal advice or deciding a demand amount.
- It is not building an autonomous agent or a routing system.
- It is not optimising inference speed.
- It is not training multiple SLMs merely to make the architecture look sophisticated.
- It is not proving that CaseSpine is production-ready.

Antern Part C specifically says to focus on one behaviour, train a small Qwen model with LoRA on Tinker, and not work on inference speed, agents, or guardrails in this part.

---

## 3. Candidate product workflow and technology boundaries

The CaseSpine PRD proposes the following product workflow. Treat it as the product architecture proposal, not as code that must all be implemented for the Part C experiment.

1. OCR and stable page IDs.
2. Document classification and de-duplication.
3. Structured extraction of encounters and bill lines.
4. Citation verification.
5. Chronology, gaps/red flags, and specials assembly.
6. Nurse review and export.

The PRD's proposed architecture includes Textract for OCR, a small model for document classification, hashing/text similarity for de-duplication, a stronger model for extraction, code plus a second model for citation verification, and Python/rules for calculations and assembly.

The team has debated whether these assignments are actually cost-effective. Do not assume the PRD's model allocation is optimal. The Part C experiment currently investigates clinical encounter extraction as the candidate SLM behaviour.

### Engineering principle

Use the simplest tool that reliably solves each subproblem:

- OCR: use a document OCR service/library; do not fine-tune Qwen to do OCR in this experiment.
- Exact duplicate detection: hashes.
- Near-duplicate detection: evaluate text similarity methods.
- Date arithmetic, sorting, totals, schema checks: deterministic Python.
- Quote/page existence checks: deterministic source-text verification.
- Clinical language extraction: compare prompted Qwen, fine-tuned Qwen, and a frontier model.
- Decision/routing models such as Jev are not part of the current Part C experiment. Do not introduce Jev, agents, or routing into the training scope. They may be discussed as future architecture research only.

Do not build all product components before the Part C behaviour and dataset are validated.

---

## 4. Current dataset: synthetic clinical extraction v0.1

The user has generated and downloaded these draft files:

- `casespine_clinical_extraction_dataset_v0.1.json`
- `casespine_clinical_extraction_messages_v0.1.jsonl`
- `casespine_dataset_manifest_v0.1.json`

They should be placed under `data/raw/` initially. Do not rename or modify the original files; copy them to a processed/curated location after review.

### Current contents as generated

- 120 synthetic examples.
- Each example has three OCR-text pages.
- 84 train / 18 validation / 18 test examples.
- 40 examples each marked easy, moderate, and hard.
- Edge-case tags include missing provider, missing date, diagnosis not documented, conflicting date, historical context, OCR noise, and prior injury.
- Output includes document type, encounter fields, evidence quotes/page IDs, and uncertainty annotations.
- All examples are currently clinical-note examples.

### Critical limitations — audit before training

This dataset is a machine-generated draft, not reviewed or clinically validated. It does not yet satisfy Antern's requirement for at least 100 reviewed examples.

The dataset must not be treated as ready-to-train merely because it parses as JSON.

Codex must inspect and report at least these risks:

1. **Template repetition:** Examples were generated from a small set of repeated templates and deterministic rotations. They may not represent realistic diversity.
2. **Synthetic realism:** Three pages per example are generated in a uniform structure. Real records may have variable page counts, headings, OCR corruption, mixed content, and repeated headers.
3. **Split leakage/generalisation:** The split is based on contiguous generated examples. Similar templates and patterns may occur across splits. Reassess split strategy before claiming generalisation.
4. **Label correctness:** Check every expected field against its source quote. No unsupported target value is allowed.
5. **Missing/conflicting values:** Verify that `null`, empty arrays, and uncertainty annotations are used consistently.
6. **Evidence integrity:** Every non-null extracted field should have a page ID and a verbatim quote that supports it. Validate quotes against the page text.
7. **Schema clarity:** `chief_complaint` currently contains a normalized symptom phrase, while the evidence quote may be a longer sentence. Decide whether the target is an exact source span, concise normalized text, or both.
8. **Clinical scope:** Do not convert symptoms into diagnoses. Do not infer causation, chronicity, or current status from historical mentions.
9. **Output scope:** The `document_type` field is constant (`clinical_note`) in this dataset. Decide whether it belongs in this extraction task or should be removed so the SLM learns one clearly bounded behaviour.
10. **Test-set protection:** Keep test examples out of prompt development, data repair, and training decisions. Create a frozen test manifest and do not inspect individual test examples while iterating.

The current split is only a prototype. Do not claim statistically reliable performance from 18 test examples. Consider a larger, more diverse test set after the annotation policy is stable.

### Important dataset format note

Antern says examples should be stored as one JSON line with input, decision, and draft in its class example. For this CaseSpine extraction behaviour, use one JSONL record per training example with input and expected structured extraction output. Keep the format compatible with the Tinker/Qwen chat-training interface after confirming the current Tinker API documentation.

Do not assume the existing JSONL file is automatically accepted by Tinker. Validate the exact expected format before training.

---

## 5. Working input/output contract (draft)

### Input

One clinical note represented as one or more OCR pages, each with:
- `page_id`: stable unique source-page identifier.
- `page_number`: integer page number within the source document.
- `text`: OCR-extracted text for that page.

The input may also contain a case/document identifier that is synthetic and non-identifying.

### Output

A JSON object containing:

- `encounter_date`: ISO date `YYYY-MM-DD`, or `null` if missing or unresolved.
- `provider`: explicit provider name, or `null` if absent.
- `facility`: explicit facility, or `null` if absent.
- `visit_type`: explicit visit type, or `null` if absent.
- `chief_complaint`: current complaint documented for this encounter; do not substitute historical symptoms.
- `findings`: list of explicitly documented examination or diagnostic findings.
- `diagnoses`: list of explicitly documented diagnoses; empty if none are documented.
- `treatment`: list of documented treatments/interventions.
- `plan`: list of documented care-plan/follow-up instructions.
- `evidence`: field-keyed evidence entries containing `page_id` and exact supporting `quote`.
- `uncertainties`: missing, conflicting, ambiguous, or OCR-related issues that prevent a safe extraction.

This schema is draft. The team must define exact null/empty/list semantics and field-level evidence rules in a versioned JSON Schema before training.

### Evidence rules

- Never invent a page number, quote, provider, diagnosis, date, or treatment.
- Quotes must be verbatim substrings of the supplied OCR text, allowing only a documented normalisation rule if one is explicitly approved.
- If two pages conflict, preserve the conflict and mark the field unresolved rather than arbitrarily selecting one.
- If the note mentions a prior injury, do not represent it as a current diagnosis.
- Distinguish symptom, examination finding, diagnosis, treatment, and plan.
- Extraction is not clinical interpretation. The model reports what the record states.

---

## 6. Antern Part C requirements — mandatory checklist

The Antern brief is authoritative. Codex must help the team satisfy these items:

### C.1 — Goal
Teach a small Qwen model one behaviour using data made by the team. Success requires the fine-tuned model to demonstrate the behaviour on unseen test data and perform better than the base model.

### C.2 — Scope
- Must train with LoRA on Tinker.
- Must use a Qwen base model available in Tinker's model list.
- Must build the team's own dataset; synthetic data is allowed.
- Must not work on inference speed, agents, or guardrails in this part.

### C.3 — Pick one behaviour
- State the behaviour in one sentence.
- Explain why a prompt alone is not enough.
- Define exact input and output.

### C.4 — Build dataset
- Generate or collect examples that match expected real inputs.
- Store one JSONL example per line with input and expected output.
- Remove personal data.
- Split into training, validation, and test sets.
- Start with at least 100 reviewed examples.
- Keep test data unseen during development.
- Any intentionally inserted flaws must be documented.

### C.5 — Label and review
- Model-assisted first-pass labels are allowed.
- People must review labels.
- Write a review SOP.
- Two reviewers following the SOP should reach the same label.
- Record label, reviewer, and keep/reject status for each example.
- Reject examples that do not teach the chosen behaviour.

### C.6 — Check learnability
- Check contradictory labels.
- Check label/field balance.
- Manually read a random sample of 20 examples.
- Fix data issues and update the SOP.

### C.7 — Set baseline
Before training, write success criteria.
Score on the same held-out test set:
1. Base Qwen with the best prompt.
2. One frontier model (for example GPT or Claude) with the same prompt.

For this extraction task, define an appropriate fixed scoring protocol for structured outputs: field-level exact/normalised match, complete-record exact match, evidence/citation validity, and unsupported-field rate. Keep the same method for every model. Explain any adaptation from the brief's decision exact-match/draft-rubric example.

### C.8 — LoRA settings
Record in a config:
- Base model and why its size was selected.
- Rank and alpha.
- Target layers (attention, FFN, or both).
- Learning rate and epochs.
- Validation loss.
- Estimated cost and spending cap.
Explain every choice in README. Do a dry run to check format and cost before training.

### C.9 — Train on Tinker
- Use Tinker documentation as the main reference.
- Record the training process and save adapter weights.
- Log training and validation loss for every epoch.

### C.10 — Evaluate and report
- Evaluate fine-tuned Qwen on the same test set and same scoring method.
- Put base Qwen, frontier model, and fine-tuned Qwen in one scorecard.
- Show performance by field/type, not just one aggregate.
- Show at least five fine-tuned-model failures and reason about them.
- Explain what data would be changed next.

### C.11 — Public repository
Must include:
- README with behaviour, results, and run steps.
- Step-by-step commit history; one final giant commit is unacceptable.
- Dataset or sample, review SOP, and config.
- Two Mermaid diagrams: (1) one example moving through files, (2) training script steps.
- Scorecard.
- No API keys; secrets stay in an uncommitted environment file.

---

## 7. Evaluation design — do not train before this is defined

Candidate metrics for structured extraction:

1. **Field-level exact match:** each field compared against the gold label under a documented normalisation policy.
2. **Field-level accuracy by field:** date, provider, facility, complaint, findings, diagnoses, treatment, plan.
3. **Complete-record exact match:** all required fields match for an example.
4. **Evidence validity:** cited page exists and quote is present on that page.
5. **Evidence support:** the quote actually supports the field, reviewed by humans or a separately validated judge.
6. **Unsupported-field rate:** fraction of populated fields with no adequate source evidence.
7. **Null/missing handling:** correct abstention when the source does not state a value.
8. **Conflict handling:** correct preservation of conflicting facts.

Do not rely on one accuracy number. A model can have high field accuracy but still produce a wrong chronology row. Do not call exact string equality the only measure when legitimate formatting variations exist; define normalisation before scoring.

### Baselines and fairness

- Use the same examples and equivalent task instructions for all models.
- Keep the test set frozen.
- Use deterministic decoding settings where supported.
- Save raw predictions, prompts, model IDs, timestamps, and scoring outputs.
- Do not use the fine-tuning test set for prompt tuning.
- Report model/API cost and token usage where available.
- Compare cost per correctly extracted encounter, not just token price.
- Report uncertainty and small-sample limitations.

---

## 8. Proposed repository structure

Build only what is needed, but aim toward this structure:

```text
pii-slm/
├── AGENTS.md
├── PROJECT_SPEC.md
├── README.md
├── WORKLOG.md
├── .gitignore
├── .env.example
├── data/
│   ├── raw/                 # original generated draft; do not edit in place
│   ├── reviewed/            # human-reviewed, approved records
│   ├── processed/           # validated JSONL and split manifests
│   └── schemas/
│       └── clinical_extraction.schema.json
├── docs/
│   ├── DATASET_REVIEW_SOP.md
│   ├── BEHAVIOR_SPEC.md
│   ├── EXPERIMENT_PLAN.md
│   └── DECISIONS.md
├── configs/
│   └── training.example.yaml
├── src/
│   └── casespine/
│       ├── validate_dataset.py
│       ├── audit_dataset.py
│       ├── split_dataset.py
│       ├── prompts.py
│       ├── evaluate.py
│       └── metrics.py
├── scripts/
│   ├── validate_data.py
│   ├── audit_data.py
│   ├── dry_run_tinker.py
│   └── train_tinker.py
├── tests/
├── reports/
│   ├── dataset_audit.md
│   ├── scorecard.md
│   └── failure_analysis.md
└── artifacts/               # ignored by git: checkpoints, model weights, raw logs
```

Do not create empty boilerplate files indiscriminately. Add each file when its purpose is clear.

---

## 9. GitHub workflow and commit plan

The project must show genuine incremental work.

Suggested milestones and commits:

1. `chore: initialize CaseSpine Part C repository`
2. `docs: add project context and behavior specification`
3. `data: add synthetic clinical extraction draft`
4. `test: add dataset schema and evidence validation`
5. `data: add reviewed dataset and review metadata`
6. `docs: define annotation SOP and dataset audit`
7. `data: add frozen train validation and test splits`
8. `feat: add baseline evaluation pipeline`
9. `docs: record baseline scores and success criteria`
10. `feat: add Tinker dry-run and cost estimate`
11. `feat: run Qwen LoRA fine-tuning on Tinker`
12. `feat: add fine-tuned model evaluation`
13. `docs: add scorecard and failure analysis`
14. `docs: complete README and experiment report`

These are suggested milestones, not commits to create immediately. Only commit work that actually exists and has been checked.

### First local Git setup

When the user is ready, Codex should:
1. Run `pwd`, `ls -la`, `git status`, `git branch --show-current`, and `git remote -v`.
2. Confirm the folder is the intended `pii-slm` project and inspect existing files.
3. If no Git repository exists, initialise it.
4. Create `.gitignore` before adding datasets or secrets.
5. Add project docs and reviewed data in separate commits.
6. Ask the user for the GitHub repository URL if no remote is configured.
7. Add the remote only after the user confirms the URL.
8. Push only after reviewing the branch and staged changes.

Never assume the GitHub repository name or URL.

---

## 10. Security, privacy, and data governance

- Use synthetic data for development unless the team has explicit authorisation and appropriate safeguards for real records.
- No real PHI/PII in GitHub, prompts, logs, issue trackers, or screenshots.
- Do not claim HIPAA compliance merely because the PRD proposes AWS under a BAA. Compliance depends on actual vendors, contracts, configurations, access controls, retention, and operating procedures.
- Do not upload real medical records to a third-party model without approved privacy/legal review and the appropriate agreements.
- `.env`, API keys, Tinker credentials, and cloud credentials must never be committed.
- Add model artifacts, caches, logs containing sensitive text, and local data exports to `.gitignore`.
- Public repository should contain synthetic data only, or a safe synthetic sample.

---

## 11. Open decisions — keep visible, do not guess

Codex should maintain these in `docs/DECISIONS.md` and ask the user when needed:

1. Is the behaviour limited to one clinical note, or should it process an entire multi-document case packet?
2. Are the input pages from one document or may they mix document types?
3. What is the final field schema and what is the difference between missing, not documented, conflicting, and not applicable?
4. Is `chief_complaint` a verbatim span, a concise normalized phrase, or both?
5. What exact evidence format is required for each field?
6. Should provider/facility be separate fields when the note header is ambiguous?
7. How should multiple encounters inside one source document be represented?
8. What OCR noise and handwriting conditions are in scope?
9. What constitutes a reviewed example, and who are the two reviewers?
10. How many reviewed examples can the team realistically produce?
11. What Qwen models are available in the current Tinker model list?
12. What is the training budget/cost cap?
13. What is the GitHub remote URL?
14. What are the actual three team members' names and responsibilities?

Do not ask all questions at once. Resolve the one that blocks the next engineering step.

---

## 12. Immediate next steps for Codex

The user has just created/opened the local `pii-slm` folder and has not yet started coding. They downloaded the three synthetic dataset files.

**Do not start model training. Do not call Tinker. Do not build a full application.**

Start with repository inspection and data integrity:

### Step 1 — Inspect workspace
- Show current directory and files.
- Check Git status and remote.
- Do not overwrite anything.

### Step 2 — Establish project docs
- Place this spec as `PROJECT_SPEC.md`.
- Place the concise Codex rules as `AGENTS.md`.
- Create a small `README.md` and `WORKLOG.md`.
- Create `.gitignore` before adding files.

### Step 3 — Add the downloaded data
Ask the user to place the three downloaded dataset files in `data/raw/` if they are not already there. Confirm exact filenames and sizes.

### Step 4 — Audit, don't train
Write a small validator that:
- Parses JSON and JSONL.
- Checks required keys and types.
- Checks unique example IDs.
- Checks split membership and counts.
- Checks each evidence page ID exists.
- Checks every evidence quote is a substring of the referenced page text.
- Checks output fields against the source text where possible.
- Reports contradictions, missing values, label distribution, scenario distribution, and suspicious template repetition.
- Never silently fixes labels.

### Step 5 — Human review SOP
Draft the annotation SOP and a review CSV/template. The 120 examples remain `draft_unreviewed` until reviewers inspect and record keep/reject decisions.

### Step 6 — Freeze experiment design
Only after dataset review, decide schema, split policy, baseline prompt, metrics, success criteria, model ID, LoRA settings, and cost cap.

### Step 7 — Baseline before fine-tuning
Run base Qwen and frontier baseline on the frozen test set before training. Do not tune against test examples.

### Step 8 — Dry run before training
Validate Tinker format and estimate cost. Train only after explicit user approval.

---

## 13. Definition of done

CaseSpine Part C is not done merely because an adapter file exists.

It is done when the public repository contains:
- A precise one-behaviour specification.
- A reviewed dataset and review SOP.
- Evidence that contradictions and label balance were checked.
- Frozen train/validation/test splits.
- Reproducible base-Qwen and frontier baselines.
- Documented LoRA configuration and cost estimate.
- A Tinker LoRA run with per-epoch training/validation loss.
- A scorecard comparing all three models on the same held-out test set.
- At least five fine-tuned-model failures with reasoned analysis.
- A statement of what data should change next.
- Two required Mermaid diagrams.
- A step-by-step commit history.
- No secrets or real patient data.

The final claim must match the evidence. If fine-tuned Qwen does not beat base Qwen on the frozen test set, say so and analyse why. Do not manufacture success.
