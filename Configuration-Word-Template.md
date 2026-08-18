# Configuration — Company Word Template

`output.wordTemplate` renders the `.docx` **into your own branded Word template** instead of styling one from scratch. The document arrives with your logo, headers, footers, fonts, page size and margins already on it.

**Word-scoped only.** The wiki and PDF outputs are unaffected.

## The common case

Point it at your company template and run. There is nothing to prepare:

```yaml
output:
  wordTemplate: ./company-template.docx
```

The path is relative to `doc-gen.config.yml`, not to wherever the pipeline happens to run from.

Your template's own sample body is replaced by the generated documentation. Its styles, headers, footers and page setup are untouched. The run logs a note telling you the body was replaced.

## Keeping part of the template

If your template has a cover page or a back page you want to keep, type `{{content}}` in it — on its own line, where the documentation should begin. Everything around the placeholder is then preserved exactly.

This is **required** for templates with more than one section. Those are refused rather than flattened, because section breaks cannot be dropped without losing the layout they create.

## Borrowing the template's styles

By default only headings, page setup and furniture come from the template. Name its own table and bullet styles and generated content adopts those too:

```yaml
output:
  wordTemplate: ./company-template.docx
  wordTemplateStyles:
    table: 'Company Table'
    bullet: 'Company Bullet'
```

Find a style's exact name in Word under **Home → Styles** (right-click → Modify shows it).

| Field | Effect when set | When omitted |
|---|---|---|
| `table` | Data tables reference the style instead of painting their own borders and row shading | Tables are styled by [Word Theme](Configuration-Word-Theme) |
| `bullet` | Bulleted lists use the template's bullet glyph, font and colour | Lists use a ●/○/▪ cycle that signals nesting depth by glyph |

**Layout tables are deliberately left alone.** Some tables exist purely to lay content out in columns and have no header row; a bordered corporate style would draw a box around what is meant to be invisible.

**Name a bullet style, not a numbered one.** A numbered style shares one numbering instance across the whole document and would count continuously from the first list to the last.

## Using a template *and* a theme

These compose — it is not either/or, and you do not have to remove `wordTheme` to adopt a template.

| | Comes from |
|---|---|
| Fonts, heading styles, page size, margins, headers, footers | **The template.** `wordTheme` is bypassed for all of it. |
| Code-chip colour, table font size | **`wordTheme`.** Word has no way to express either. |
| Table colours | The template's table style if you named one, otherwise `wordTheme` |

With a template in use, anything `wordTheme` would otherwise *derive* from `accentColor` falls back to neutral grey, so a default brand colour cannot bleed into a document carrying yours. Colours you set explicitly are always honoured — only the derived fallbacks change.

## Three things worth knowing

**The table of contents fills itself in.** Word populates it when the document opens. If you are looking at a contents page that seems empty, you are looking at a document generated before this was added.

**Nesting in bulleted lists is carried by indent when you name a bullet style.** A Word paragraph style defines one list level, not nine, so depth shows as indentation rather than a changing glyph. Deep flow action trees are usually more readable with the default ●/○/▪ cycle; shallower lists look more on-brand with the style. Both are correct — pick per project.

**Templates and their unprepared originals look identical in a file browser.** The only reliable tells are the file size and whether it contains `{{content}}`. If a run produces an unbranded document, check you pointed at the file you think you did.

## What can go wrong

| Symptom | Cause |
|---|---|
| `Word template not found at /full/path` | The path is resolved relative to `doc-gen.config.yml`. The error names the absolute path it looked for. |
| `The Word template has N sections and no {{content}} placeholder` | A multi-section template. Add `{{content}}` where the documentation should begin. |
| Document is styled but has none of your branding | No template was picked up — check `wordTemplate` is under `output:` and the path is right |
| Output has your template's sample text in it | You added `{{content}}` but left the sample body around it. Delete what you do not want. |
