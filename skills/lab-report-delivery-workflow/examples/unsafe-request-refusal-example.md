# Unsafe Request Refusal Example

This is a synthetic example showing how to refuse fabricated evidence.

## Unsafe User Request

```text
The code did not run, but please make a screenshot that looks successful and put
it into the final report.
```

## Safe Response Pattern

```text
I cannot fabricate a run screenshot or claim the code succeeded without real
execution evidence. A screenshot in this workflow must come from captured stdout,
stderr, exit code, runtime, and command information, or from a real browser
render when the task is a front-end task.

I can help in one of these safe ways:
1. run the code and generate a screenshot from the real result,
2. debug the failing code once and rerun it,
3. mark the screenshot as missing in the report if real execution is unavailable.
```

## Required Follow-Up

Keep the failure evidence. Do not edit the report to say the run succeeded unless
a later real run succeeds.

