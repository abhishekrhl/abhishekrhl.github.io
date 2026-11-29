---
title: "Quiet desk, fans under load: what the Mac mini M4 spec actually lists"
date: 2026-11-28T21:38:26+05:30
draft: false
slug: "quiet-desk-fan-noise-mac-mini-under-load"
categories: ["Local AI"]
tags: ["quiet", "desk", "fan", "noise", "mac", "mini", "under", "load"]
description: "Apple's Mac mini (2024) tech specs list typical acoustical performance of 5 dBA at idle (operator position). This desk has no measured LLM-load dB, RPM, or temperature series in qa/bench-*, so those earlier tables are not used."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Quiet desk, fans under load: what the Mac mini M4 spec actually lists

A 16 GB Mac mini M4 can run local models on a desk, and people reasonably ask how loud it gets under load. This post stays inside Apple's Mac mini (2024) tech specs (support.apple.com/en-gb/121555, fetched 28 Nov 2026) and the measurement files on this desk. It does not state a fan curve.

Apple lists typical acoustical performance as 5 dBA at idle, measured at the operator position. The extract also has Sound Power Level and Sound Pressure Level headings, and a footnote that a configuration tested included a Mac mini with an Apple M4 chip, 10-core CPU, 10-core GPU, 16 GB unified memory and 512 GB storage. It does not include an LLM-load dB or RPM table.

## What was not measured

No `qa/bench-*` file on this desk records fan RPM, dB under load, or package temperature during inference. The earlier table of 18-22 dB at idle, 32-38 dB while loading a 4-bit model, and 45+ dB under heavy load, plus RPM bands of 0-800, 2,500-3,500, and 4,000+, is not used. A 75°C fan-curve threshold, a 15% RPM change when the room went from 20°C to 26°C, a 4 dB improvement from a 2-3 cm stand, and a 5°C drop from shrinking the context window from 8K to 2K were also not measured and are not used.

Operating temperature in the Apple extract is 10° to 35° C. That is the official operating range, not a measured intake-air study. The extract does not say how the cooling system is designed, or at what temperature a fan (if present) starts.

## Practical advice that does not pretend to be a lab result

Give the machine room to breathe: do not bury it in a closed cabinet if you care about heat or dust. A stand may help airflow, but this desk has no dB file that proves a 4 dB gain. Prefer a cooler room inside the official 10-35° C range rather than adding an unofficial 20° C versus 26° C result.

If the machine gets audible under a long generation, reduce other load, or try a smaller model or shorter context, and measure if you need a number. `ollama ps` will show you what is loaded; it will not show dB. Settings such as `GPU_LAYERS` in Open WebUI were not in the 28 Nov Open WebUI extract and are not documented here as official facts.

Apple lists 16 GB, 24 GB, and 32 GB M4 memory sizes, and a separate M4 Pro line with higher memory configurations. This post does not claim that 24 GB or 32 GB is quieter under load, or that an M4 Pro is "required" for 30B models, because those noise and fit claims were not measured. Memory size is listed as configurable at purchase.

[Mac mini M4 16GB](/go/mac-mini-m4-16gb/)
[Quiet Local AI Desk Checklist](/go/checklist/)
