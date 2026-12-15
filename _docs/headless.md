---
title: Headless mode
description: Run one agent loop without a TUI — flags and exit codes for phi run.
group: Using phi
order: 5
---

```sh
phi run -p "fix the failing test in internal/tools"
```

Runs one agent loop without a TUI. Human logs go to stderr; with `--jsonl`,
machine-readable events go to stdout, one JSON object per line.

## Flags

| Flag | Description |
| -------------------- | ---------------------------------------------- |
| `-p, --prompt STRING` | Prompt to run (required) |
| `--jsonl` | Emit JSONL events to stdout |
| `--timeout DURATION` | Limit the agent run wall-clock time (e.g. `10m`; disabled by default) |
| `--session ID` | Resume a persisted session by id or unique prefix |
| `--continue-last` | Resume the newest persisted session for this directory |
| `--session-dir DIR` | Override the session storage directory |
| `--tools LIST` | Enable only these comma-separated built-in tools |
| `--model NAME` | Use a configured named model for this run |

`--tools` accepts built-in names such as `read,ls,grep`. MCP and agent tools
still append when configured; the flag only scopes the built-in toolset.

Model precedence for `phi run` is `--model` > config model > `PHI_MODEL`. An
unknown `--model` name fails before the loop starts and exits with code 3.

## Exit codes

| Code | Meaning |
| ---: | --- |
| `0` | Success |
| `1` | Runtime / LLM error (any loop error) |
| `3` | Config / usage error |
