# Reference — Full Config Reference

Every field in `doc-gen.config.yml`, with its default. For the reasoning behind each section, follow the links.

> Defaults here are the *runtime* defaults. The [sample config](Reference-Sample-Files) deliberately overrides a couple of them (notably `showCurrentValue`) with safer values.

## `solutions[]` — [details](Configuration-Solutions)

| Field | Type | Default | Notes |
|---|---|---|---|
| `path` | string | `./unpacked` | Resolved from the working directory. Must contain `Other/Solution.xml`. |
| `publisherPrefix` | string | `''` | Empty = warning + degraded output |
| `displayName` | string | the `path` value | Run-log label only |

## `output` — [details](Configuration-Output-Formats)

| Field | Type | Default |
|---|---|---|
| `path` | string | `./output` |
| `wiki` | boolean | `true` |
| `word` | boolean | `true` |
| `wordFilename` | string | `solution-documentation.docx` |
| `wordDiagrams` | boolean | `true` |
| `pdf` | boolean | `false` — deprecated |
| `pdfFilename` | string | `solution-documentation.pdf` |
| `wordTemplate` | string | *(absent → build from the theme)* |
| `wordTemplateStyles` | object | *(absent)* |
| `wordTheme` | object | *(absent → default theme)* |

### `output.wordTemplateStyles` — [details](Configuration-Word-Template)

| Field | Default |
|---|---|
| `table` | *(absent → tables styled by `wordTheme`)* |
| `bullet` | *(absent → ●/○/▪ cycle by nesting depth)* |

### `output.wordTheme` — [details](Configuration-Word-Theme)

| Field | Default |
|---|---|
| `accentColor` | `#2A6099` |
| `bodyFont` | `Calibri` |
| `headingFont` | `bodyFont`, else `Calibri Light` |
| `bodyFontSize` | `10.5` (points) |
| `bodyColor` | `#1A1A1A` |
| `headingColor` | `accentColor` |
| `headingRule` | `true` |
| `tableHeaderFill` | `accentColor` |
| `tableHeaderColor` | contrast-picked white / near-black |
| `tableBanding` | `true` |
| `tableFontSize` | `9` (points) |
| `tableBandFill` | 92% tint of `accentColor` |
| `tableBorderColor` | 70% tint of `accentColor` |
| `codeFont` | `Courier New` |
| `codeFill` | `#F2F2F2` |
| `codeColor` | `accentColor` darkened 35% |

## `parse` — [details](Configuration-Parse-and-Render)

| Field | Type | Default |
|---|---|---|
| `customColumnsOnly` | boolean | `false` |
| `excludeBaseCurrencyFields` | boolean | `true` |
| `excludeStandardRelationships` | boolean | `true` |
| `excludedColumns` | string[] | 12 system columns — **replaced, not extended, if you set it** |

## `render` — [details](Configuration-Parse-and-Render)

| Field | Type | Default |
|---|---|---|
| `formLayout` | `compact` \| `detailed` | `compact` |

## `components` — [details](Configuration-Component-Toggles)

| Field | Default |
|---|---|
| `tables` | `true` (render-only toggle) |
| `forms` | `true` |
| `views` | `true` |
| `relationships` | `true` |
| `flows` | `true` |
| `classicWorkflows` | `true` |
| `plugins` | `true` |
| `webResources` | `true` |
| `securityRoles` | `true` |
| `globalChoices` | `true` |
| `emailTemplates` | `true` |
| `modelDrivenApps` | `true` |
| `connectionReferences` | `true` |
| `powerPages` | **`false`** |
| `environmentVariables.enabled` | `true` |
| `environmentVariables.showDefaultValue` | `true` |
| `environmentVariables.showCurrentValue` | **`true`** ⚠️ set this to `false` |

Business Rules have no toggle — always documented.

## `erd` — optional, no defaults

| Field | Type |
|---|---|
| `excludeEntities` | string[] of entity logical names |
| `excludeRelationships` | string[] of relationship schema names |

## `aiEnrichment` — optional — [details](Configuration-AI-Enrichment)

| Field | Type | Default |
|---|---|---|
| `enabled` | boolean | `false` |
| `provider` | `anthropic` \| `azure-openai` | `anthropic` |
| `components.flows` | boolean | `false` |
| `components.classicWorkflows` | boolean | `false` |
| `components.businessRules` | boolean | `false` |
| `components.plugins` | boolean | `false` |
| `components.webResources` | boolean | `false` |
| `cacheFile` | string | *(unset)* — advanced override that bypasses `cache.dir` for the AI cache |

`anthropic`:

| Field | Default |
|---|---|
| `apiKeyEnv` | *(required)* |
| `model` | `claude-haiku-4-5` |

`azureOpenAI`:

| Field | Default |
|---|---|
| `endpointEnv` | *(required)* |
| `apiKeyEnv` | *(required unless `useManagedIdentity`)* |
| `useManagedIdentity` | `false` |
| `deployment` | *(required)* |
| `apiVersion` | *(required)* |

## `cache` — optional — [details](Configuration-Caching)

| Field | Type | Default |
|---|---|---|
| `dir` | string | `.powerautodocs-cache` — resolved relative to the config file |

## `wiki` — optional, no defaults — [details](Configuration-Wiki-Connection)

All fields are required when the block is present. Omitting the whole block produces local output only.

| Field | Notes |
|---|---|
| `organisation` | ADO org name |
| `project` | ADO project name |
| `wikiIdentifier` | usually `<Project>.wiki` |
| `parentPath` | root page path, e.g. `/My Solution` |
| `pat` | commit as `REDACTED`; injected at runtime |

## Merge behaviour

Your config is deep-merged over the defaults. **Arrays are replaced, not concatenated** — this is the source of most surprises, particularly with `parse.excludedColumns`.
