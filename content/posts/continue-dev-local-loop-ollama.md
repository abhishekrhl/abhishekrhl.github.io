---
title: "Running Continue.dev with Ollama on a 16 GB Mac mini: a local coding loop"
date: 2026-10-30T11:42:00+05:30
draft: false
slug: "continue-dev-local-loop-ollama"
categories: ["Local AI"]
tags: ["local-ai", "apple-silicon", "ollama", "continue-dev", "mac-mini"]
description: "Continue.dev can talk to local Ollama models on a 16 GB Mac mini M4. This post stays inside official Continue and Apple docs, plus measured 4B and 9B resident sizes from qa/bench-*, and does not state swap or latency figures."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Running Continue.dev with Ollama on a 16 GB Mac mini: a local coding loop

Continue.dev can use local Ollama models for chat and tab-autocomplete on a 16 GB Mac mini M4. This post does not claim that two large models force a swap on every keystroke, or that completions stay under 300 ms: those timings and swap events were not measured in `qa/bench-*`.

For a broader look at how model size relates to 16 GB, see the [16 GB Ollama RAM model matrix](/posts/ram-model-matrix-16gb-ollama/) and [Continue.dev editor loop notes](/posts/continue-dev-editor-loop/).

## Memory: what was measured, and what was not

Apple's Mac mini (2024) tech specs list the M4 as 16 GB unified memory, configurable to 24 GB or 32 GB (support.apple.com/en-gb/121555, fetched 28 Nov 2026). How much of that pool macOS, VS Code, or Cursor use on a working desk was not measured here.

What the bench files do record for Ollama 0.40.7 on this 16 GB M4 is the chat models themselves:

* `qwen3.5:4b` at `num_ctx` 8192: last resident 4.41 GB in `qa/bench-20261102-long`, and up to 5.5 GB (short prompt) or 8.3 GB (long repetitive prompt) in `qa/bench-20261127`.
* `qwen3.5:9b` at `num_ctx` 8192: last resident 8.11 GB in `qa/bench-20261102-long`, and 8.4 GB (short) or 8.8 GB (long) in `qa/bench-20261127`.

A separate 7B autocomplete model at about 4.8 GB, a combined 9B-plus-7B footprint, and "5 to 6.5 GB" for the IDE were not in those files and are not used here. A `qwen2.5-coder:1.5b` or `nomic-embed-text` resident size was also not measured in `qa/bench-*`.

Two practical topologies follow from that, without unofficial totals:

* **Shared 4B loop.** Use `qwen3.5:4b` for both chat and tab-autocomplete. The 4B model alone has been measured in the 4.4-8.3 GB resident range depending on prompt and context. Whether it sits comfortably next to an IDE depends on what else is open, which was not measured.
* **9B chat plus a smaller autocomplete model.** The 9B model alone has been measured in the 8.1-8.8 GB resident range at 8K. Adding a second model on 16 GB may or may not fit; that combined footprint was not measured. Prefer official Ollama documentation for any limit on how many models stay loaded at once. Those settings were not in the 28 Nov official pack (the docs index was fetched, not the FAQ).

A 32B-class model such as `qwen2.5-coder:32b` was not measured here. This post does not state a weight size for it. Do not assume it fits in 16 GB.

## Continue configuration: YAML is current, JSON is deprecated

Continue's documentation fetched on 28 Nov 2026 (docs.continue.dev/customize/deep-dives/configuration, S37) stores local user configuration in `~/.continue/config.yaml` on macOS. `config.json` is listed as a deprecated legacy format, with a migration guide. This post therefore does not present a `config.json` block as a current production file. Use the current config.yaml reference in Continue's docs for field names, model providers, and tab-autocomplete options.

In prose, the working idea is: point Continue at a local Ollama chat model (`qwen3.5:4b` or `qwen3.5:9b`), a smaller Ollama model for tab-autocomplete if you use one, and an Ollama embeddings model if you use retrieval. Keep context length modest on the autocomplete slot so you are not also growing a large KV cache there. Exact keys belong in the official YAML reference, not in an unverified snippet.

## Unloading a model

To see what Ollama has loaded, and to release a model, the commands used on this desk are:

```zsh
ollama ps
ollama stop qwen3.5:9b
```

or `curl` to `http://127.0.0.1:11434/api/generate` with `keep_alive` set to `0`. Named LaunchDaemon environment variables are not confirmed in the 28 Nov official pack and are not required here.

## Hardware notes

The 16 GB M4 configuration is the machine these benches used. 24 GB and 32 GB M4 sizes are listed by Apple but were not measured for this Continue setup. Keyboard and mouse recommendations are out of scope for the claims in this post; they remain ordinary affiliate links if you want them.

* [Mac mini M4 16 GB](/go/mac-mini-m4-16gb/)
* [Quiet Local AI Desk Checklist](/go/checklist/)
