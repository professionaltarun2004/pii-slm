# Dataset Review SOP — Draft

**Status:** Draft. Not yet approved by two reviewers.

## Purpose
Review synthetic clinical encounter extraction examples for label correctness, evidence support, consistency, and suitability for teaching the selected behaviour.

## Review unit
One complete example containing all OCR pages for one synthetic clinical note and its expected structured output.

## Reviewer procedure
For each example:
1. Read every supplied page.
2. Check each populated output field against the source text.
3. Check that the evidence page ID exists.
4. Check that the quoted evidence is verbatim and supports the field.
5. Confirm symptoms, findings, diagnoses, treatment, and plan are not conflated.
6. Confirm historical facts are not represented as current facts.
7. Confirm missing and conflicting information is represented according to the approved schema.
8. Mark the example `keep` or `reject`.
9. Record reviewer ID, date, and concise reason.

## Reject an example if
- Any gold field is unsupported or incorrect.
- Evidence points to the wrong page or quote.
- The example is ambiguous under the current policy.
- It teaches a behaviour outside the selected scope.
- The input or target is malformed.
- It contains real personal or health information.

## Agreement
Two reviewers independently review examples. Disagreements are adjudicated and the SOP is updated if the policy was unclear. Do not claim 100 reviewed examples until at least 100 have documented human review.

## Review record fields
`example_id`, `reviewer_id`, `review_date`, `decision`, `field_errors`, `evidence_errors`, `reason`, `adjudication_status`.
