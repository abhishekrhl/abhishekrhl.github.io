---
title: "Power headroom for a Mac mini M4 desk: what Apple actually lists"
date: 2026-11-28T21:38:26+05:30
draft: false
slug: "power-adapter-headroom-for-mac-mini-desk"
categories: ["Local AI"]
tags: ["power", "adapter", "headroom", "mac", "mini", "desk", "buying-guide", "travel"]
description: "Apple's Mac mini (2024) tech specs list maximum continuous power of 155 W and a 1.8 m power lead. A 60 W Apple adapter is not in that extract. Watt-meter figures and shutdown-under-load stories were not measured here."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Power headroom for a Mac mini M4 desk: what Apple actually lists

This post is about power headroom for a 16 GB Mac mini M4 used as a local-model desk. It stays inside Apple's Mac mini (2024) tech specs (support.apple.com/en-gb/121555, fetched 28 Nov 2026) and does not state adapter wattages or watt-meter results.

The official extract lists:

* Line voltage 100-240V AC, 50 Hz to 60 Hz, single phase
* Maximum continuous power: 155 W
* In the box: a power lead (1.8 m)

It does not list a "60W USB-C Apple adapter" as the M4 Mac mini's power supply. Earlier wording that "Apple states that the Mac mini M4 is powered by a 60W USB-C adapter," that the standard 60W adapter cannot sustain peak AI draw, and that the system throttles or shuts down for that reason, is not in the extract and is not used here. Current Apple store pages as of 28 Nov 2026 describe newer Mac mini chips; those pages are not used as M4 facts.

## What was not measured

No `qa/bench-*` file on this desk records a watt-meter or clamp-meter reading. Idle figures of 15-20 W, a 45-50 W reading for `llama3:8b`, and any "approaches or exceeds 60 W" risk line were not measured and are not used. A first-person test in which a surge strip, a load spike, or a fan spin indicated that "the adapter was struggling" is also not in the bench files. This post does not claim that large models throttle or shut the machine down, or that a shutdown would corrupt model files or damage the logic board. The Mac mini uses unified memory, not a separate 8 GB of "VRAM."

If you want a real draw figure, measure it yourself with a watt meter on the wall lead, at idle and while a named model is generating. Until that measurement exists in a bench file, treat power draw as not independently measured.

## Surge protection and UPS, without unofficial test results

A surge-only strip is not a battery backup. A UPS can ride through a short mains drop. Whether you need one depends on how reliable your mains are and how unhappy you are to lose a session, not on an official 60 W adapter limit that is not in the Apple extract. This post does not quote UPS or hub wattages that were not checked in a current official maker page in the 28 Nov pack, and it does not state a £1,200 machine price.

If you power the Mac mini through a dock or hub, read that dock's current official power-delivery figures and whether the Mac mini's own lead is still the machine's power source (the M4 extract lists a power lead in the box). Do not assume a shared "100W hub" figure, or a 60W reserved port, without the dock maker's current page.

Apple lists 16 GB, 24 GB, and 32 GB M4 memory sizes. Those sizes do not change the 155 W maximum continuous power figure in the extract.

[Mac mini M4 16GB](/go/mac-mini-m4-16gb/)
[Quiet Local AI Desk Checklist](/go/checklist/)
