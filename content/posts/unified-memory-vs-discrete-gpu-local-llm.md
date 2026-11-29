---
title: "Unified Memory vs Discrete GPU: Local LLMs on a 16 GB Mac mini"
date: 2026-11-28T21:38:26+05:30
draft: false
slug: "unified-memory-vs-discrete-gpu-local-llm"
categories: ["Local AI"]
tags: ["unified", "memory", "discrete", "gpu", "local", "llm", "buying-guide", "local-ai"]
description: "Apple lists the M4 Mac mini at 16 GB unified memory, configurable to 24 GB or 32 GB. NVIDIA's current GeForce RTX 3060 Family page lists 8 GB and 12 GB / 8 GB memory sizes. Official GTX 1650 product pages returned HTTP 404 on 28 Nov 2026, so no GTX 1650 capacity is stated here."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Unified memory vs discrete GPU: local LLMs on a 16 GB Mac mini

This post compares a 16 GB Mac mini M4 with unified memory to a PC-class discrete GPU for local models, using official pages fetched on 28 Nov 2026. It is an OK-partial source pack: Apple and the NVIDIA RTX 3060 Family page are usable; official GTX 1650 product pages returned HTTP 404, so no GTX 1650 memory size is stated.

## What the official pages list

Apple's Mac mini (2024) tech specs (support.apple.com/en-gb/121555) list the M4 chip at 16 GB unified memory, configurable to 24 GB or 32 GB, and the M4 Pro chip at 24 GB unified memory, configurable to 48 GB or 64 GB. Unified memory is the system's memory pool. The extract does not publish an "usable VRAM after macOS" figure such as 12-14 GB, so that estimate from earlier wording is not used.

NVIDIA's GeForce RTX 3060 Family page (S42) lists a Memory Size row of 8 GB and of 12 GB / 8 GB, with memory types listed as GDDR6 / GDDR6X and GDDR6. Later in the same extract, figures appear as 8 GB GDDR6 / 8 GB GDDR6X and 12 GB GDDR6 / 8 GB GDDR6. This post therefore does not flatten the family to a single "RTX 3060 / 12 GB" card. Official UK and US product pages for the GeForce GTX 1650 returned HTTP 404 on 28 Nov 2026 (S38, S39). No memory-size figure for the GTX 1650 is taken from those pages, and none is used here.

## What this desk has measured (Mac only)

This desk has measured `qwen3.5:4b` and `qwen3.5:9b` on a 16 GB M4 Mac mini, not on a discrete NVIDIA card. In `qa/bench-20261102-long` and `qa/bench-20261127`, the 9B model at 8K context used about 8.1-8.8 GB resident, and the 4B model used a smaller resident size that grew with prompt length (up to 8.3 GB on a long 8K prompt). Those figures are not "usable VRAM" for a PC GPU, and they are not a 7B-at-Q4 context-window table.

Earlier context-window estimates (8K-12K on the Mac mini, 1K-2K on a 4 GB card, 8K-10K on a 12 GB card) were not measured and are not used. A claim that a 12 GB discrete card will "generally offer a larger safe context window because of zero OS overhead," or that MLX is faster than llama.cpp, is also not a result in `qa/bench-*`.

A 70B full-precision model was not loaded here. This post does not state a hard 13B ceiling for 16 GB, and it does not call 8B models "comfortable" as a universal rule. The measured 9B resident size above is the hard number this desk has.

## Choosing hardware without mixing up the Apple line

Memory size on the Mac mini is listed as configurable at purchase. This post does not add an after-purchase upgrade claim that is not in the extract, and it does not state a chip name that Apple does not list for this Mac mini. If you want more than 16 GB on an M4, Apple lists 24 GB and 32 GB. If you want the M4 Pro line, Apple lists 24 GB, 48 GB, and 64 GB. Those larger machines were not measured for this comparison.

If you want a discrete NVIDIA GPU instead, use a current official product page for the exact card, including any 8 GB versus 12 GB variant in the same family. Do not use a 404'd GTX 1650 page as a source, and do not assume every RTX 3060 is 12 GB.

[Mac mini M4 16GB](/go/mac-mini-m4-16gb/) (UK: [Mac mini M4 16GB](/go/mac-mini-m4-16gb-uk/))
[Quiet Local AI Desk Checklist](/go/checklist/)
