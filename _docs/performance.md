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

| Metric | phi |
| --- | ---: |
| Release binary | **~15 MB** |
| Idle RSS (1 session) | **~21 MB** |
| 10 idle sessions (total RSS) | **~221 MB** |
| Time to first frame | **~31 ms** (26–49 ms) |
| Cold `go build` (empty `GOCACHE`) | **~5.5 s** |
| Warm rebuild | **~0.7 s** |
| Go source (excl. tests) | **~22k LOC** / 107 files |
| Go packages | **32** |
| Direct module deps | **6** (15 modules total) |
| Linked runtimes | system libs only (no Node / Electron / Python) |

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
