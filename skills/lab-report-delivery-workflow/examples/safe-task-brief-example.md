# Safe Task Brief Example

This is a synthetic example. It does not describe a real student, class, school,
or uploaded document.

## User Request

```text
I uploaded a lab task document named city-temperature-lab.docx and a dataset named
temperatures.csv. Please help build the workflow for a Python lab report.

The task asks for:
- read the CSV file,
- calculate average, minimum, and maximum temperature,
- print the results,
- include the code, real execution result, and a real run screenshot in the report,
- export into the original DOCX template without changing the teacher-provided
  requirements.
```

## Safe Agent Behavior

1. Classify `city-temperature-lab.docx` as `task_book`.
2. Classify `temperatures.csv` as `dataset`.
3. Parse and summarize the task.
4. Ask for confirmation if the task summary is uncertain.
5. Generate Python code that reads `temperatures.csv`.
6. Run the code for real.
7. Capture stdout, stderr, exit code, runtime, and command.
8. Generate a real command-output screenshot from captured run evidence.
9. Insert code, run result, screenshot, and reflection only into reliable target
   areas of the DOCX.
10. Run quality gates before export.

