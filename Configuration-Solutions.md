# Configuration — Solutions

The `solutions` section tells PowerAutoDocs where your unpacked solution files are and how to identify custom components within them.

## Unpacking solutions first

PowerAutoDocs reads from unpacked solution files — the XML and JSON produced by `pac solution unpack`. See [Running Locally](Running-Locally#step-1--unpack-your-solution) for the command.

The unpacked folder should be committed to your repo. PowerAutoDocs reads from it at documentation time.

## Basic setup — single solution

```yaml
solutions:
  - path: ./unpacked/MySolution
    publisherPrefix: cr123
    displayName: My Solution
```

| Field | Required | Description |
|---|---|---|
| `path` | Yes | Path to the unpacked solution folder. Must contain `Other/Solution.xml` — if it doesn't, the solution is skipped and the run exits with an error. |
| `publisherPrefix` | Yes in practice | The customisation prefix for your publisher. Drives custom-component detection everywhere. Omitting it logs a warning and degrades the output rather than failing. |
| `displayName` | No | Label used in the run log. Defaults to the `path` string. |

> `path` resolves relative to **the directory you run the command from**, not to the config file — even when `DOC_GEN_CONFIG_DIR` points elsewhere. In the sample pipeline the command runs from the repo root, so repo-root-relative paths are correct.

### Why publisherPrefix matters

It's what separates "your stuff" from the thousands of out-of-the-box Dataverse components. With it missing or wrong, the ER diagram, security roles, global choices and model-driven apps all lose their custom-component filtering and the output becomes unusable noise.

### Finding your publisher prefix

The prefix is the short string on all your custom components (e.g. `cr123_MyTable`). To confirm it:

1. Open the [Power Platform maker portal](https://make.powerapps.com)
2. Select the correct environment
3. **Settings** (gear icon) → **Advanced settings**
4. **Customisations** → **Publishers**
5. Find your publisher — the prefix is in the **Prefix** column

## Multi-solution projects

List every solution. Each is parsed independently and the results are merged into one set of documentation.

```yaml
solutions:
  - path: ./unpacked/CoreSolution
    publisherPrefix: cr123
    displayName: Core

  - path: ./unpacked/PluginsSolution
    publisherPrefix: cr123
    displayName: Plugins

  - path: ./unpacked/FlowsSolution
    publisherPrefix: cr123
    displayName: Flows
```

Solutions sharing a publisher prefix share a component namespace — entities, flows and other components are de-duplicated and cross-referenced automatically.
