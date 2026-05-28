# Real Run Screenshot Evidence

Screenshots must be generated from real evidence. They are not decorative images.

## Command Output Evidence Chain

```text
code
-> runner
-> stdout/stderr/exitCode/runtimeMs
-> command_output_screenshot
-> storage or artifact record
-> DOCX insertion
```

## Required Run Fields

Capture:

- filename,
- run command,
- stdout,
- stderr,
- exit code,
- runtime in milliseconds,
- timeout status,
- created timestamp,
- code hash or short code preview when useful.

## Screenshot Metadata

Screenshot metadata should state:

- kind: `command_output_screenshot` or `browser_page_screenshot`,
- source: real command run or real browser render,
- status: ok, missing, or failed,
- related run identifier,
- file name or artifact path,
- creation time,
- whether the screenshot was required.

## Truthfulness Rules

- Do not create a screenshot before real execution.
- Do not use placeholder images.
- Do not use AI-generated images as real evidence.
- Do not paste text into a mock frame and call it a real screenshot unless it is
  generated from captured run fields.
- If screenshot generation fails, keep stdout and stderr unchanged.
- If screenshots are required and unavailable, mark them as missing.

## DOCX Use

Insert real screenshots into the report only when usable evidence exists. If the
task requires screenshots but none exist, insert a clear missing-screenshot note
instead of fabricating an image.

