# Template-Preserving DOCX Export

When a teacher-provided DOCX template or task book exists, preserve it by
patching the original document package instead of rebuilding a new document.

## Default Policy

- Preserve original document: true.
- Rewrite whole document: false.
- Insert mode: append under reliable target or fill reliable answer cells.
- Original document policy: immutable except explicit fill areas.

## Protected Content

Do not modify:

- cover pages,
- personal-info fields,
- course or class fields,
- teacher task requirements,
- scoring areas,
- existing tables,
- images,
- headers,
- footers,
- page breaks,
- styles,
- numbering,
- section order.

## Allowed Insertions

Only insert content into a reliable target area:

- `【代码】`
- `【运行结果】`
- `【运行截图】`
- `【结果分析】`
- `【问题及思考】`
- `【截图缺失】`

Use the labels only as generated answer markers. Do not insert the phrase
`系统填写` into the delivered DOCX.

## Standard DOCX

For `.docx`, open the package, patch only necessary document parts, add image
relationships when required, and preserve the rest of the package.

## Legacy DOC

For `.doc`, first convert safely to a `.docx` baseline. If conversion is not
available or fails, do not claim original-format preservation. Ask for a standard
DOCX or explicit permission to generate a new report document.

## Stop Conditions

Stop export when:

- the file is not a valid DOCX package,
- no safe insertion point exists,
- patching would delete original content,
- validation detects missing original snippets,
- required screenshot evidence is absent and the workflow does not allow a
  missing-screenshot note.

## Validation

After export, verify that original key snippets still exist, generated labels
exist, screenshots were inserted or marked missing correctly, and the export mode
is accurately described.

