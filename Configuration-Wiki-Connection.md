# Configuration — Wiki Connection

The `wiki` section tells PowerAutoDocs where to publish pages in your Azure DevOps Wiki. It's only needed if `output.wiki: true`.

If the block is absent entirely, the run logs `No wiki config — skipping publish` and produces local output only. If the block *is* present, **all five fields are required** — none is optional or guarded.

## Config

```yaml
wiki:
  organisation: MyOrg
  project: MyProject
  wikiIdentifier: MyProject.wiki
  parentPath: /My Solution
  pat: REDACTED
```

| Field | Description |
|---|---|
| `organisation` | Your ADO organisation — the part after `dev.azure.com/` in your ADO URL |
| `project` | Your ADO project name |
| `wikiIdentifier` | The identifier of the wiki to publish to — see below |
| `parentPath` | The wiki page path to publish under (e.g. `/My Solution`) |
| `pat` | Always the literal `REDACTED` in the committed file — the real value is injected at runtime |

## Finding your wikiIdentifier

1. In your ADO project, go to **Wiki** in the left nav
2. Look at the browser URL:
   `https://dev.azure.com/MyOrg/MyProject/_wiki/wikis/MyProject.wiki/`
3. The identifier is the segment after `/wikis/` — here, `MyProject.wiki`

If your project has multiple wikis, make sure you copy the identifier for the right one.

## The PAT — why REDACTED is correct

Committing a real Personal Access Token to a repo is a security risk, even a private one. So the committed config always contains the literal string `REDACTED`, and the real token is substituted in at run time.

**How the injection works:** the pipeline stores the token as a secret variable named `WIKI_PAT` and, before running PowerAutoDocs, does a `sed` replace of `REDACTED` in the config file. The real token is never committed.

> `WIKI_PAT` is a *pipeline* convention. PowerAutoDocs itself never reads it — it only reads `wiki.pat` from the config file. This differs from AI provider keys, which the tool *does* read from the environment.

**PowerAutoDocs refuses to publish if the PAT is empty or still the literal `REDACTED`.** If your publish step fails with a PAT error, the injection didn't run.

### Creating a PAT

1. In ADO, click your profile picture (top right) → **Personal access tokens**
2. Click **New Token**
3. Give it a descriptive name (e.g. `PowerAutoDocs`)
4. Set an appropriate expiry — note that an expired PAT fails the pipeline
5. Under **Scopes**, select **Wiki** → **Read & Write**
6. Click **Create** and copy the token immediately — ADO won't show it again

**For the pipeline:** paste it as a pipeline variable named `WIKI_PAT` and tick **Keep this value secret**. See [Running via ADO Pipeline](Running-via-ADO-Pipeline#step-3--add-pipeline-variables).

**For local runs:** do the same substitution the pipeline does, against a config file you never commit:

```bash
# macOS
sed -i '' "s/REDACTED/$WIKI_PAT/g" PowerAutoDocs/doc-gen.config.yml

# Linux
sed -i "s/REDACTED/$WIKI_PAT/g" PowerAutoDocs/doc-gen.config.yml
```

Make sure a config file containing a real PAT is gitignored, and restore the `REDACTED` placeholder before committing.

## parentPath

`parentPath` controls where in the wiki hierarchy pages are published. `/My Solution` publishes everything under a top-level page called "My Solution". You don't need to create that page in advance — it's created if it doesn't exist. To publish at the wiki root, use `parentPath: /`.

Note that PowerAutoDocs manages the pages beneath `parentPath`. Point it at a branch of the wiki you're happy for it to own, not at a page with hand-written content underneath.
