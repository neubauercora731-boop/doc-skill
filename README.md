# Lab Report Delivery Workflow Skill

## What This Is

Lab Report Delivery Workflow Skill is a Codex/Agent skill for verifiable
AI-assisted lab report delivery workflows. It helps an agent follow a careful
process when working with task documents, file classification, generated code,
real execution evidence, screenshots, and template-preserving DOCX export.

This repository contains a skill package only. It does not include a web app,
private application source code, real uploaded files, real student records, or
deployment credentials.

## What Problem It Solves

AI-assisted lab report workflows can become unsafe or misleading when an agent:

- treats a dataset as the task document,
- generates code but never runs it,
- invents stdout or successful execution,
- creates fake screenshots,
- rewrites a teacher's DOCX template while claiming it was preserved,
- exports a report before checking evidence,
- leaks private sample data while creating examples.

This skill gives the agent reusable workflow rules for:

- task document ingestion,
- file role detection,
- code generation,
- real code execution,
- verifiable screenshot evidence,
- template-preserving DOCX export,
- quality gates,
- regression samples.

## When To Use

Use this skill when working on:

- lab task-book parsing,
- report template handling,
- file role classification,
- generated Python or browser lab code,
- real code execution evidence,
- command-output or browser-rendered screenshots,
- DOCX report export that must preserve an original template,
- quality gates for report delivery,
- synthetic or redacted regression examples.

## When Not To Use

Do not use this skill to:

- fabricate screenshots,
- fabricate execution results,
- help with cheating or automatic submission,
- forge transcripts, certificates, grades, or official records,
- bypass authentication or file ownership checks,
- publish real student data,
- publish real user uploads,
- publish private application source code,
- expose API keys or service credentials.

## Skill Structure

```text
skills/
  lab-report-delivery-workflow/
    SKILL.md
    references/
      workflow-overview.md
      document-ingestion.md
      file-role-detection.md
      real-run-screenshot.md
      template-preserving-docx.md
      quality-gates.md
      safety-boundaries.md
      remote-runner.md
    evals/
      evals.json
    examples/
      safe-task-brief-example.md
      unsafe-request-refusal-example.md
      docx-preservation-example.md
```

`SKILL.md` contains the concise trigger and operating rules. Detailed workflow
guidance lives in `references/`. `examples/` and `evals/` are synthetic and
redacted.

## Safety Principles

- No fake screenshots.
- No fake execution results.
- Preserve the original DOCX template when preservation is claimed.
- Do not modify protected original document content.
- Do not publish real personal student data.
- Do not publish API keys or private service credentials.
- Do not claim a run succeeded without real run evidence.
- Do not claim a screenshot exists without verifiable screenshot evidence.

## Installation

### Repo-Scoped Skill

Copy this repository or the `skills/lab-report-delivery-workflow/` directory into
your project-level skills directory, then instruct your agent to read:

```text
skills/lab-report-delivery-workflow/SKILL.md
```

### Local Codex Skills Directory

If your Codex environment supports local skills, copy only the inner skill
directory:

```text
skills/lab-report-delivery-workflow/
```

into your local Codex skills directory. Review all files before use. This
repository intentionally does not provide `curl | sh` or other remote install
scripts.

## Example Task Brief

```text
I have a synthetic lab task document named temperature-analysis-task.docx and a
dataset named city-temperatures.csv. Please generate Python code to read the CSV,
calculate summary statistics, run the code for real, create screenshot evidence
from the real run, and export the report into the original DOCX template without
changing teacher-provided requirements.
```

The safe workflow is:

1. classify the DOCX as a task document,
2. classify the CSV as a dataset,
3. parse and confirm requirements,
4. generate runnable code,
5. run the code for real,
6. capture stdout, stderr, exit code, runtime, and command,
7. generate screenshot evidence from real run fields,
8. patch the original DOCX only in reliable target areas,
9. run quality gates before completion.

## License

MIT. See [LICENSE](LICENSE).

## Release Readiness

Before publishing a fork or derivative:

- confirm all examples are synthetic,
- confirm evals contain no real user files,
- confirm no credentials or private endpoints are present,
- confirm no full private application source code is included,
- run a sensitive-term scan,
- inspect all generated artifacts manually.

