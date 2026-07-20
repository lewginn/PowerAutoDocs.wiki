# Reference — Sample Files

Two files in the repo are the client-facing contract. Every setup starts by copying them.

| File | Copy to | What it is |
|---|---|---|
| [`samples/doc-gen.config.sample.yml`](https://github.com/lewginn/PowerAutoDocs/blob/main/samples/doc-gen.config.sample.yml) | `PowerAutoDocs/doc-gen.config.yml` | Fully-annotated config with every available field |
| [`samples/powerautodocs.pipeline.sample.yml`](https://github.com/lewginn/PowerAutoDocs/blob/main/samples/powerautodocs.pipeline.sample.yml) | `PowerAutoDocs/powerautodocs.yml` | The ADO pipeline |

Remove `.sample` from both filenames. The config file's name must be exactly `doc-gen.config.yml`.

## Resulting repo layout

```
your-repo/
├── PowerAutoDocs/
│   ├── powerautodocs.yml
│   ├── doc-gen.config.yml
│   └── .powerautodocs-cache/        ← created and committed by the pipeline
├── unpacked/
│   └── MySolution/
│       └── Other/Solution.xml
└── output/                          ← generated; publish as an artifact, don't commit
```

## The sample config

Sections, in file order: `solutions`, `output` (with a commented-out `wordTheme`), `parse`, `render`, `components`, `erd` (commented), `aiEnrichment` (commented), `cache` (commented), `wiki`.

Blocks that are commented out are optional — uncomment only what you need.

Things the sample deliberately does for you:

- Sets `components.environmentVariables.showCurrentValue: false` — safer than the runtime default. **Keep it.**
- Sets `pdf: false` — PDF is deprecated
- Lists all 12 default `excludedColumns` explicitly, so editing the list is obvious
- Leaves `pat: REDACTED` — the pipeline replaces it at run time

What you must change:

- `solutions[].path`, `publisherPrefix`, `displayName`
- The whole `wiki` block (except `pat`)
- `powerPages: true`, if the project has a portal

## The sample pipeline

| Step | What it does |
|---|---|
| 0 | Checkout with `persistCredentials: true` |
| 1 | Node **24.x** |
| 2 | `sed` the real `WIKI_PAT` over `REDACTED` in the config |
| 3 | `npx powerautodocs@$(POWERAUTODOCS_VERSION)`, with AI secrets mapped through `env:` |
| 4 | Commit `PowerAutoDocs/.powerautodocs-cache/` back to the branch |
| 5 | Publish the `.docx` as a pipeline artifact |

Variables it uses:

| Variable | Set where | Default |
|---|---|---|
| `POWERAUTODOCS_VERSION` | pipeline YAML, overridable in the ADO UI | `latest` |
| `DOC_GEN_CONFIG_DIR` | pipeline YAML | `$(Build.SourcesDirectory)/PowerAutoDocs` |
| `WIKI_PAT` | ADO pipeline variables (secret) | — |
| AI keys | ADO pipeline variables (secret) | — |

Edits you may want to make:

- The `trigger:` block — it ships as `trigger: none` (manual only)
- Step 5 — remove it if you're not generating Word output
- Step 4 — remove the `git add -f` line if you'd rather not commit the cache (you then lose all cross-run caching)
- Step 3's `env:` block — drop the lines for AI providers you don't use

→ [Running via ADO Pipeline](Running-via-ADO-Pipeline) for the full walkthrough
