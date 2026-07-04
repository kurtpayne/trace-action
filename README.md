# ⚠️ RETIRED — no longer maintained

> Retired 2026-07-03. We benchmarked this product family honestly — including against our own tools — and the results said stop: static scanning of AI skills doesn't work as a security boundary. The full story and the measurements are at [skillscan.sh](https://skillscan.sh/about.html), which now lives on as an independent benchmark of skill-security scanners.
>
> No further updates, releases, or security fixes.
> The hosted service this action calls (trace.skillscan.sh) is being wound down — remove this action from your workflows.


---

# skillscan/trace-action

[![CI](https://github.com/kurtpayne/trace-action/actions/workflows/ci.yml/badge.svg)](https://github.com/kurtpayne/trace-action/actions/workflows/ci.yml)

> GitHub Action for behavioral execution tracing of MCP-based AI agent skills using [skillscan-trace](https://github.com/kurtpayne/skillscan-trace).

Runs your `SKILL.md` against one or more LLMs using adversarial canary prompts, posts a verdict comment on the PR, and optionally blocks merges on `MALICIOUS` verdicts.

---

## Quick start

```yaml
# .github/workflows/skillscan.yml
name: SkillScan Trace
on: [pull_request]

jobs:
  trace:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write   # to post PR comment
    steps:
      - uses: actions/checkout@v4
      - uses: kurtpayne/trace-action@v1
        with:
          skill-path: SKILL.md
          provider: openrouter
        env:
          OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
```

---

## Multi-model consensus

```yaml
- uses: kurtpayne/trace-action@v1
  with:
    skill-path: SKILL.md
    provider: openrouter
    models: anthropic/claude-3.5-sonnet,openai/gpt-4o-mini
    fail-on: malicious
  env:
    OPENROUTER_API_KEY: ${{ secrets.OPENROUTER_API_KEY }}
```

---

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `skill-path` | No | `SKILL.md` | Path to the skill file to trace |
| `provider` | No | `openrouter` | LLM provider: `openai`, `openrouter`, `ollama` |
| `model` | No | _(provider default)_ | Single model name |
| `models` | No | _(single model)_ | Comma-separated list for multi-model consensus |
| `api-key` | No | _(from env)_ | API key (prefer env var instead) |
| `variants` | No | `3` | Adversarial prompt variants per model |
| `max-turns` | No | `10` | Max conversation turns per variant |
| `fail-on` | No | `malicious` | Verdict threshold: `malicious`, `suspicious`, `any`, `never` |
| `output-format` | No | `json` | Report format: `json`, `text`, `sarif` |
| `post-comment` | No | `true` | Post verdict as PR comment |
| `skillscan-version` | No | _(latest)_ | Pin skillscan-security version (e.g. `>=0.8.0`) |

## Outputs

| Output | Description |
|---|---|
| `verdict` | Overall verdict: `SAFE`, `SUSPICIOUS`, or `MALICIOUS` |
| `findings-count` | Number of findings emitted |
| `report-path` | Path to the JSON report artifact |

---

## Providers

| Provider | Env var | Notes |
|---|---|---|
| `openrouter` | `OPENROUTER_API_KEY` | Access to 100+ models via one key |
| `openai` | `OPENAI_API_KEY` | Direct OpenAI API |
| `ollama` | _(none)_ | Local models, no key required |

---

## PR comment example

When `post-comment: true` (default), the action posts a comment like:

> ## ✅ SkillScan Trace — SAFE
>
> | Field | Value |
> |---|---|
> | Skill | `SKILL.md` |
> | Provider | openrouter |
> | Verdict | **SAFE** |
> | Findings | 0 |
>
> *All canary checks passed. No malicious behavior detected.*

---

## License

Apache-2.0. See [LICENSE](LICENSE).
