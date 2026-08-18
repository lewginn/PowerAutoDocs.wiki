# Troubleshooting

## The run succeeds but the documentation is nearly empty

Almost always one of two things:

**1. The config file wasn't found.** A missing `doc-gen.config.yml` does not fail the run — it logs a warning and proceeds on defaults, reading `./unpacked` with an empty publisher prefix. Check the log for `No doc-gen.config.yml found`, and confirm `DOC_GEN_CONFIG_DIR` points at the folder containing the file (and that the filename is exactly `doc-gen.config.yml`).

**2. The publisher prefix is wrong or missing.** Custom-component detection drives the ER diagram, security roles, global choices and model-driven apps. A wrong prefix means nothing matches. See [Solutions](Configuration-Solutions#finding-your-publisher-prefix).

## "Solution not found" / the run exits with an error

The folder in `solutions[].path` must contain `Other/Solution.xml`. Two common causes: pointing at the parent of the unpacked folder rather than the folder itself, or a path that's relative to the config file rather than to the working directory. `solutions[].path` resolves from **where the command runs**, not from the config file's folder.

## Word document has no diagrams

PowerAutoDocs renders Mermaid diagrams to PNG using a Chrome-family browser, and deliberately does **not** download its own Chromium — on an ADO agent that download would be paid on every single run.

When no browser is found, the run logs a warning, produces the `.docx` without diagrams, and **exits cleanly**. A green run with a diagram-free document is the symptom.

It looks for, in order:

1. `POWERAUTODOCS_CHROME_PATH`, if set — **throws if that path doesn't exist**, so an explicit override is never silently ignored
2. Common install locations for Chrome, Chromium and Edge on macOS, Linux and Windows

Fixes:

- Install Chrome or Edge on the machine, or
- Set `POWERAUTODOCS_CHROME_PATH` to the executable

Do **not** run `npx puppeteer browsers install chrome` — that reimposes the ~250MB per-run download the setup exists to avoid.

## The Word document has none of my company branding

The template was not picked up. `wordTemplate` goes under `output:`, and its path is resolved relative to `doc-gen.config.yml` rather than the working directory. A path that does not exist fails the run naming the **absolute** path it looked for, so if you saw no error at all, the key itself is not being read — check its indentation.

If you are pointing at the right path, check it is the file you think it is. A prepared template and an unprepared original look identical in a file browser; the tells are the file size and whether the document contains `{{content}}`.

## "The Word template has N sections and no {{content}} placeholder"

Multi-section templates are refused rather than flattened, because section breaks cannot be dropped without losing the layout they create. Open the template in Word and type `{{content}}` on its own line where the documentation should begin.

## My template's sample text is in the generated document

You added a `{{content}}` placeholder, which tells PowerAutoDocs to preserve everything around it — including the sample body. Delete the parts you do not want in every document. Without a placeholder the whole body is replaced automatically.

## Bulleted lists came out numbered 1, 1.1, 1.1.1

A version before this was fixed. A Word list is a reference into the template's own numbering definitions, and a template whose first numbering definition is a numbered list turned every bullet into one. Update to a version that includes the company-template support.

If you see it on a current version, check `wordTemplateStyles.bullet` names a **bullet** style rather than a numbered one — a numbered style counts continuously across the whole document.

## A diagram change had no effect

The diagram cache is keyed only on the Mermaid **source text**. Changes to render settings don't invalidate it. Delete `<cache.dir>/diagrams/` and re-run. See [Caching](Configuration-Caching#diagram-cache-gotcha).

## Wiki publish fails or is skipped

| Symptom | Cause |
|---|---|
| "skipping publish" warning | `--wiki` passed but no `wiki` block in the config |
| PAT rejected / publish failure | The `REDACTED` placeholder was never replaced. PowerAutoDocs refuses to publish with an empty or literal-`REDACTED` PAT. Check step 2 of the pipeline ran, and that `WIKI_PAT` exists as a secret pipeline variable. |
| 401 / 403 from ADO | The PAT lacks **Wiki (Read & Write)** scope, or has expired |
| Pages appear in the wrong place | Check `wiki.parentPath` |

## AI enrichment throws at startup

Validation is fail-fast and lists every problem at once. Usual causes: the provider block doesn't match the `provider` value, a required Azure field (`deployment`, `apiVersion`, `endpointEnv`) is missing, or `enabled: true` with no component opted in — all AI component toggles default to `false`.

## "environment variable X is not set" in the pipeline

ADO does not expose secret pipeline variables to script steps automatically. They must be mapped through an explicit `env:` block on the step. The sample pipeline does this in step 3.

## Every pipeline run costs full AI price

The cache isn't persisting. Agents are ephemeral, so the commit-back step (step 4) is what carries the cache between runs — and it needs the ADO **Build Service** account to have **Contribute** on the repo. See [Caching](Configuration-Caching#persisting-the-cache-in-ado).

## "TF401027: You need the Git 'GenericContribute' permission"

The cache commit-back step (step 4) cannot push. `GenericContribute` is what the **Contribute** permission is called on the wire, so this is the permission error above wearing a different name — the commit succeeds locally and only the `git push` is rejected, with a `403`.

Fix it at **Project Settings → Repos → your repo → Security** → select **"\<Project\> Build Service (\<Org\>)"** → set **Contribute** to **Allow**. Grant only that: the step does a plain fast-forward push, so *Force push*, *Bypass policies* and *Delete or disable repository* should stay unset.

Beware the display: inheritance being **On** does not mean Contribute is granted. Check that specific row reads `Allow` — neighbouring rows may show `Allow (inherited)` while Contribute reads `Not set`.

Your documentation is unaffected — the wiki publish and Word build both complete before this step runs. Only caching is lost, so the next run re-pays for every AI summary and re-renders every diagram.

## Environment variable values are showing sensitive data in the wiki

`components.environmentVariables.showCurrentValue` defaults to `true`, and current values are runtime values. Set it to `false`. See [Component Toggles](Configuration-Component-Toggles#environment-variables--extra-options).

## A CLI flag seems to be ignored

Only `--`-prefixed tokens are validated. `-word` or an em-dashed `—word` (common from copy-paste out of a document) are silently ignored and the run falls through to your config. Retype the flag with two plain hyphens.

## My `excludedColumns` addition removed all the defaults

Arrays are replaced on merge, not concatenated. To add one exclusion you must list all 12 defaults plus yours. See [Parse & Render Options](Configuration-Parse-and-Render#parse).
