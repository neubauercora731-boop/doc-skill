# File Role Detection

Classify uploaded files before parsing or using them in the workflow.

## Roles

- `task_book`: primary lab task document or assignment brief.
- `report_template`: teacher-provided report template or required DOCX layout.
- `dataset`: CSV, spreadsheet, JSON, or data files used by code.
- `screenshot`: user-provided image evidence.
- `source_code`: existing code provided by the user.
- `reference`: supporting reading material or examples.
- `unknown`: files that cannot be safely classified.

## Rules

1. Respect the upload slot when available.
2. Use extension and MIME type as strong signals.
3. Treat `.csv`, `.xlsx`, `.xls`, and `.json` as datasets unless the user
   explicitly proves otherwise.
4. Treat `.png`, `.jpg`, `.jpeg`, `.webp`, and `.gif` as screenshots or images.
5. Treat `.py`, `.js`, `.ts`, `.html`, `.css`, `.sql`, and similar extensions as
   source code.
6. Treat generic parseable `.docx`, `.doc`, `.txt`, and `.md` files as task-book
   candidates when they do not look like templates, data, screenshots, code, or
   references.
7. Ask for confirmation when multiple parseable documents could be task books.

## Output

Return:

- role,
- confidence,
- reason,
- warnings when role and upload slot conflict.

## Hard Stops

Do not parse a dataset or screenshot as a task book. Do not discard files because
they are not task books; keep them available for later workflow stages.

