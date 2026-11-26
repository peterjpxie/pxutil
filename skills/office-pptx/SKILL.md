---
name: office-pptx
description: Create, read, edit, and validate PowerPoint presentations (.pptx).
---

# PowerPoint presentations

Use `python-pptx` unless an explicit user or applicable AGENTS.md requirement names another library. Do not install npm packages to author presentations; the optional `dsoffice` renderer described under Rendering is the only npm dependency this skill may add.

Run every Python script with the virtual environment at the workspace root: `.venv/bin/python` on macOS/Linux, `.venv\Scripts\python.exe` on Windows. If `.venv` does not exist, create it with the system Python (`python3 -m venv .venv`, or `python -m venv .venv` on Windows), then install any package this workflow is missing into it with that interpreter's pip, for example `.venv/bin/python -m pip install python-pptx`. Creating the environment and installing packages into it needs no approval, but keep every install inside `.venv`; never install into a system or global environment. If no system Python exists, ask the user for permission before installing one.

After setup, report the environment path and the packages installed. Before the first script, check that the interpreter can import `pptx`, and tell the user if a package still cannot be imported after installation.

Keep scripts and output files in the task workspace; the skill directory is a shared read-only resource, so do not write there. Match the requested slide language and the supplied presentation's design when editing it.

Name Python scripts for their task, such as `edit_pptx.py`; avoid module names such as `inspect.py`, `pptx.py`, or `zipfile.py` that shadow imported libraries.

## Rendering (optional)

python-pptx cannot measure layout or render slides. To inspect appearance, use a renderer the workspace provides: LibreOffice headless (`soffice --headless --convert-to pdf --outdir <directory> report.pptx`) or the `dsoffice` CLI from `@deepseek-ai/libreoffice-kit`. Install `dsoffice` once per workspace from the workspace root with `npm i -D @deepseek-ai/libreoffice-kit@0.2.3` (Node.js 22.19 or newer; the package ships its own LibreOffice engine, WASM on Linux and native on macOS and Windows, so no system LibreOffice is needed), then run `npx dsoffice render --input report.pptx --output-dir <new-directory> --pages 1` and view the PNG files it writes there; the directory must not exist yet, and slide numbers are one-based (omit `--pages` to render every slide). `npx dsoffice capabilities --json` reports the backend and supported formats. If no renderer works, skip rendering and report the visual status as described in Check and deliver.

## Create and edit

Use `python-pptx` to inspect or modify an existing presentation. Inspect slide layouts, text runs, images, tables, and charts before editing. Change only the requested content, preserve mixed text formatting, and save to a new file unless the user requests an in-place edit. Rebuilding slides can discard unsupported animation, SmartArt, or other extension content.

For a new deck, use `python-pptx` with editable text, tables, and charts. Use local image assets rather than network-dependent image URLs. Set slide dimensions, text sizes, and chart data explicitly.

A minimal editable deck, run with the workspace interpreter:

```python
from pptx import Presentation
from pptx.chart.data import CategoryChartData
from pptx.enum.chart import XL_CHART_TYPE
from pptx.util import Inches, Pt

presentation = Presentation()
presentation.slide_width = Inches(13.333)
presentation.slide_height = Inches(7.5)
slide = presentation.slides.add_slide(presentation.slide_layouts[6])
title = slide.shapes.add_textbox(Inches(0.6), Inches(0.4), Inches(12), Inches(0.8))
run = title.text_frame.paragraphs[0].add_run()
run.text = "Quarterly report"
run.font.size = Pt(30)
data = CategoryChartData()
data.categories = ["Q1", "Q2"]
data.add_series("Revenue", [12, 18])
slide.shapes.add_chart(XL_CHART_TYPE.COLUMN_CLUSTERED,
                       Inches(0.8), Inches(1.6), Inches(11.5), Inches(4.8), data)
presentation.save("report.pptx")
```

Use `Inches` or `Cm` for positions and sizes and `Pt` for font sizes. To edit a generated title while retaining its other slides and charts:

```python
from pptx import Presentation

presentation = Presentation("report.pptx")
for shape in presentation.slides[0].shapes:
    if shape.has_text_frame and shape.text == "Quarterly report":
        shape.text_frame.paragraphs[0].runs[0].text = "Quarterly results"
presentation.save("report-edited.pptx")
```

Check that text and images fit the slide dimensions, titles form a useful sequence, and chart labels agree with source values. Paragraph alignment does not move a text box: when a title must be centered on the slide, center both its paragraph and the text box against `presentation.slide_width`, then reopen to verify both. A native chart's embedded workbook is part of the deliverable and must contain the intended data.

## Check and deliver

Reopen the saved presentation with python-pptx to verify the requested slide count, content, formatting, chart data, and notes, including unchanged content that must be preserved. python-pptx reads text and properties but cannot measure layout: slide text sits in fixed-size boxes, so wrapping, overflow, overlap, and contrast appear only in a rendering.

Render the new or changed slides after any edit to what a slide shows, including its text, images, charts, sizes, positions, and styling, when a renderer is available (see Rendering above), for example LibreOffice headless or `dsoffice`. A request to skip rendering takes precedence. python-pptx checks alone cover speaker notes and document properties.

A fully transparent or uniformly blank image of populated content means the renderer failed, which ends visual checks for the task and leaves the source as it is. When content and structure checks pass but no renderer is available, state the visual status only as "Content and structure checks passed; visual inspection was not completed." or "内容与结构检查通过；视觉检查未完成。".

Deliver after these checks pass. Report the final path of `report.pptx` in the workspace and keep the file in place; leave intermediate images and reports out of delivery unless requested. If the session supports attaching or presenting files, use it; otherwise deliver the workspace path.
