# Workflow Overview

This workflow keeps lab report automation honest by preserving a complete,
auditable path from input materials to final export.

## Full Chain

```text
file upload
-> role detection
-> document ingestion
-> task analysis
-> code generation
-> real run
-> screenshot evidence
-> report assembly
-> template-preserving docx export
-> quality gate
-> sample replay
```

## Stage Responsibilities

### File Upload

Accept task books, templates, data files, screenshots, source files, and reference
materials. Do not infer truth from filenames alone when the role is ambiguous.

### Role Detection

Classify files before parsing. Keep datasets, screenshots, source code, and
references separate from task documents.

### Document Ingestion

Extract text from supported document types, normalize the text, and produce a
structured task summary. Unsupported files should return an explicit limitation.

### Task Analysis

Convert the task summary into a confirmed plan: task type, language, inputs,
required output, screenshot requirement, and report sections. Ask for user
confirmation when material facts are unclear.

### Code Generation

Generate runnable code from confirmed requirements. The generated code should
include a filename, run command, and assumptions. It must not include dangerous
operations or hidden credential access.

### Real Run

Run the code and capture stdout, stderr, exit code, runtime, timeout status, and
command. If execution fails, keep the failure evidence.

### Screenshot Evidence

Generate screenshots only from real execution or real browser rendering. Mark
missing screenshots honestly.

### Report Assembly

Build the report from the confirmed task, generated code, real run evidence, and
real or missing screenshot state. Do not claim success without evidence.

### Template-Preserving DOCX Export

When an original DOCX exists, patch it instead of rebuilding it. Insert generated
content only into reliable target areas.

### Quality Gate

Before export or completion, verify the evidence chain, screenshot truthfulness,
DOCX preservation, and absence of misleading claims.

### Sample Replay

Use synthetic or redacted cases to replay the workflow after rule changes.

