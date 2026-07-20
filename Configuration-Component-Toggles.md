# Configuration — Component Toggles

The `components` section controls which parts of your solution are documented. Everything except Power Pages is enabled by default — you only need this section to turn something off (or to turn Power Pages on).

**These toggles gate parsing, not just rendering.** A disabled component is never parsed at all, so turning things off makes runs faster as well as shorter.

## Config

```yaml
components:
  tables: true
  forms: true
  views: true
  relationships: true
  flows: true
  classicWorkflows: true
  plugins: true
  webResources: true
  securityRoles: true
  globalChoices: true
  emailTemplates: true
  modelDrivenApps: true
  connectionReferences: true
  powerPages: false           # opt-in — defaults off

  environmentVariables:
    enabled: true
    showDefaultValue: true
    showCurrentValue: false   # see the caution below
```

## Available toggles

| Toggle | Default | Notes |
|---|---|---|
| `tables` | `true` | Tables are always parsed (the merged model depends on them); the toggle suppresses their output only |
| `forms` | `true` | |
| `views` | `true` | |
| `relationships` | `true` | |
| `flows` | `true` | Power Automate cloud flows |
| `classicWorkflows` | `true` | |
| `plugins` | `true` | |
| `webResources` | `true` | |
| `securityRoles` | `true` | |
| `globalChoices` | `true` | |
| `emailTemplates` | `true` | |
| `modelDrivenApps` | `true` | |
| `connectionReferences` | `true` | |
| `powerPages` | **`false`** | Power Pages / Portal sites. Opt-in per project. |
| `environmentVariables` | object | See below |

> **Business Rules have no toggle.** They are always parsed and documented. They *do* have an AI enrichment toggle — see [AI Enrichment](Configuration-AI-Enrichment).

## Power Pages

Power Pages documentation is off by default because it's a large, comparatively new parser and is only relevant to projects that actually have a portal. Turn it on with:

```yaml
components:
  powerPages: true
```

## Environment variables — extra options

```yaml
environmentVariables:
  enabled: true
  showDefaultValue: true    # design-time value from the solution XML — low risk
  showCurrentValue: false   # runtime value — see caution
```

> ⚠️ **`showCurrentValue` currently defaults to `true`. Set it to `false` explicitly.**
> Current values are the *runtime* values and routinely contain connection strings, service endpoints and configuration secrets. Publishing them to a wiki that's shared broadly is a real data-exposure risk. The sample config sets it to `false` with a caution comment, so anyone who copies the sample is protected — anyone who hand-writes a config is not.

## Turning a component off

```yaml
components:
  emailTemplates: false
  globalChoices: false
```

Disabled components are excluded completely — not parsed, and not present anywhere in the output.

## ERD fine-tuning

The ER diagram on the Data Model page shows relationships between custom entities. Filtering happens in two tiers:

1. Publisher prefix + `parse.excludeStandardRelationships` (see [Parse & Render Options](Configuration-Parse-and-Render)) — this removes the bulk of the noise
2. The `erd` block — for whatever the first tier misses

```yaml
erd:
  excludeEntities:
    - cr123_auditlog
    - cr123_tempdata
  excludeRelationships:
    - cr123_account_cr123_auditlog
```

| Field | What it drops |
|---|---|
| `excludeEntities` | Entity logical names — removes the entity and all its edges |
| `excludeRelationships` | Relationship schema names — removes specific edges only |
