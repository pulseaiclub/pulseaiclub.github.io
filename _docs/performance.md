---
title: Performance log
description: phi's footprint, build performance, and prompt-cache measurements — new numbers land here.
group: Get started
order: 3
---

## Footprint

phi aims to stay cheap to run and cheap to hack on. The numbers in this table
are for a stripped release build (`CGO_ENABLED=0`, `-ldflags="-s -w"`),
measured on macOS arm64 unless noted.

![Time to first frame: phi 0.031s vs other terminal harnesses](/assets/img/perf-first-frame.png)

![Idle RAM, 1 session: phi 21.2 MB vs other terminal harnesses](/assets/img/perf-ram-1.png)

![Idle RAM, 10 sessions: phi 221 MB vs other terminal harnesses](/assets/img/perf-ram-10.png)

| Metric | phi |
| --- | ---: |
| Release binary | **~15 MB** |
| Idle RSS (1 session) | **~21 MB** |
| 10 idle sessions (total RSS) | **~221 MB** |
| Time to first frame | **~31 ms** (26–49 ms) |
| Cold `go build` (empty `GOCACHE`) | **~5.5 s** |
| Warm rebuild | **~0.7 s** |
| Go source (excl. tests) | **~57k lines** (~52k non-blank) / 353 files |
| Go packages | **89** |
| Direct module deps | **9** |
| Linked runtimes | system libs only (no Node / Electron / Python) |

Timing, memory, and size rows were measured on the macOS arm64 setup above and
have not been re-run since they were first published. The source, package, and
dependency rows were re-measured in December 2026 against the main branch:

- Source: non-test `*.go` files tracked by git in the root module (excluding
  `ext/`), counted with `wc -l` (lines) and `grep -cv '^\s*$'` (non-blank
  lines), because `cloc` and `tokei` were not available.
- Packages: directories containing `.go` files in the root module (excluding
  `ext/`, a separate module), equivalent to `go list ./...`.
- Direct deps: non-`// indirect` entries in the `require` blocks of `go.mod`.

## Prompt cache (DeepSeek Flash)

DeepSeek Flash is the pairing phi is tuned for: grounded output, low
hallucination, and prefix caching that holds up as the transcript grows.

Measured over 39 LLM rounds of one session — prompt **16k → 40k** tokens — the
cache hit rate stayed at **95–100%** (average **98.7%**):

| Round | Prompt tokens | Cached tokens | Cache hit |
| ---: | ---: | ---: | ---: |
| 1 | 16,176 | 15,872 | **98.1%** |
| 10 | 20,163 | 20,096 | **99.7%** |
| 20 | 27,604 | 26,624 | **96.4%** |
| 30 | 35,245 | 35,072 | **99.5%** |
| 39 | 39,794 | 39,552 | **99.4%** |
