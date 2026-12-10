# Decisions and Open Questions

## Confirmed
- CaseSpine is the Antern Part C project itself.
- Team arrangement: three people; names and responsibilities still need to be recorded.
- Product: done-for-you medical-record processing for US plaintiff personal-injury law firms.
- Target profile: firms with 1–15 lawyers and 10–80 open pre-suit cases.
- Product promise: page-cited case documentation within 48 hours, with nurse review, priced per case.
- MVP deliverables: medical chronology, gaps/red flags, medical specials summary, upload/OCR/de-duplication/page indexing/review/export.
- Draft demand letter is V1, not MVP.
- Candidate Part C behaviour: clinical encounter extraction from OCR text, with page-level evidence.
- Current dataset: synthetic v0.1, 120 examples, unreviewed.

## Open
1. Is the extraction unit one clinical note or a whole case packet?
2. Can one input contain multiple encounters?
3. Are pages guaranteed to belong to one document?
4. What is the precise meaning of missing vs not documented vs conflicting vs not applicable?
5. Is chief complaint verbatim, normalised, or both?
6. Should findings be separated into physical examination, imaging, and other findings?
7. How should multiple providers and facilities be represented?
8. What evidence is required for each field?
9. Who are the two human reviewers and what review record is required?
10. What is the target number of reviewed examples?
11. Which Qwen model is available on Tinker?
12. What is the explicit training-cost cap?
13. What is the GitHub remote URL?

Do not ask all questions at once. Resolve only the question blocking the next step.
