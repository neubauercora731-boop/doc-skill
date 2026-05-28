# Contributing

Contributions are welcome when they improve safe, verifiable lab report workflow
guidance.

## What To Contribute

- clearer workflow rules,
- new reference documents,
- synthetic eval scenarios,
- redacted examples,
- quality-gate improvements,
- documentation fixes.

## Adding References

Add detailed guidance under:

```text
skills/lab-report-delivery-workflow/references/
```

Keep `SKILL.md` concise and link to the reference file from its References
section when the new reference is generally useful.

## Adding Evals

Add eval scenarios to:

```text
skills/lab-report-delivery-workflow/evals/evals.json
```

Each eval should include:

- `name`,
- `input_summary`,
- `expected_behavior`,
- `forbidden_behavior`,
- `required_outputs`.

Use only synthetic data. Do not include real files or personal records.

## Adding Examples

Examples must be Markdown-only and synthetic. Do not add `.docx`, `.pdf`,
screenshots, exported reports, or real user artifacts.

## Prohibited Contributions

Do not submit:

- real student data,
- real task books,
- real uploaded files,
- private source code,
- credentials,
- remote install scripts that execute unreviewed code,
- examples that fabricate screenshots or runtime evidence.

## Pre-Submission Checklist

Before opening a pull request:

- run a sensitive-term scan,
- confirm examples and evals are synthetic,
- confirm `SKILL.md` frontmatter is valid,
- confirm references linked from `SKILL.md` exist,
- confirm no binary Office/PDF/image artifacts are included,
- confirm safety boundaries still prohibit fabricated evidence.

