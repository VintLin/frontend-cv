---
name: frontend-cv
description: Use when Codex needs to create, convert, redesign, preview, or export a CV/resume as print-ready HTML or PDF from YAML, JSON, Markdown, TXT, DOCX, PDF, or conversation-provided resume content.
---

# Frontend CV

Create print-ready resume HTML with the bundled renderer. Prefer the existing scripts and themes over hand-written one-off templates.

## Principles

- Output a single self-contained HTML file with inline CSS.
- Treat browser print / PDF export as the primary rendering target.
- Normalize source material into structured YAML before rendering.
- Use the built-in themes unless the user explicitly asks for custom design.
- Keep generated files in the user's target directory, not inside this skill directory unless the user asked for that.

## Inputs

| Input | Action |
| --- | --- |
| YAML / JSON resume data | Validate shape, then render. |
| PDF / DOCX / TXT / Markdown | Extract text, structure as YAML, then render. |
| Conversation notes | Build YAML from provided facts; mark missing facts instead of inventing. |
| Existing HTML resume | Reuse content when reliable; still render final output through this skill when possible. |

## Workflow

Set the skill path once so commands work from any project:

```bash
SKILL_DIR="/Users/Vint/Repos/01_Project_Personal/060_Skills/03_frontend-cv"
```

1. Determine source file(s), target output directory, target filename, and theme. If unspecified, use the current working directory and `classic`.
2. For document input, extract text:

```bash
python3 "$SKILL_DIR/scripts/extract_resume.py" <input_file> --output resume_data.txt
```

3. Convert extracted or provided content into `resume_data.yaml`. Preserve dates, titles, contact info, links, and achievement bullets; do not invent metrics.
4. Read `references/theme-presets.md` when choosing among built-in themes. Read `references/html-template.md` only when the renderer output needs targeted adjustment.
5. Render:

```bash
python3 "$SKILL_DIR/scripts/render_html.py" resume_data.yaml resume.html classic
```

6. Verify the HTML exists, opens locally, and includes print CSS. If a PDF is required, export with browser print or an available local PDF tool; do not add a new dependency without confirmation.

## Themes

| Theme | Renderer key | Use when |
| --- | --- | --- |
| Classic | `classic` | Stable general-purpose resume. |
| ModernCV | `modern` | Left-aligned modern layout with stronger hierarchy. |
| Sb2nov | `sb2nov` | Academic or publication-heavy profile. |
| Engineering Classic | `engineeringclassic` | Engineering resume with light blue accent. |
| Engineering Resumes | `engineeringresumes` | Compact black-and-white single-page style. |

If the user asks to choose visually, generate preview HTML files with the real resume data in a local preview directory and report their paths. If the user wants direct execution, pick the closest theme from the request and continue.

## Quality Checks

- YAML has `cv.name`, contact fields when available, and section arrays for experience, education, skills, projects, or summary.
- Output is self-contained HTML and does not depend on npm or a build step.
- Layout is readable in browser and print preview; section blocks avoid awkward page breaks.
- Font sizes, spacing, colors, and links remain legible in black-and-white printing.
- Final response includes output path, theme, and PDF export method or generated PDF path.

## Supporting Files

| File | When to use |
| --- | --- |
| `references/theme-presets.md` | Theme selection and characteristics. |
| `references/html-template.md` | Shared shell and section structure. |
| `scripts/extract_resume.py` | Extract text from PDF, DOCX, TXT, or Markdown. |
| `scripts/render_html.py` | Render YAML into themed HTML. |
