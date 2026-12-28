# Routara JSON Translate for GitHub Actions

[![GitHub release](https://img.shields.io/github/v/release/36412749-collab/json-translate-action)](https://github.com/36412749-collab/json-translate-action/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)

Translate JSON locale files in GitHub Actions with [Routara](https://routara.ai/tools/json-translate?utm_source=github_action&utm_medium=repository&utm_campaign=json_i18n). Compare source and output key paths before committing a translation.

## Check a translation before running CI

1. Start with a small locale containing nested keys, placeholders and one URL. [Try the browser tool](https://routara.ai/tools/json-translate?utm_source=github_action&utm_medium=example&utm_campaign=json_i18n) with non-sensitive sample strings.
2. [Check keys, placeholders and types](https://routara.ai/guides/json-translation?utm_source=github_action&utm_medium=repository&utm_campaign=json_i18n) and review the target language in context.
3. [Create a Routara key](https://routara.ai/auth?mode=register&returnTo=%2Fapp&utm_source=github_action&utm_medium=repository&utm_campaign=json_i18n) and store it as a GitHub Actions secret. Review pricing and account eligibility before running a workflow.

The Action takes an origin, `https://api.routara.ai`, and builds its own path. In an OpenAI SDK application the base URL includes the version prefix, `https://api.routara.ai/v1`. See the [Python and Node.js examples](https://github.com/36412749-collab/routara-mcp/tree/main/examples/openai-sdk-migration).

## Quick start

```yaml
name: Translate locale JSON

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  i18n:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Translate JSON with Routara
        uses: 36412749-collab/json-translate-action@v1.0.1
        with:
          api-key: ${{ secrets.ROUTARA_API_KEY }}
          target-lang: en
          glob: 'locales/**/*.json'

      - name: Save translated files for review
        uses: actions/upload-artifact@v4
        with:
          name: translated-locales
          path: locales/
```


---

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `api-key` | Yes | - | Routara API key (`sk-or-v1-...`) |
| `target-lang` | Yes | - | Output locale such as `en`, `ja` or `zh-CN` |
| `glob` | | `**/*.json` | Bash globstar pattern |
| `api-base` | | `https://api.routara.ai` | API base URL |
| `locale` | | `en` | `Accept-Language` for API errors |
| `fail-on-validation` | | `false` | Fail step on validation warnings |
| `async-mode` | | `auto` | `auto` / `true` / `false` - async for large batches |
| `max-files-per-request` | | `5` | Sync chunk size |
| `poll-seconds` | | `5` | Async job poll interval |
| `poll-timeout-seconds` | | `1800` | Max async wait (30 min) |

## Outputs

| Output | Description |
|--------|-------------|
| `files-count` | Files matched by glob |
| `files-written` | Files successfully translated |
| `validation-warnings` | Files with structure warnings |

---

## How it works

1. **Match** JSON files via glob.
2. **Sync mode** (up to 5 files by default): chunked `POST /v1/tools/json-translate/batch`.
3. **Async mode** (>5 files or `async-mode: true`): `POST .../batch/async` then poll job then download ZIP.
4. **Validate** each output: JSON key paths must match source; failed runs trigger one repair retry.
5. **Write** translated files in place (same paths as matched).

---

## Async mode for large monorepos

```yaml
- uses: 36412749-collab/json-translate-action@v1.0.1
  with:
    api-key: ${{ secrets.ROUTARA_API_KEY }}
    target-lang: de
    glob: 'apps/**/locales/**/*.json'
    async-mode: true
    poll-timeout-seconds: '3600'
```

Async mode submits a job and polls for its result. Set a timeout that fits your workflow.

---

## Limits

Check your [current account and pricing](https://routara.ai/pricing?utm_source=github_action&utm_medium=repository&utm_campaign=json_i18n) before submitting large batches. Review output diffs before committing. Keep keys and private application data out of logs.

## Related

- [Markdown translate](https://routara.ai/tools/markdown-translate)
- [SRT subtitle translate](https://routara.ai/tools/srt-translate)
- [MCP for Cursor](https://github.com/36412749-collab/routara-mcp) - `npx -y routara-mcp`
- API docs - [routara.ai/docs](https://routara.ai/docs)

## License

MIT © 2026 Routara
