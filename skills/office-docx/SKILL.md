---
name: office-docx
description: Create, read, edit, and validate Word documents (.docx).
---

# Word documents

Use `python-docx` for DOCX creation and ordinary edits unless an explicit user or applicable AGENTS.md requirement names another library.

Run every Python script with the virtual environment at the workspace root: `.venv/bin/python` on macOS/Linux, `.venv\Scripts\python.exe` on Windows. If `.venv` does not exist, create it with the system Python (`python3 -m venv .venv`, or `python -m venv .venv` on Windows), then install any package this workflow is missing into it with that interpreter's pip, for example `.venv/bin/python -m pip install python-docx`. Creating the environment and installing packages into it needs no approval, but keep every install inside `.venv`; never install into a system or global environment. If no system Python exists, ask the user for permission before installing one.

After setup, report the environment path and the packages installed. Before the first script, check that the interpreter can import `docx`, and tell the user if a package still cannot be imported after installation.

Keep scripts, intermediate files, and final documents in the workspace; the skill directory is a read-only shared resource, so do not write there. Use the requested language and preserve the document's design unless a redesign is requested.

Name Python scripts for their task, such as `edit_docx.py`; avoid module names such as `inspect.py`, `docx.py`, or `zipfile.py` that shadow imported libraries.

## Rendering (optional)

python-docx cannot render pages. To inspect appearance, use a renderer the workspace provides: LibreOffice headless (`soffice --headless --convert-to pdf --outdir <directory> report.docx`) or the `dsoffice` CLI from `@deepseek-ai/libreoffice-kit`. Install `dsoffice` once per workspace from the workspace root with `npm i -D @deepseek-ai/libreoffice-kit@0.2.3` (Node.js 22.19 or newer; the package ships its own LibreOffice engine, WASM on Linux and native on macOS and Windows, so no system LibreOffice is needed), then run `npx dsoffice render --input report.docx --output-dir <new-directory> --pages 1` and view the PNG files it writes there; the directory must not exist yet, and page numbers are one-based (omit `--pages` to render every page). `npx dsoffice capabilities --json` reports the backend and supported formats. If no renderer works, skip rendering and report the visual status as described in Check and deliver.

## Create and edit

For text edits, locate the target by its text or position and inspect only its runs and formatting. A title can be an ordinary paragraph without a Title style or document-property title. Update the relevant runs; assigning paragraph `.text` destroys run formatting. Save a new file unless an in-place edit is requested. For ordinary text edits, do not unzip the document, enumerate ZIP members, dump raw XML, or inspect core properties, headers, or footers unrelated to the target. Investigate these only for a concrete failure, an ambiguous target, an unsupported feature, or an explicit user requirement. Rebuilding a document can lose unsupported features.

Use paragraph styles for headings and body text. Size tables for the section that contains them, and account for merged cells and nested tables. Chinese, Japanese, and Korean text may need an explicit `w:eastAsia` font assignment in addition to `run.font.name`; font names alone do not establish glyph availability or rendered appearance.

For a new document, run this with the workspace interpreter:

```python
from docx import Document

document = Document()
document.add_heading("Project report", level=0)
document.add_paragraph("Summary", style="Heading 1")
document.add_paragraph("The requested findings go here.")
document.save("report.docx")
```

python-docx does not paginate or render documents. Do not represent ordinary replacement, colored text, or comments as tracked changes. When real revisions or unsupported OOXML features matter, preserve their package parts and verify the requested operation rather than silently discarding them. When writing package parts directly, create a new ZIP and copy each unchanged member once; appending a replacement member duplicates its name and corrupts the package.

## Check and deliver

Reopen the saved document with python-docx and verify the requested content, related formatting, and unchanged content that must be preserved. These checks complete routine validation; deliver the file once they pass. ZIP integrity, package inventories, and metadata matter only for a concrete failure.

When the user asks for images or visual inspection, or when styling, font color, spacing, sizing, or text alignment is the requested edit, render the changed page with an available renderer (see Rendering above) and inspect it. A request to skip rendering takes precedence. New documents and content edits, with incidental basic formatting, are checked with python-docx alone.

A fully transparent or uniformly blank image of populated content means the renderer failed, which ends visual checks for the task and leaves the source as it is. When content and structure checks pass but no renderer is available, state the visual status only as "Content and structure checks passed; visual inspection was not completed." or "内容与结构检查通过；视觉检查未完成。".

Report the final path of `report.docx` in the workspace. If the session supports attaching or presenting files, use it; otherwise deliver the workspace path.
