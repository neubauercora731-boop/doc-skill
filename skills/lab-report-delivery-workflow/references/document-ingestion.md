# Document Ingestion

Document ingestion converts an uploaded task document into normalized text and a
structured task summary.

## Supported Inputs

- `.docx`: parse as an Office Open XML document when possible.
- `.doc`: extract text for analysis, but do not claim original-format export
  unless it is safely converted into a `.docx` baseline.
- `.txt`: read as plain text.
- `.md`: read as Markdown/plain text.

## Unsupported Or Limited Inputs

PDF and image OCR may be unsupported in an initial workflow. If OCR is not
available, say so directly. Do not invent OCR output.

## Normalized Text

Normalized text should remove obvious extraction noise while preserving the
meaning of requirements. Keep enough structure to identify:

- experiment title,
- task objective,
- coding requirements,
- data requirements,
- screenshot requirements,
- report sections,
- delivery format.

## Structured Task

The structured task should include:

- task type,
- programming language or environment,
- required inputs,
- expected outputs,
- screenshot policy,
- report section requirements,
- missing information,
- warnings.

## Failure Handling

If extraction fails, return a clear failure reason. If AI structuring fails, use a
deterministic fallback when enough normalized text exists. If no meaningful text
exists, stop and ask for a clearer task document.

## Privacy Rule

Do not copy raw task documents into public examples or skill files. Summaries and
fixtures must be synthetic or fully redacted.

