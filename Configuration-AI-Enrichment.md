# Configuration — AI Enrichment

AI Enrichment is an optional feature that generates short, plain-English summaries for the harder-to-read parts of a solution and injects them as a **Summary** section on each component's page.

It is off by default. Your base documentation is fully deterministic and identical whether or not AI Enrichment is enabled.

## What it summarises

| Component | What the summary covers |
|---|---|
| Power Automate Flows | Trigger, overall purpose, key actions and branching logic |
| Classic Workflows | Trigger conditions and step sequence |
| Business Rules | The condition being evaluated and what each branch does |
| Plugin Assemblies | What the plugin does, which entity/message it's registered on |
| Web Resources (JS) | A file-level summary, plus a one-line description per function |

The per-function descriptions for Web Resources replace the "Description" column in the functions table, which is almost always empty in real client code.

Only JavaScript web resources are summarised — other resource types are skipped.

## Minimum config

```yaml
aiEnrichment:
  enabled: true
  provider: anthropic

  anthropic:
    apiKeyEnv: ANTHROPIC_API_KEY

  components:
    flows: true
    classicWorkflows: true
    businessRules: true
    plugins: true
    webResources: true
```

**Every component toggle defaults to `false`.** Enrichment costs money, so opt-in is per component and deliberately does not mirror the main `components` block. Enabling `aiEnrichment` with no component opted in is an error, not a silent no-op.

## Providers

### Anthropic (Claude)

Best choice if you don't already have Azure OpenAI provisioned.

```yaml
aiEnrichment:
  enabled: true
  provider: anthropic

  anthropic:
    apiKeyEnv: ANTHROPIC_API_KEY    # NAME of the env var holding your key
    model: claude-haiku-4-5         # optional

  components:
    flows: true
    plugins: true
```

Get an API key at [console.anthropic.com](https://console.anthropic.com). `model` is optional — `claude-haiku-4-5` is the default and is optimised for cheap batch summarisation. Use a Sonnet model for higher-quality summaries at higher cost.

### Azure OpenAI

Best choice for organisations already on Azure OpenAI, particularly where data residency matters.

```yaml
aiEnrichment:
  enabled: true
  provider: azure-openai

  azureOpenAI:
    endpointEnv: AZURE_OPENAI_ENDPOINT    # NAME of the env var holding the endpoint URL
    apiKeyEnv: AZURE_OPENAI_API_KEY       # omit if useManagedIdentity: true
    useManagedIdentity: false
    deployment: my-gpt4o-deployment
    apiVersion: '2024-10-21'

  components:
    flows: true
```

| Field | Required | Notes |
|---|---|---|
| `endpointEnv` | Yes | Name of the env var holding the endpoint URL |
| `apiKeyEnv` | Yes, unless `useManagedIdentity: true` | Name of the env var holding the key |
| `useManagedIdentity` | No (default `false`) | Uses an Azure AD token provider instead of a key — zero secrets to rotate. The preferred enterprise path. |
| `deployment` | Yes | Deployment name on the Azure OpenAI resource |
| `apiVersion` | Yes | e.g. `'2024-10-21'` |

## Supplying keys at runtime

`apiKeyEnv` and `endpointEnv` hold the **name** of an environment variable — not the value. Nothing in PowerAutoDocs hardcodes `ANTHROPIC_API_KEY`; it reads whatever variable you name. That indirection is what keeps secrets out of the config file.

**Locally:**
```bash
export ANTHROPIC_API_KEY=sk-ant-...
npx powerautodocs@latest
```

**ADO Pipeline** — add the key as a **secret** pipeline variable with a name matching your `apiKeyEnv`, and make sure it's mapped through the step's `env:` block (the sample pipeline does this). ADO does not expose secret variables to script steps automatically. See [Running via ADO Pipeline](Running-via-ADO-Pipeline#step-3--add-pipeline-variables).

## Validation is fail-fast

If `enabled: true`, the config is validated **before any parsing starts** and throws with every problem listed at once when:

- `provider` is neither `anthropic` nor `azure-openai`
- the matching provider block is missing
- `anthropic.apiKeyEnv` is missing
- `azureOpenAI.endpointEnv` / `deployment` / `apiVersion` is missing
- `azureOpenAI` has neither `apiKeyEnv` nor `useManagedIdentity: true`
- no component is opted in

This is deliberate: if you opted into AI and got the shape wrong, you want to know in the first ten seconds, not after a full parse.

**Runtime API failures behave the opposite way** — an individual summary that fails is skipped, recorded in the run summary, and falls back to a stale cached summary if one exists. A flaky API call never fails your build.

## Cost and caching

Every component is reduced to a small snapshot of its meaningful content, hashed, and checked against the cache. Unchanged components are never re-sent to the API — no call, no cost.

The cache lives in the shared cache folder (`cache.dir`, default `.powerautodocs-cache`). Commit it, and re-runs are effectively free for anything that hasn't changed.

Force a full regeneration with `--regenerate-ai`.

→ [Caching](Configuration-Caching) for the full picture, including how to persist it on an ADO agent
