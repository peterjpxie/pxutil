---
name: office-xlsx
description: Read, create, edit, and validate Excel workbooks, data, and formulas (.xlsx).
---

# Excel workbooks

Use `openpyxl` and `pandas` unless an explicit user or applicable AGENTS.md requirement names another library.

Run every Python script with the virtual environment at the workspace root: `.venv/bin/python` on macOS/Linux, `.venv\Scripts\python.exe` on Windows. If `.venv` does not exist, create it with the system Python (`python3 -m venv .venv`, or `python -m venv .venv` on Windows), then install any package this workflow is missing into it with that interpreter's pip, for example `.venv/bin/python -m pip install openpyxl pandas`. Creating the environment and installing packages into it needs no approval, but keep every install inside `.venv`; never install into a system or global environment. If no system Python exists, ask the user for permission before installing one.

After setup, report the environment path and the packages installed. Before the first script, check that the interpreter can import `openpyxl` (and `pandas` when analysis is needed), and tell the user if a package still cannot be imported after installation.

Keep scripts, working files, and outputs in the task workspace; the skill directory is a shared read-only resource, so do not write there. Save to a new workbook unless the user requests an in-place edit.

Name Python scripts for their task, such as `edit_xlsx.py`; avoid module names such as `inspect.py`, `openpyxl.py`, or `pandas.py` that shadow imported libraries.

## Rendering and recalculation (optional)

openpyxl cannot render pages or calculate formulas. To inspect appearance, use a renderer the workspace provides: LibreOffice headless or the `dsoffice` CLI from `@deepseek-ai/libreoffice-kit`. Install `dsoffice` once per workspace from the workspace root with `npm i -D @deepseek-ai/libreoffice-kit@0.2.3` (Node.js 22.19 or newer; the package ships its own LibreOffice engine, WASM on Linux and native on macOS and Windows, so no system LibreOffice is needed), then render a sheet with `npx dsoffice render --input report.xlsx --output-dir <new-directory> --sheet <name> --range A1:D20` and view the PNG files it writes there (the directory must not exist yet), or refresh formulas with `npx dsoffice recalculate --input workbook.xlsx --output workbook-recalculated.xlsx` (the output file must not already exist). `npx dsoffice capabilities --json` reports the backend and supported formats. If no renderer works, skip rendering and report the visual status as described in Check and deliver; if no recalculating engine is available, preserve the formulas and report that calculated values were not refreshed.

## Read and modify

Use `openpyxl` for existing XLSX workbooks and targeted cell or style changes. Load with `data_only=False` when formulas must survive. Inspect sheet names, the affected cell types, formulas, styles, merged ranges, and referenced ranges before editing. Check the saved file by reopening it, including unchanged content that the request requires preserving.

Use pandas for data analysis and transformations. A DataFrame is not the workbook: exporting it over an existing file can lose sheets, formulas, charts, and formatting. Write analysis results back to the intended ranges with openpyxl. `XlsxWriter` can create new workbooks, but cannot read or modify existing ones.

For a new workbook, the workspace interpreter can write editable values, styles, and formulas directly:

```python
from openpyxl import Workbook
from openpyxl.styles import Font

workbook = Workbook()
sheet = workbook.active
sheet.title = "Revenue"
for row in [("Quarter", "Revenue"), ("Q1", 12), ("Q2", 18), ("Total", "=SUM(B2:B3)")]:
    sheet.append(row)
for cell in sheet[1]:
    cell.font = Font(bold=True)
sheet.column_dimensions["A"].width = 18
sheet.column_dimensions["B"].width = 18
workbook.save("report.xlsx")
```

Preserve numbers, dates, booleans, and identifiers as the intended cell types; formatting is not a type conversion. For modifications, load the existing file with `openpyxl.load_workbook("input.xlsx", data_only=False)`, change the requested ranges, and save a separate result. Avoid a DataFrame round trip when workbook features must survive.

Writing a formula does not calculate its result. openpyxl and XlsxWriter do not evaluate formulas; `data_only=True` returns cached values that may be absent or stale. When calculated results must be refreshed, recalculate with a spreadsheet engine, for example `npx dsoffice recalculate` (see Rendering and recalculation above), or another recalculation service the workspace provides, and open the result with openpyxl using both `data_only=False` and `data_only=True` to check that formulas survive and cached values match the expected results. A plain LibreOffice headless conversion may or may not recalculate depending on its settings, so verify its cached values instead of assuming them. If no recalculation engine is available, preserve the original workbook and report that calculated values were not refreshed. Do not replace requested formulas with constants or report stale or absent cached values as newly calculated results.

Do not rename `.xls`, `.xlsb`, encrypted files, or macro-enabled files to `.xlsx`: they need an appropriate supported operation, and this skill does not convert formats. Tell the user when the input is one of these. `keep_vba=True` can preserve VBA package content in an XLSM workflow, but does not execute or edit macros. Preserve the original and verify each workbook feature the task depends on.

## Check and deliver

Reopen the saved workbook with openpyxl and verify the requested sheet names, values, types, formulas, styles, and totals against the source data, including unchanged content that must be preserved. These checks do not calculate formulas or judge workbook appearance.

Render when the user asks for images or visual inspection, or when the task targets appearance, such as cell fill colors, text alignment, spacing, or sizing; a request to skip rendering takes precedence. When a renderer is available (see Rendering and recalculation above), render the affected sheet and range, since worksheet numbers are not PDF page numbers, and inspect the result. Do not render new workbooks, data edits, or formula edits merely to verify accompanying bold headers or number formats; check these with openpyxl alone.

A fully transparent or uniformly blank image of populated content means the renderer failed, which ends visual checks for the task and leaves the source as it is. When content and structure checks pass but no renderer is available, state the visual status only as "Content and structure checks passed; visual inspection was not completed." or "内容与结构检查通过；视觉检查未完成。".

Deliver after the requested data checks pass and any required recalculation finishes. Report the final path of `report.xlsx` in the workspace and keep the file in place; omit intermediate scripts and reports unless requested. If the session supports attaching or presenting files, use it; otherwise deliver the workspace path.
