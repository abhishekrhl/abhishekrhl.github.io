---
title: "Qwen 3.5 9B on 16 GB Mac mini: 2K vs 8K speed and RAM"
date: 2026-11-28T21:38:26+05:30
draft: false
slug: "qwen35-9b-prompt-2k-vs-8k-speed"
categories: ["Local AI"]
tags: ["qwen35", "9b", "prompt", "2k", "8k", "speed", "buying-guide", "local-ai"]
description: "qa/bench-20261102-long records Qwen 3.5 9B on a 16 GB Mac mini M4 at 22.70 and 23.63 tok/s with 1,977- and 1,976-token prompts at 8K context, and 22.40 and 21.35 tok/s with a 7,797-token prompt at 16K context. Resident memory reached 8.11 GB and 9.07 GB."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Qwen 3.5 9B on 16 GB Mac mini: 2K vs 8K speed and RAM

This post reports measured figures from `qa/bench-20261102-long` for `qwen3.5:9b` on a 16 GB Mac mini M4 (Ollama 0.40.7). Earlier wording that cited about 45 tok/s and 4.2 GB at 2,048 tokens, or about 32 tok/s and 6.8 GB at 7,824 tokens, and a 29% speed drop, does not match that bench file (or later benches) and is not used here. The Ollama local FAQ was also not the source of those numbers: the 28 Nov official pack fetched only the docs.ollama.com index, not the FAQ page.

The 2 November long bench also does not isolate a clean 2K-versus-8K context comparison. The shorter runs used `num_ctx` 8192 with 1,977- and 1,976-token prompts; the longer runs used `num_ctx` 16384 with a 7,797-token prompt. Both context size and prompt length changed.

## Hardware constraints that are in the Apple extract

Apple's Mac mini (2024) tech specs (support.apple.com/en-gb/121555, fetched 28 Nov 2026) list the M4 configuration as 16 GB unified memory, configurable to 24 GB or 32 GB. Unified memory is the system's memory pool; the extract does not use the phrase "GPU VRAM," but it does list 16 GB unified memory for the M4. Operating temperature is 10° to 35° C. Storage temperature is -40° to 47° C. On the front, the unit has two USB-C ports with support for USB 3 (up to 10Gb/s). On the back, the M4 has three Thunderbolt 4 (USB-C) ports with support for Thunderbolt 4 (up to 40Gb/s), USB 4 (up to 40Gb/s), and DisplayPort; Thunderbolt 4 digital video output supports native DisplayPort 1.4 over USB-C. The M4 Pro rear ports are Thunderbolt 5 and are not claimed here.

The bench file does not record a swap event for these 9B runs, so this post does not claim that an 8K context "forces a hard swap."

## What the 2 November long bench recorded

| Model | num_ctx | Prompt tokens | Generation speed (two runs) | Resident memory (two runs) |
| :--- | :--- | :--- | :--- | :--- |
| qwen3.5:9b | 8192 | 1,977 / 1,976 | 22.70 and 23.63 tok/s | 7.84 GB then 8.11 GB |
| qwen3.5:9b | 16384 | 7,797 / 7,797 | 22.40 and 21.35 tok/s | 8.59 GB then 9.07 GB |

*Source: `qa/bench-20261102-long/results.json`. Host: Mac mini M4 16 GB.*

The mean generation rate moves from 23.17 tok/s on the shorter pair to 21.88 tok/s on the longer pair, about a 6% drop, not 29%. Resident memory on the last longer run was 9.07 GB. Subtracting that from 16 GB leaves 6.93 GB as arithmetic only; it is not a measured free-memory figure.

A later bench (`qa/bench-20261127`) recorded the 9B model at 4K and 8K with short and long prompts, including some swap growth on discarded 4K cells. The valid 8K open mean there was 22.42 tok/s (max resident 8.4 GB) and the 8K repeat mean was 23.90 tok/s (max resident 8.8 GB). Those later figures support a mid-20s tok/s band and an 8-9 GB resident size on 16 GB, not a 4.2-6.8 GB or 45-32 tok/s picture.

## Configuration notes

The official Ollama documentation index fetched on 28 Nov 2026 lists pages for context length and a local FAQ. Those pages were not in the source pack, so a default 4096-token window, environment variables such as `OLLAMA_CONTEXT_LENGTH`, `OLLAMA_NUM_PARALLEL`, and `OLLAMA_KV_CACHE_TYPE`, and any Flash Attention cache-quantisation details are not confirmed here. Use the current official documentation to set context length.

`vm_stat` can show memory and swap activity on macOS. A rising "Pages copy on write" line is not, by itself, treated here as proof of swap; the 2 November long bench does not include a swap series.

## Verdict

On the measured 2 November long logs, Qwen 3.5 9B on a 16 GB Mac mini M4 stayed in the low-to-mid 20s tok/s when the prompt grew from about 2K to about 8K tokens and `num_ctx` grew from 8K to 16K. Resident memory rose from 8.11 GB to 9.07 GB. That is a tighter fit on 16 GB than the 4B model, but the recorded speed change is modest. A clean 2K-versus-8K context test, at the same prompt length, was not in that file.

[Check Mac mini M4 specs](/go/mac-mini-m4-16gb/)
[Explore Llama.cpp alternatives](/go/llama-cpp/)
