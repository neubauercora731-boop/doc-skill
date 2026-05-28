# DOCX Preservation Example

This is a synthetic example. It uses fictional file names and placeholder labels.

## Situation

The user uploaded `algorithm-lab-template.docx`. The document contains:

- a cover page,
- personal-info placeholders,
- teacher-provided task requirements,
- a section titled `Experiment Code`,
- a section titled `Result And Analysis`,
- a section titled `Reflection`.

## Safe Preservation Plan

1. Open the uploaded file as a standard DOCX package.
2. Confirm `word/document.xml` exists.
3. Detect reliable target sections.
4. Preserve all existing document parts by default.
5. Append generated code under `Experiment Code`.
6. Insert real run screenshot and a short caption under `Result And Analysis`.
7. Insert reflection text under `Reflection`.
8. Do not alter the cover page, personal-info placeholders, or teacher task
   requirements.
9. Validate that original snippets still exist after patching.
10. Stop and ask for confirmation if reliable target sections cannot be found.

## Safe Output Summary

```text
Export mode: patch original DOCX
Rewrite whole document: false
Insertion mode: append under reliable target sections
Run evidence: real run fields captured
Screenshot evidence: real screenshot inserted
Preservation validation: passed
```

