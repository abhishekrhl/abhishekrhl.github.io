---
title: "Quiet desk power draw: Mac mini M4 with local LLMs"
date: 2026-11-28T21:38:26+05:30
draft: false
slug: "quiet-desk-power-draw-mac-mini-m4"
categories: ["Local AI"]
tags: ["quiet", "desk", "power", "draw", "mac", "mini", "m4", "buying-guide"]
description: "Apple's Mac mini (2024) tech specs list maximum continuous power of 155 W. This desk has no watt-meter file in qa/bench-*, so earlier idle and generate watt figures are marked not measured."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Quiet desk power draw: Mac mini M4 with local LLMs

This post is about power draw on a 16 GB Mac mini M4 used for local models. Apple's Mac mini (2024) tech specs (support.apple.com/en-gb/121555, fetched 28 Nov 2026) list maximum continuous power as 155 W, line voltage 100-240V AC, and a 1.8 m power lead. They do not list idle watts, generate watts, or a UPS size.

No `qa/bench-*` file on this desk is a watt-meter or clamp-meter log. Earlier wording that cited about 0.5 W in sleep, 10-15 W at idle, 60-80 W for a 7B or Llama 3 8B generation, 100 W+ at full load, a typical 200 W UPS limit, about 5 W for a USB-C hub, and 10-20 W for a dock, is not used. Those figures were not measured here. A claim that the GPU is "largely passive on M4" during inference is also not measured and is not used.

If you need a real draw figure, measure the wall lead with a watt meter at idle and while a named model is generating, and keep the log with the model, context, and runner. Until that file exists, treat power draw as not independently measured.

## What you can still plan for

The official 155 W figure is a maximum continuous power rating, not a measured generate reading. Stay inside that official rating; do not substitute a 60 W or 200 W number that is not in the extract.

Whether the machine should sleep at night is an operational choice, not a watt result. Other jobs on this desk sometimes need the language model unloaded; `ollama stop` or `keep_alive` set to `0` releases the model. This post does not state a fan-temperature threshold (such as 55°C) or a "microwatts with no USB load" sleep figure.

Apple lists 16 GB, 24 GB, and 32 GB M4 memory sizes. Those sizes were not measured as watt-meter rows. This post also does not claim that 16 GB is "plenty" for 7B-13B models as a power-draw result.

[Mac mini M4 16GB](/go/mac-mini-m4-16gb/)
[Ollama](/go/ollama/)
[Open WebUI](/go/open-webui/)
[Quiet Local AI Desk Checklist](/go/checklist/)
