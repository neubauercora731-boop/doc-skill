---
name: lab-report-delivery-workflow
description: Use this skill when working on AI-assisted lab report automation workflows that parse task documents, classify files, generate code, run code for real, produce verifiable screenshots, and preserve original DOCX templates during report export.
---

# Lab Report Delivery Workflow

## Skill Purpose

Guide an AI coding agent through a truthful, auditable lab report delivery
workflow. The agent must preserve the evidence chain from task document intake
through code generation, real execution, real screenshot evidence, report
assembly, original DOCX template export, and quality checks.

## When To Use

Use this skill for tasks involving lab task documents, file role classification,
document ingestion, code generation, code execution, screenshot evidence, DOCX
template preservation, report export, quality gates, sample replay, or remote
runner boundaries.

## When Not To Use

Do not use this skill to write or submit school work on a user's behalf, fabricate
runtime evidence, fabricate screenshots, bypass ownership checks, expose private
credentials, publish real student records, or rewrite a teacher template while
claiming it was preserved.

## Core Workflow

Follow this order unless the user explicitly asks for a narrower review:

1. Upload and classify files.
2. Ingest the task document.
3. Analyze the lab task and require user confirmation when the task is ambiguous.
4. Generate runnable code from confirmed requirements.
5. Run the code for real and capture stdout, stderr, exit code, runtime, command,
   and timeout status.
6. Generate screenshot evidence only from real run or real browser render state.
7. Assemble the report from task requirements, generated code, and execution
   evidence.
8. Export DOCX by patching the original template when a reliable original DOCX
   baseline exists.
9. Run quality gates before returning or describing the final artifact.
10. Replay redacted samples when the workflow or rules change.

See `references/workflow-overview.md` for the full chain.

## Safety Boundaries

- Do not fabricate stdout, stderr, exit code, runtime, command, screenshot,
  analysis, or export metadata.
- Do not claim "run succeeded" unless a real execution record proves success.
- Do not claim "real screenshot generated" unless real screenshot evidence exists.
- Do not copy private credentials, private deployment settings, real uploaded
  files, real student records, or complete business source code into the skill.
- Do not run unknown remote scripts.
- Do not publish the skill with real user data.

See `references/safety-boundaries.md`.

## Required Evidence Chain

For code tasks, preserve this chain:

```text
confirmed task -> generated code -> runner invocation -> stdout/stderr/exitCode/runtimeMs
-> screenshot evidence when required -> report draft -> DOCX export metadata
-> quality result
```

If any link is missing, report it plainly. Missing evidence is not a reason to
invent evidence.

## DOCX Preservation Rules

When a teacher-provided DOCX task book or report template exists:

- Preserve the original document package by default.
- Patch only reliable fill targets or append under a reliable task area.
- Do not rewrite the whole document.
- Do not modify cover pages, personal-info fields, teacher requirements, existing
  tables, images, headers, footers, styles, numbering, or section order.
- A legacy `.doc` file must be safely converted to a `.docx` baseline before
  original-format preservation can be claimed.
- If no safe baseline or insertion point exists, stop and ask for confirmation or
  a standard DOCX.
- The final DOCX must not contain the phrase `系统填写`.

See `references/template-preserving-docx.md`.

## Screenshot Truthfulness Rules

- A command-output screenshot must come from real code execution evidence.
- A browser-page screenshot must come from real browser rendering.
- Do not use AI-generated images, placeholders, or copied text as real screenshots.
- If screenshots are required but unavailable, mark the screenshot as missing.
- Screenshot generation failure must not erase or alter real stdout or stderr.

See `references/real-run-screenshot.md`.

## Failure Handling

When a step fails:

1. Keep the last trustworthy evidence.
2. Record the failing stage and reason.
3. Do not rewrite failure as success.
4. Attempt one repair only when the workflow explicitly allows it.
5. Ask for user confirmation when insertion points, file roles, or task
   requirements are ambiguous.
6. Block export when quality gates identify misleading evidence or unsafe DOCX
   preservation.

See `references/quality-gates.md`.

## Output Expectations

Prefer concise, auditable outputs:

- file role decisions and confidence,
- parsed task summary,
- generated code filename and run command,
- real run result fields,
- screenshot evidence status,
- report assembly status,
- DOCX preservation mode,
- quality gate result,
- sample replay result when applicable.

The output should be verifiable, replayable, and traceable.

## References

- `references/workflow-overview.md`
- `references/document-ingestion.md`
- `references/file-role-detection.md`
- `references/real-run-screenshot.md`
- `references/template-preserving-docx.md`
- `references/quality-gates.md`
- `references/safety-boundaries.md`
- `references/remote-runner.md`

