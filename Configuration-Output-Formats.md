# Configuration — Output Formats

PowerAutoDocs supports three output formats. They are independent — enable any combination.

## The three formats

| Format | What it produces |
|---|---|
| **ADO Wiki** | Structured, cross-linked pages published to your Azure DevOps Wiki via the REST API. Includes Mermaid ER diagrams and per-flow flowcharts. |
| **Word (.docx)** | A single self-contained document mirroring the wiki structure. A4, proportional column tables, auto-populated table of contents, themeable. Diagrams are embedded as images. |
| **PDF** | ⚠️ **Deprecated — planned for removal.** Still works, but unthemed, has no diagrams, and is not published to the wiki. Use Word. |

## Config

```yaml
output:
  path: ./output              # folder where Word and PDF files are written
  wiki: true                  # publish to ADO Wiki
  word: true                  # generate a Word document
  wordFilename: solution-documentation.docx
  wordDiagrams: true          # embed ER/flow diagrams as images in the Word doc
  pdf: false                  # deprecated
  pdfFilename: solution-documentation.pdf
```

| Field | Type | Default | Description |
|---|---|---|---|
| `path` | string | `./output` | Directory for local artifacts. Created automatically. |
| `wiki` | boolean | `true` | Publish to ADO Wiki. Setting `false` disables the wiki connection entirely. |
| `word` | boolean | `true` | Generate a Word `.docx` |
| `wordFilename` | string | `solution-documentation.docx` | |
| `wordDiagrams` | boolean | `true` | Render Mermaid diagrams to PNG and embed them in the `.docx`. Needs a Chrome-family browser; degrades to a warning (not a failure) if none is found. |
| `pdf` | boolean | `false` | Deprecated |
| `pdfFilename` | string | `solution-documentation.pdf` | |
| `wordTemplate` | string | *(absent)* | Render into your own branded Word template — see [Company Word Template](Configuration-Word-Template) |
| `wordTemplateStyles` | object | *(absent)* | Which of the template's named styles to borrow — see [Company Word Template](Configuration-Word-Template) |
| `wordTheme` | object | *(absent)* | Branding for the `.docx` — see [Word Theme](Configuration-Word-Theme) |

> **`wiki` and `word` both default to `true`.** A run with no config file at all still attempts a wiki publish and a Word build.

## Diagrams by format

| | ER diagram | Flow diagrams |
|---|---|---|
| ADO Wiki | Mermaid, rendered natively by ADO | Mermaid, rendered natively |
| Word | PNG images (`wordDiagrams: true`) | PNG images |
| PDF | none | none |

Diagram PNGs are cached — see [Caching](Configuration-Caching).

## Overriding at runtime

```bash
npx powerautodocs@latest --wiki          # Wiki only
npx powerautodocs@latest --word          # Word only
npx powerautodocs@latest --wiki --word   # Any combination
```

Passing any output flag makes that the complete output selection for the run — formats enabled in config but not named on the command line are suppressed. With no flags, config drives everything.

→ [Full CLI flag reference](Reference-CLI-Flags)
