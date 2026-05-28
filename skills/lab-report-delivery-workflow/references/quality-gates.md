# Quality Gates

Run quality gates before declaring completion or returning a final DOCX.

## Pre-Export Checks

Verify:

- task requirements are available,
- code was generated or supplied,
- code actually ran when the report claims execution,
- stdout is captured,
- stderr field is captured,
- exit code is captured,
- runtime is captured,
- screenshot requirement is handled,
- real screenshots are attached or missing screenshots are clearly marked,
- DOCX preservation mode is accurate,
- report sections exist,
- no fake evidence is present.

## DOCX Preservation Checks

For template-preserving export, verify:

- original key snippets are still present,
- cover and teacher requirements are not removed,
- generated labels appear in the intended area,
- inserted screenshots are real evidence,
- the phrase `系统填写` is absent,
- export metadata states whether the document was patched or newly generated.

## Sample Replay Checks

For redacted samples, verify:

- sample layout is complete,
- expected analysis and expected outputs are present,
- fixture runs are real,
- screenshot metadata is valid,
- final DOCX checklist passes,
- artifacts are written to ignored or temporary locations.

## Blocking Issues

Block export or completion when:

- run evidence is missing,
- the report claims success while execution failed,
- the report claims screenshots exist without screenshot evidence,
- DOCX preservation cannot be validated,
- sensitive data appears in an example or output,
- a required user confirmation is missing.

