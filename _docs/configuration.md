---
title: Configuration
description: config.yaml reference, environment overrides, provider routing, and the ~/.phi workspace layout.
group: Get started
order: 2
---

phi reads `~/.phi/config.yaml` (standard YAML). Environment variables override
it for one-off runs. `phi config` opens a full-screen terminal editor for the
same file — nothing is written until you save, and the previous file is kept
as `config.yaml.bak`.

```
phi config keys
  ↑↓ ←→      move / cycle a value        a   add a model
  ⏎          edit or open a picker       d   delete the focused row
  esc        close, or quit              f   fetch model ids from the provider
  ^s         save                        s   save        q  quit
```

An empty field means "not set", i.e. the value the loader would fill in; the
placeholder shows that value.

```yaml
# ~/.phi/config.yaml
models:
  - name: gpt-4o
    api: OpenAI
    api_key: sk-...
    base_url: https://api.openai.com/v1
    context_window: 128000
    default: true

skill_path: ~/.phi/skills
```

## Model parameters

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `name` | Yes | Model ID sent to the provider. |
| `api` | Conditional | `OpenAI`, `OpenAIResponses`, `Anthropic`, or `Gemini`. An empty value uses the OpenAI-compatible Chat Completions API. Set this explicitly for Anthropic and Gemini; phi does not infer the provider from the model name or URL. |
| `api_key` | Usually | Provider API key. `PHI_API_KEY` can override it for the default model. |
| `base_url` | No | Provider or gateway URL. Defaults are used for built-in presets; `PHI_BASE_URL` can override it for the default model. |
| `context_window` | No | Maximum context size in tokens. Built-in presets provide a default. |
| `default` | No | Uses this model at startup. If omitted, the first model is used. Only one model can be the default. |
| `max_tokens` | No | Output limit used for compaction summaries. |
| `think_enabled` | No | Enables provider reasoning payloads when supported. |
| `think_level` | No | Reasoning level such as `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`, depending on the model. `PHI_THINK_LEVEL` overrides the default model. |
| `preset` | No | Binds a custom gateway route to a built-in model preset. |
| `request_parameters` | No | Provider-specific request fields. Objects are merged recursively. |

For a built-in preset, usually only `name` and `api_key` are needed. See
[Supported models](https://github.com/pulseaiclub/phi/blob/main/doc/models.md) for
preset defaults and provider-specific behavior.

## Environment overrides

| Variable | Overrides |
| ---------------- | ------------------ |
| `PHI_API_KEY`    | `models[].api_key` (default model) |
| `PHI_MODEL`      | `models[].name` (default model) |
| `PHI_BASE_URL`   | `models[].base_url` (default model) |
| `PHI_SKILL_PATH` | `skill_path`       |
| `PHI_THINK_LEVEL` | `models[].think_level` (default model; `off` disables) |
| `PHI_PROMPT_HISTORY` | Composer prompt recall (`on` enables; off by default) |

Provider routing uses the explicit `api` field (`OpenAI` /
`OpenAIResponses` / `Anthropic` / `Gemini`). An empty `api` means
OpenAI-compatible `/chat/completions`; there is no name- or URL-based
guessing. Built-in presets (`deepseek-flash`, `gemini-2.5-flash`, …) fill in
`base_url` / `context_window` / thinking defaults, so only `name` and
`api_key` are required — see
[Supported models](https://github.com/pulseaiclub/phi/blob/main/doc/models.md).

## Sub-agents

Sub-agent tools (`agent_spawn`, `agent_wait`, and related tools) are enabled by
default. Disable them in `~/.phi/config.yaml` when they are not needed:

```yaml
agents:
  enabled: false
```

The `agents.models` mapping is optional. It selects the configured model for each
role; roles that are omitted inherit the parent session's model:

```yaml
agents:
  enabled: true
  models:
    explore: cheap-model
    review: strong-model
    worker: coding-model
```

| Role | Can edit files | Use for |
| ---- | -------------- | ------- |
| `explore` | No | Multi-step repository exploration and structure mapping. |
| `review` | No | Reviewing diffs and checks, then reporting findings. |
| `worker` | Yes | Scoped implementation tasks. |

The default role is `explore`. Sub-agent model settings can also be changed for
the current session from the settings palette; those changes do not update
`config.yaml`.

## Recommended model: DeepSeek Flash

phi + DeepSeek Flash — the best pairing: grounded, low hallucination, cache hit
rates near 100%.

Measured data — 39 LLM rounds, same session: prompt **16k→40k**, hit rate
**95–100%** (avg **98.7%**).

| Round | Prompt tokens | Cached tokens | Cache hit |
| ---: | ---: | ---: | ---: |
| 1 | 16,176 | 15,872 | **98.1%** |
| 10 | 20,163 | 20,096 | **99.7%** |
| 20 | 27,604 | 26,624 | **96.4%** |
| 30 | 35,245 | 35,072 | **99.5%** |
| 39 | 39,794 | 39,552 | **99.4%** |

## Workspace layout

```
~/.phi/
├── config.yaml   # global configuration
├── bin/          # downloaded search tools (fd, ripgrep)
├── skills/       # SKILL.md skill directories
├── extensions/   # <name>/phi.yaml + compiled exec binaries
├── jobs/         # sub-agent job artifacts (meta, logs, result.md)
└── session/      # persisted sessions, one dir per working directory
    └── <encoded-cwd>/
```
