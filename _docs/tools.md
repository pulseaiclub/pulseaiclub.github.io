---
title: Tools
description: The built-in tools the model can call, and how sub-agent jobs stay out of the parent context.
group: Using phi
order: 6
---

phi gives the model a small, fixed toolset. Everything else — MCP servers,
skills, extension tools — rides on top of these through URLs and the tool
loop, so the model's tool list stays short.

| Tool | Purpose |
| -------------- | -------------------------------------------- |
| `bash` | Run a shell command in the working directory |
| `read` | Read a file |
| `write` | Write a file |
| `edit` | Targeted edits: anchored `FIND` / `PUT` patches applied atomically |
| `grep` | Regex search across files |
| `find` | File patterns (fd) |
| `ls` | Directory listing |
| `agent_spawn` | Start an isolated sub-agent job (async) |
| `agent_wait` | Wait for a job; returns the short summary only |

Sub-agent transcripts live under `~/.phi/jobs/<id>/` and are **not** injected
into the parent context — only the wait/task summary is. See
[Sub-agents](/docs/subagents/).

`read`, `ls`, and `write` also reach MCP servers through `mcp://` URLs, and
`read` opens skills through `skills://` URLs. Neither adds tool schemas to the
prompt. See [MCP](/docs/mcp/) and [Skills](/docs/skills/).

Fast search tools (`fd`, `ripgrep`) are downloaded on first startup into
`~/.phi/bin` when missing.
