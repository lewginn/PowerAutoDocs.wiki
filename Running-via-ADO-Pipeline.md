# Running via ADO Pipeline

The ADO pipeline runs PowerAutoDocs automatically inside Azure DevOps. Once set up, it triggers on demand (or on a schedule) and publishes documentation without anyone needing to run anything manually.

ADO provides the Node.js environment — nothing needs to be installed on any machine.

## What you need

- An Azure DevOps project with your solution repo
- A wiki enabled in the ADO project (**Project Settings → Overview → Azure DevOps Wiki**)
- Permission to create pipelines and pipeline variables
- Permission to grant the Build Service account Contribute on the repo (for the cache commit-back — see step 4)

## The folder layout

The sample pipeline expects a `PowerAutoDocs/` folder at the root of your client repo:

```
your-repo/
├── PowerAutoDocs/
│   ├── powerautodocs.yml            ← the pipeline
│   ├── doc-gen.config.yml           ← the config
│   └── .powerautodocs-cache/        ← created and committed by the pipeline
├── unpacked/
│   └── MySolution/
└── ...
```

`DOC_GEN_CONFIG_DIR` points the tool at that folder. The command itself still runs from the repo root, so `solutions[].path` and `output.path` stay relative to the repo root.

## Step 1 — Add the pipeline and config files

Copy both sample files into that folder:

| From | To |
|---|---|
| [samples/powerautodocs.pipeline.sample.yml](https://github.com/lewginn/PowerAutoDocs/blob/main/samples/powerautodocs.pipeline.sample.yml) | `PowerAutoDocs/powerautodocs.yml` |
| [samples/doc-gen.config.sample.yml](https://github.com/lewginn/PowerAutoDocs/blob/main/samples/doc-gen.config.sample.yml) | `PowerAutoDocs/doc-gen.config.yml` |

Fill in the config; you don't normally need to edit the pipeline at all. Commit and push both.

## Step 2 — Register the pipeline in ADO

1. In your ADO project, go to **Pipelines** in the left nav
2. Click **New pipeline**
3. Select **Azure Repos Git**
4. Select your repository
5. Choose **Existing Azure Pipelines YAML file**
6. Set the path to `/PowerAutoDocs/powerautodocs.yml`
7. Click **Continue**, then **Save** (don't run it yet)

## Step 3 — Add pipeline variables

In your pipeline, click **Edit → Variables** and add:

### Required

**`WIKI_PAT`** — a Personal Access Token that lets the pipeline write to your ADO Wiki. Only needed if you are publishing to the wiki.

1. In ADO, click your profile picture (top right) → **Personal access tokens**
2. Click **New Token**
3. Give it a name (e.g. `PowerAutoDocs`)
4. Set an expiry to suit your project
5. Under **Scopes**, select **Wiki** → **Read & Write**
6. Click **Create** and copy the token

Paste it as the value of `WIKI_PAT` and tick **Keep this value secret**.

`DOC_GEN_CONFIG_DIR` is already set inside the pipeline YAML (`$(Build.SourcesDirectory)/PowerAutoDocs`) — you only need a variable for it if you put the config somewhere else.

### Optional

| Variable | When to add | Notes |
|---|---|---|
| `POWERAUTODOCS_VERSION` | To pin a version | e.g. `1.6.0`. Defaults to `latest`. Pinning is recommended for client projects. |
| `ANTHROPIC_API_KEY` | AI enrichment via Anthropic | Mark secret |
| `AZURE_OPENAI_API_KEY` | AI enrichment via Azure OpenAI | Mark secret. Not needed with managed identity. |
| `AZURE_OPENAI_ENDPOINT` | AI enrichment via Azure OpenAI | Your resource endpoint URL |

> The variable *names* must match whatever you set as `apiKeyEnv` / `endpointEnv` in your config. `ANTHROPIC_API_KEY` and friends are just the sample's conventions — nothing in the tool hardcodes them.

> **Secret variables are not automatically visible to script steps in ADO.** They must be mapped through an explicit `env:` block. The sample pipeline already does this in step 3 — if you write your own, don't forget it, or the provider throws "environment variable X is not set".

## Step 4 — Grant the Build Service Contribute permission

The pipeline commits the cache folder back to the branch after each run. Without this permission the push fails (the documentation itself still generates fine, but every run pays full AI and diagram-render cost).

**Project Settings → Repos → your repo → Security** → find **"\<Project\> Build Service (\<Org\>)"** → set **Contribute** to **Allow**.

Grant only Contribute — the step does a plain fast-forward push, so *Force push*, *Bypass policies* and *Delete or disable repository* stay unset.

> **Inheritance being On is not the same as Contribute being granted.** Check that specific row reads `Allow`; neighbouring rows can show `Allow (inherited)` while Contribute reads `Not set`. If it is missing, the push is rejected with `TF401027: You need the Git 'GenericContribute' permission` — `GenericContribute` is Contribute's on-the-wire name.

→ [Why the cache is committed](Configuration-Caching#persisting-the-cache-in-ado)

## Step 5 — Run the pipeline

Click **Run pipeline** and run it against your main branch. Check the logs; if `output.wiki: true`, the pages appear under **Wiki** in the left nav.

## What the pipeline does

| Step | What it does |
|---|---|
| 0 | Checks out with `persistCredentials: true` so step 4 can push |
| 1 | Installs Node **24.x** |
| 2 | Replaces `REDACTED` in `doc-gen.config.yml` with the real `WIKI_PAT` |
| 3 | Runs `npx powerautodocs@$(POWERAUTODOCS_VERSION)`, mapping AI secrets through `env:` |
| 4 | Commits `PowerAutoDocs/.powerautodocs-cache/` back to the branch (`[skip ci]`) |
| 5 | Publishes `output/solution-documentation.docx` as a pipeline artifact |

## Trigger options

The sample pipeline is manual-trigger only. Edit the `trigger` section to change that:

**Manual only (default)**
```yaml
trigger: none
```

**Run on every push to main**
```yaml
trigger:
  branches:
    include:
      - main
```

**Scheduled — e.g. every weekday morning**
```yaml
schedules:
  - cron: "0 7 * * 1-5"
    displayName: Weekday morning run
    branches:
      include:
        - main
    always: true
```

> If you enable a push trigger, note that step 4's cache commit uses `[skip ci]` so it won't re-trigger the pipeline in a loop.
