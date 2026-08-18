# doc-gen.config.yml

`doc-gen.config.yml` is the main configuration file for PowerAutoDocs. It tells the tool which solutions to document, what output formats to generate, and how to connect to your ADO Wiki.

## Where it lives

The file must be named exactly `doc-gen.config.yml`. The recommended location is a `PowerAutoDocs/` folder at the root of your repo, alongside the pipeline file and the cache folder.

PowerAutoDocs looks for it in this order:

1. The directory named by the `DOC_GEN_CONFIG_DIR` environment variable
2. The current working directory

```bash
# Locally
DOC_GEN_CONFIG_DIR=./PowerAutoDocs npx powerautodocs@latest

# In the ADO pipeline (already set in the sample pipeline YAML)
DOC_GEN_CONFIG_DIR: $(Build.SourcesDirectory)/PowerAutoDocs
```

> **A missing config file does not fail the run.** PowerAutoDocs logs a warning and proceeds on defaults — `./unpacked`, empty publisher prefix, wiki and Word both on. That produces a green run with near-empty documentation. If output looks wrong, confirm the config was actually found.

## Path resolution — read this once

| What | Resolves relative to |
|---|---|
| `solutions[].path` | the directory you run the command from (repo root in the pipeline) |
| `output.path` | the directory you run the command from |
| `cache.dir` | **the config file's own directory** |

This is deliberate: the cache lives next to the config, while solution and output paths stay repo-root relative regardless of where the config sits.

## Getting started

Copy the sample file from the repo and rename it:

[samples/doc-gen.config.sample.yml](https://github.com/lewginn/PowerAutoDocs/blob/main/samples/doc-gen.config.sample.yml)  →  `PowerAutoDocs/doc-gen.config.yml`

The sample contains every available field with comments explaining each one.

## Structure

| Section | What it controls |
|---|---|
| `solutions` | Which unpacked solution folders to read from |
| `output` | Which formats to generate and where to write files (incl. `wordTemplate` and `wordTheme`) |
| `parse` | What the parsers keep — column and relationship filtering |
| `render` | How components are presented (form layout) |
| `components` | Which component types to include |
| `erd` | Fine-tuning the ER diagram |
| `aiEnrichment` | Optional AI-generated summaries |
| `cache` | Where AI summaries and rendered diagrams are cached |
| `wiki` | How to connect to your ADO Wiki |

## Minimal example

The smallest useful config — one solution, wiki and Word output:

```yaml
solutions:
  - path: ./unpacked/MySolution
    publisherPrefix: cr123
    displayName: My Solution

output:
  path: ./output
  wiki: true
  word: true
  wordFilename: solution-documentation.docx

wiki:
  organisation: MyOrg
  project: MyProject
  wikiIdentifier: MyProject.wiki
  parentPath: /My Solution
  pat: REDACTED
```

> `pat: REDACTED` is intentional — never put a real PAT in this file. See [Wiki Connection](Configuration-Wiki-Connection).

> **Also set `components.environmentVariables.showCurrentValue: false` explicitly.** It currently defaults to `true`, and current values are runtime values that can contain connection strings and secrets. The sample config sets it to `false` for you; a hand-written config does not. See [Component Toggles](Configuration-Component-Toggles#environment-variables--extra-options).

## Sections in detail

- [Solutions](Configuration-Solutions)
- [Output Formats](Configuration-Output-Formats)
- [Word Theme](Configuration-Word-Theme)
- [Wiki Connection](Configuration-Wiki-Connection)
- [Component Toggles](Configuration-Component-Toggles)
- [Parse & Render Options](Configuration-Parse-and-Render)
- [AI Enrichment](Configuration-AI-Enrichment)
- [Caching](Configuration-Caching)
- [Full Config Reference](Reference-Full-Config)
