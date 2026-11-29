---
title: "Qwen 3.5 4B on 16 GB Mac mini: short versus long prompts in the bench logs"
date: 2026-11-28T21:38:26+05:30
draft: false
slug: "qwen35-4b-short-vs-long-prompt-on-16gb"
categories: ["Local AI"]
tags: ["qwen35", "4b", "short", "long", "prompt", "16gb", "buying-guide", "local-ai"]
description: "On a 16 GB Mac mini M4, qa/bench-20261127 records Qwen 3.5 4B at about 27 tok/s on short prompts and about 25.6 tok/s on long repetitive prompts, with peak resident memory up to 8.3 GB at 8K. 24 GB and 32 GB machines were not measured."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Qwen 3.5 4B on 16 GB Mac mini: short versus long prompts in the bench logs

This post reports measured figures from `qa/bench-20261127` for `qwen3.5:4b` on a 16 GB Mac mini M4 (Ollama 0.40.7). Earlier wording that cited 60.2 tok/s, 12.4 tok/s, a 32K context, or a 14.8 GB peak, and any speed or memory figures for 24 GB or 32 GB machines, does not appear in any `qa/bench-*` file and is not used here. Those figures were not measured.

## What the 27 November bench recorded

The runner compared a short open prompt (about 68 tokens) with a longer repetitive prompt (about 1,864 tokens) at `num_ctx` 4096 and 8192. Valid warm-run means from the bench README are:

| Prompt | Context | Mean generation speed (range) | Max resident memory |
| :--- | :--- | :--- | :--- |
| Short (open, ~68 tokens) | 4K (4096) | 27.06 tok/s (25.58-27.61) | 4.7 GB |
| Short (open, ~68 tokens) | 8K (8192) | 27.16 tok/s (26.31-27.64) | 5.5 GB |
| Long (repeat, ~1,864 tokens) | 4K (4096) | 25.60 tok/s (24.87-26.05) | 6.9 GB |
| Long (repeat, ~1,864 tokens) | 8K (8192) | 25.67 tok/s (25.01-25.82) | 8.3 GB |

*Source: `qa/bench-20261127/README.md` and `results.json`. Host: 16 GB unified memory. A 32K context was not part of this bench.*

On those logs, a longer prompt slowed the 4B model by about 5% at both 4K and 8K, not a collapse from 60 tok/s to 12 tok/s. Peak resident memory on the longest 8K case was 8.3 GB, not 14.8 GB. Context 8K versus 4K barely changed generation speed for this model in that file. An earlier short-prompt bench (`qa/bench-20261102`, 35-token prompt, 4K context) recorded 18.35 tok/s on the first (cold) run and 22.44 then 22.54 tok/s on the next two runs, which is also well below 60 tok/s.

## 24 GB and 32 GB were not measured

Apple's Mac mini (2024) tech specs list the M4 as 16 GB unified memory, configurable to 24 GB or 32 GB (support.apple.com/en-gb/121555, fetched 28 Nov 2026). This desk did not measure the 4B model on 24 GB or 32 GB machines. Speed and peak-memory rows for those sizes are not listed in `qa/bench-*` and are not stated here.

## Configuration and toolchain claims

The official Ollama documentation index fetched on 28 Nov 2026 lists pages for context length and a local FAQ, but those pages were not in the source pack. Specific environment-variable names, default context sizes, and comparisons that say Ollama manages context better than MLX, or that MLX defaults to larger contexts, are not confirmed in the pack and are not stated as facts here. Use the current official documentation for both tools.

## Hardware notes that stay inside the Apple extract

Apple lists the operating temperature as 10° to 35° C. Typical acoustical performance is given as 5 dBA at idle (operator position). The extract has no LLM-load sound or temperature table, and the bench files do not record fan speed or thermal throttling. Those effects are therefore marked not measured.

## Verdict

On the 27 November logs, Qwen 3.5 4B on a 16 GB Mac mini M4 stayed in the mid-20s tok/s for both short and long prompts, with a modest slowdown on the longer prompt and a peak resident size of 8.3 GB at 8K. That is a tighter fit than the short-prompt 4.7-5.5 GB figures, but it is not a 14 GB stall. If you need a 32K context, or figures from a 24 GB or 32 GB Mac mini, those were not measured here.

[Get the Mac Mini M4 16GB](/go/mac-mini-m4-16gb/) (UK: [Get the Mac Mini M4 16GB](/go/mac-mini-m4-16gb-uk/))
[Get the Ollama Server](/go/ollama/)
[Get the Open WebUI Interface](/go/open-webui/)
