---
name: policy-book-manuscript-workflow
description: Use this skill whenever the user is writing, expanding, revising, polishing, or finalizing a Chinese policy/technical book manuscript, textbook chapter, research monograph chapter, or long-form Chinese academic report, especially when the task involves teacher/editor requirements, Markdown plus Word deliverables, GB/T 7714 references, figure/table systems, standalone editable SVG figures, Chinese-heavy file paths, or requests such as 写书稿, 书稿形式, 终稿精修, 清稿, 扩写章节, 图表编号, 参考文献GB7714, 严格按要求写. This skill is intended for multi-chapter manuscript production, not ordinary short article polishing.
---

# Chinese Policy/Technical Book Manuscript Workflow

This skill captures the workflow for turning outlines, rough drafts, teacher comments, reference files, and figure requirements into a usable Chinese book-manuscript deliverable. Use it alongside `docx`, `scientific-writing`, `citation-management`, and figure skills when the task involves Word output, literature verification, or editable figures.

The goal is not to produce a bigger outline. The goal is a book-style manuscript that can be handed over: coherent chapters, stable structure, formal language, numbered figures/tables, verified references, standalone figure scripts, and a final Word/Markdown package with clear provenance.

## First Response

When this skill triggers, do not jump straight into rewriting. Start by identifying the newest working draft and all instruction files. Tell the user briefly which files you found and what you will preserve.

Use this posture:

- Preserve the user's current structure unless they explicitly ask for restructuring.
- Treat teacher/editor comments as binding requirements.
- Keep old versions intact; create a clearly named new version.
- Keep all project artifacts inside the project folder, not on the desktop or random temporary locations.
- For Chinese-heavy paths, prefer auto-discovery by filename/parent folder over hard-coded shell strings when commands may corrupt path text.

## Workspace Discipline

Before writing or generating anything, establish a project-local layout:

```text
project/
  manuscript/
  figures/
    R_scripts/ or scripts/
    01_plot_data_excel/
    02_figures_svg_editable/
    03_figures_pdf_vector/
    04_figures_png_preview/
  literature_cards/
  references/
  scripts/
  qa/
```

If the user supplies a project folder, keep generated files there. If temporary helper scripts are needed, place them under `project/scripts/`. If any helper was created elsewhere during the run, move it back into the project folder before finishing.

## Input Intake

Read the following before editing:

1. Newest draft manuscript: Markdown, DOCX, or both.
2. Outline or teacher framework.
3. Style requirement file, if present.
4. User complaints and revision notes from the current conversation.
5. Existing figure scripts, images, tables, and reference lists.

Determine whether the user wants:

- Expansion from outline to full manuscript.
- Deep revision of an existing manuscript.
- Final format/language cleanup only.
- Figure/table redraw or high-resolution export.
- Reference verification and GB/T 7714 cleanup.

Respect the scope. If the user says "不要再大幅扩写", do not add large new content.

## Research Before Expansion

For substantial expansion, do not draft from memory alone. Build a small evidence base first.

For each important topic, collect and summarize sources into literature cards:

- Standards and methods.
- Policy documents.
- International cases and databases.
- Academic reviews and methods papers.
- Chinese policy and standard documents.

Each literature card should record:

- Document name.
- Type.
- Core point.
- Which section it supports.
- How the point can be transformed into prose.
- Bibliographic information.

Do not invent references. Use official sources, standards pages, database documentation, institutional reports, or identifiable academic publications. If live facts may have changed, verify them.

## Book-Style Writing

Write in full prose, not bullet scaffolding. A book chapter should feel like an argument, not a filled template.

For each section, develop a distinct role:

- Chapter opening: position the chapter in the whole book.
- Application sections: explain why the scenario matters, how the database or method works, what fields/processes are needed, how it is implemented, and what risks remain.
- Problem sections: write by "problem manifestation - cause - consequence - international comparison - improvement path".
- Trend sections: separate institutional, technical, platform, and international-connection trends.
- Research outlook: turn future directions into research agendas, not slogans.
- Chapter summary: synthesize the chapter logic instead of repeating section titles.

Avoid repeating the same general sentence across sections. In particular, do not overuse:

- "数据库不只是因子库"
- "字段设计是落地关键"
- "在中国情境下..."
- "如果忽略这一点..."
- "围绕某某展开数据库建设..."

These ideas may appear, but each section needs its own concrete mechanism and example.

## Expansion Control

When the teacher or user gives target word counts, measure chapter body text excluding references. If under target, expand with specific mechanisms rather than padding.

Preferred expansion material:

- Field systems and data objects.
- Workflow steps and responsibility allocation.
- Platform interface and permissions.
- Evidence chain and audit state.
- Version governance and historical traceability.
- International method comparison.
- Chinese implementation scenario.
- Risk boundary and misuse prevention.
- Case-like examples using real standards, databases, or rules.

Do not expand by repeating broad claims.

## Figure And Table System

Every figure/table needs a stable book-manuscript pattern:

```text
正文引入句：其基本逻辑如图9-1所示。

[figure]

图9-1 简洁准确的图题

图后解释段：解释该图的逻辑、用途和与正文的关系。
```

For tables:

```text
表9-1 简洁准确的表题

[table]

表后解释段：说明表格如何支撑正文判断。
```

Rules:

- Keep the formal figure title only below the figure.
- Do not put duplicate figure titles both before and after the image.
- Each figure/table should have one lead-in sentence before it and one explanatory paragraph after it.
- Number figures continuously within each chapter: `图9-1`, `图9-2`; `图10-1`, `图10-2`.
- Number tables continuously within each chapter: `表9-1`, `表9-2`; `表10-1`, `表10-2`.
- Check for skipped or repeated numbers.
- Avoid captions like "图9-1概括了..." in place of formal titles. The title should be short; the explanation belongs in the body.

## Editable Figure Workflow

For formal manuscripts, prefer standalone figure scripts over one-off screenshots.

Recommended outputs:

- Editable SVG.
- Vector PDF.
- High-resolution PNG preview.
- Plot data table if the figure is data-driven.

For Chinese book figures:

- Use 宋体 or Microsoft YaHei for Chinese labels and Times New Roman fallback for Latin text.
- Use soft, readable colors; avoid heavy dark palettes and visually harsh gradients.
- Keep node labels short, usually no more than two lines.
- Make arrows clear and avoid text overlap.
- Use a consistent palette and arrow style across a chapter.
- For flowcharts, limit to the key nodes; put detailed explanation in the text.

If a figure is likely to be revised again, create or update a standalone script and name it by figure id, such as `fig_9_1.R`.

## Language Cleanup

During final cleanup, scan for:

- Abnormal spaces inside Chinese phrases.
- Broken or misplaced Chinese quotation marks.
- OCR or encoding residue.
- Template-like repeated openings.
- Repeated paragraphs created during expansion.
- Casual phrases that do not fit book style.

Common problem patterns to correct:

- "有没有一个可用数值" -> "是否存在适用数据"
- "计算 正确 和 声明有效" -> "计算正确和声明有效"
- "看 得懂、能比较、可复核" -> "看得懂、能比较、可复核"
- "排放贡献 和 管理可行性" -> "排放贡献和管理可行性"
- "机器筛查、人工定夺" -> "机器筛查、人工复核" or another formal expression suited to context.

Do not flatten all prose into the same sentence rhythm. Preserve natural transitions and section-specific emphasis.

## References

Use references to support the writing, but do not overload the body with numbered citations unless the user asks for them.

For Chinese book manuscripts where the user says "正文不要文内编号引用":

- Remove body references like `[1]`.
- Use natural prose such as "ISO 14067 将产品碳足迹置于生命周期评价框架下".
- Keep full references at the end of each chapter.

Reference cleanup:

- Use GB/T 7714 style unless the user specifies otherwise.
- Keep chapter reference numbering continuous.
- Delete duplicate, incomplete, no-year, no-title, or no-source entries.
- Verify standards and policy files when years or versions matter.
- Separate chapter reference sections if the manuscript is organized that way.

## Word And Markdown Deliverables

Prefer Markdown as the editable source of truth when the project already uses Markdown. Export Word from Markdown after cleanup.

For Word output:

- Use Chinese body fonts such as 宋体/仿宋 and Latin text as Times New Roman when required.
- Preserve real Word tables, not plain-text table blocks, when possible.
- Verify the DOCX by inspecting `word/document.xml` or extracting text.
- Check image count, table count, figure/table titles, and fonts.

Do not overwrite the user's only copy. Produce clearly named versions such as:

- `..._扩写版_v1.md`
- `..._终稿精修版_v1.docx`
- `..._终稿清稿版_v2.docx`

## Final QA Checklist

Before final response, run or manually confirm the checklist in `references/final_qa_checklist.md`.

At minimum report:

- Output file paths.
- Whether figure/table numbering was checked.
- Whether references were checked.
- Whether abnormal spaces/template residue were cleaned.
- Whether figures were redrawn or exported as editable SVG/PDF/PNG.
- Any limitations, such as references that could not be verified.

Keep the final answer short and practical. The user needs the deliverables and a concise self-check, not a long process essay.
