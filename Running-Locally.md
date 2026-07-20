# Running Locally

Running PowerAutoDocs locally is the quickest way to get started and the best way to test your config before committing to a pipeline setup.

## What you need

**Node.js 22 or later**
The package declares `engines.node: >=22`, and CI tests against Node 22 and 24. Node 18 and 20 are end-of-life and are not supported. Download the LTS version from [nodejs.org](https://nodejs.org). To check what you have:
```bash
node --version
```

**Power Platform CLI (`pac`)**
Used to unpack your solution ZIP into the XML files PowerAutoDocs reads. Install it from the [Microsoft docs](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction) or via the Power Platform Tools extension in VS Code.

```bash
pac --version
```

**A Chrome-family browser (optional)**
Only needed if you want ER and flow diagrams embedded in the Word document. PowerAutoDocs deliberately does *not* download its own Chromium — it uses Chrome, Chromium or Edge if it finds one installed. If it can't find one, the run still succeeds and the `.docx` simply has no diagrams. See [Troubleshooting](Troubleshooting#word-document-has-no-diagrams).

## Step 1 — Unpack your solution

PowerAutoDocs reads from unpacked solution files, not ZIP files:

```bash
pac solution unpack --zipfile MySolution.zip --folder ./unpacked/MySolution
```

- Replace `MySolution.zip` with the path to your solution ZIP
- Replace `./unpacked/MySolution` with where you want the files extracted — inside your repo

The folder must contain `Other/Solution.xml` — that's what identifies it as an unpacked solution. If it doesn't, the run fails.

Commit the unpacked folder to your repo. This is the source of truth PowerAutoDocs reads from on every run.

For multiple solutions, unpack each into its own subfolder:

```bash
pac solution unpack --zipfile Core.zip --folder ./unpacked/Core
pac solution unpack --zipfile Flows.zip --folder ./unpacked/Flows
```

## Step 2 — Create your config file

Create a `PowerAutoDocs/` folder in your repo, copy the sample config into it, and rename it:

[samples/doc-gen.config.sample.yml](https://github.com/lewginn/PowerAutoDocs/blob/main/samples/doc-gen.config.sample.yml)  →  `PowerAutoDocs/doc-gen.config.yml`

The filename must be exactly `doc-gen.config.yml`.

Then fill in the values for your project. See [doc-gen.config.yml](doc-gen.config.yml) for an overview, or jump to the section you need:

- [Solutions](Configuration-Solutions) — pointing at your unpacked folders
- [Output Formats](Configuration-Output-Formats) — wiki, Word
- [Wiki Connection](Configuration-Wiki-Connection) — only needed if publishing to ADO Wiki

> **Careful:** if PowerAutoDocs can't find a config file it does **not** fail. It logs a warning and runs on defaults — reading `./unpacked` with an empty publisher prefix. That looks like a successful run that documented almost nothing. If your output is mysteriously empty, check this first.

## Step 3 — Run

From your repo root, telling it where the config lives:

```bash
DOC_GEN_CONFIG_DIR=./PowerAutoDocs npx powerautodocs@latest
```

`npx` downloads and runs PowerAutoDocs automatically — nothing needs to be installed permanently.

If you keep `doc-gen.config.yml` in the repo root instead, you can drop the env var entirely:

```bash
npx powerautodocs@latest
```

> **Path gotcha:** `solutions[].path` and `output.path` resolve relative to the directory you *run the command from*, not to the config file. Only the cache folder resolves relative to the config file.

**Overriding output format for a single run**

```bash
npx powerautodocs@latest --wiki          # Wiki only
npx powerautodocs@latest --word          # Word only
npx powerautodocs@latest --wiki --word   # Any combination
```

Passing any output flag overrides the config for that run — only the formats you specify are generated.

→ [Full list of CLI flags](Reference-CLI-Flags)

## Environment variables

If you're publishing to an ADO Wiki locally, the config file should contain `pat: REDACTED` and you replace it at run time. Locally, the simplest approach is to put your real PAT in your (gitignored) local config file and never commit it — or replicate what the pipeline does:

```bash
sed -i '' "s/REDACTED/$WIKI_PAT/g" PowerAutoDocs/doc-gen.config.yml
```

> `WIKI_PAT` is a *pipeline* convention, not something PowerAutoDocs reads. The tool only ever reads `wiki.pat` from the config file — the pipeline substitutes the real value in before the tool runs. See [Wiki Connection](Configuration-Wiki-Connection#the-pat--why-redacted-is-correct).

If you're using AI enrichment locally, set the API key named by your `apiKeyEnv`:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
npx powerautodocs@latest
```

→ [AI Enrichment setup](Configuration-AI-Enrichment)
