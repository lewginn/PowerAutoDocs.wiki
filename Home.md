# PowerAutoDocs

Automated as-built documentation generator for Power Platform solutions. Reads unpacked solution XML from Git and publishes structured, cross-linked documentation to an Azure DevOps Wiki and/or a Word document.

Latest version: **1.6.2** · Requires **Node.js 22 or later**

---

## Getting Started

| | |
|---|---|
| [How It Works](How-It-Works) | The two run modes and when to use each |
| [Running Locally](Running-Locally) | Set up and run on your own machine |
| [Running via ADO Pipeline](Running-via-ADO-Pipeline) | Set up automated runs in Azure DevOps |

## Configuration

| | |
|---|---|
| [doc-gen.config.yml](doc-gen.config.yml) | Overview of the config file — where it lives and how it's loaded |
| [Solutions](Configuration-Solutions) | Pointing PowerAutoDocs at your unpacked solution files |
| [Output Formats](Configuration-Output-Formats) | Wiki and Word — enabling and configuring each |
| [Company Word Template](Configuration-Word-Template) | Rendering the `.docx` into your own branded Word template |
| [Word Theme](Configuration-Word-Theme) | Branding the `.docx` output without a template |
| [Wiki Connection](Configuration-Wiki-Connection) | Connecting to your ADO Wiki, creating a PAT |
| [Component Toggles](Configuration-Component-Toggles) | Controlling which components are included in the output |
| [Parse & Render Options](Configuration-Parse-and-Render) | Column filtering, relationship filtering, form layout |
| [AI Enrichment](Configuration-AI-Enrichment) | Optional AI-generated summaries — providers, keys, cost |
| [Caching](Configuration-Caching) | The `cache.dir` folder, and why you commit it |

## Reference

| | |
|---|---|
| [CLI Flags](Reference-CLI-Flags) | All command-line flags and how they interact with config |
| [Full Config Reference](Reference-Full-Config) | Every field, its type and default value |
| [Sample Files](Reference-Sample-Files) | The two files you copy into your repo |
| [Troubleshooting](Troubleshooting) | Empty output, missing diagrams, publish failures |

---

[View architecture →](https://lewginn.github.io/PowerAutoDocs/) · [npm package →](https://www.npmjs.com/package/powerautodocs) · [GitHub →](https://github.com/lewginn/PowerAutoDocs)
