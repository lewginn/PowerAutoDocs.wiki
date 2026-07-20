# Reference — CLI Flags

CLI flags control PowerAutoDocs at runtime without changing your config file. Useful for testing a single output format, or forcing a one-off AI refresh.

## Usage

```bash
npx powerautodocs@latest [flags]
```

## Output flags

| Flag | Description |
|---|---|
| `--wiki` | Publish to ADO Wiki |
| `--word` | Generate Word output |
| `--pdf` | Generate PDF output — **deprecated, planned for removal** |

Combine freely:

```bash
npx powerautodocs@latest --wiki --word          # wiki and Word only
```

**Override behaviour** — passing *any* output flag makes the named set the complete output selection for that run. Formats enabled in config but not named are suppressed:

```
--word              → Word only          (wiki and pdf suppressed)
--wiki              → Wiki only          (word and pdf suppressed)
--word --wiki       → both               (pdf suppressed)
(no output flags)   → config drives everything
```

Since `wiki` and `word` both default to `true`, a flagless run against a default config attempts both.

`--wiki` with no `wiki` block in your config logs a warning and skips the publish rather than failing.

## AI flags

| Flag | Description |
|---|---|
| `--regenerate-ai` | Ignore the AI summary cache and regenerate every summary from scratch |

Use it after a significant config change, or when you want a clean pass. It does **not** affect which output formats are produced. Note that it re-bills every enabled component.

## Environment variables

| Variable | Purpose |
|---|---|
| `DOC_GEN_CONFIG_DIR` | Directory containing `doc-gen.config.yml`. Also the base for cache resolution. **Not** the base for `solutions[].path`. |
| `POWERAUTODOCS_CHROME_PATH` | Explicit path to a Chrome/Chromium/Edge executable for diagram rendering. Fails fast if the path doesn't exist. |
| *(whatever you name in `apiKeyEnv` / `endpointEnv`)* | AI provider credentials |

`WIKI_PAT` is **not** read by PowerAutoDocs. It's an ADO pipeline convention — the pipeline substitutes it into the config file before the tool runs.

## Unknown flags

An unrecognised `--`-prefixed flag exits immediately with an error listing the valid flags.

> This protection is partial: only tokens starting with `--` are checked. `-word`, `word` or an em-dashed `—word` are silently ignored, and the run falls through to your config. If a flag seems to have had no effect, check you typed two real hyphens.
