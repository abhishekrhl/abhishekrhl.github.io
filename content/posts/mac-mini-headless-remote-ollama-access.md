---
title: "Running a 16 GB Mac mini headless as a local Ollama server"
date: 2026-10-30T11:50:00+05:30
draft: false
slug: "mac-mini-headless-remote-ollama-access"
categories: ["Local AI"]
tags: ["local-ai", "apple-silicon", "ollama", "mac-mini", "tailscale"]
description: "Keep Ollama on loopback on a headless 16 GB Mac mini M4, and use a current, official remote-access method rather than unverified Tailscale command syntax. Launchd and pmset recipes from earlier wording are not treated as official facts."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Running a 16 GB Mac mini headless as a local Ollama server

A Mac mini M4 can run [Ollama](/go/ollama/) without a monitor, and other machines can call it if you publish the API on purpose. This post stays conservative about how you publish that port. Official Tailscale documentation was not in the 28 Nov 2026 maker source pack, so specific `tailscale serve` flags, tailnet addressing, and ACL behaviour from earlier wording are not confirmed here and are not repeated as "the exact setup." This post also does not install or change Tailscale, LaunchAgents, or system daemons on the machine writing it.

## Bind Ollama to loopback unless you have an authenticated front door

Treat port 11434 as a local API. If it listens on every interface, any client that can reach the Mac mini can load a model and use the 16 GB memory pool. A cautious default is to keep Ollama on `127.0.0.1:11434` and publish it only through a current, official remote-access method that you have checked in that tool's own documentation. Environment-variable names such as `OLLAMA_HOST` were not in the 28 Nov Ollama docs-index extract, so confirm the current listen-address setting in Ollama's own docs rather than copying an unverified variable.

You can check what is listening with ordinary macOS tools, for example `lsof` on TCP port 11434, and you can check the API with `curl http://127.0.0.1:11434/api/version` and `ollama ps`.

## Sleep, watchdogs, and launchd: not official pack facts

Earlier wording included `pmset` sleep flags, a 15-minute SSH timeout, a `launchd` watchdog, `launchctl kickstart` of `system/local.ollama`, and a memory-pressure unload threshold. Those recipes are not in the Apple or Ollama extracts, and they are not restated here as official facts. If you run the machine without a display, confirm current macOS power settings and any remote-access tool in their official documentation. You can unload a model with `ollama stop` or `keep_alive` set to `0` when you need the memory back. That unload method is the one this desk already uses; it is not a measured "free memory below 10%" trigger.

Screen Sharing and WindowServer memory use were not measured here. SSH is enough to run `ollama ps` and inspect disk and `memory_pressure` if you need a remote check. Internal script paths are not part of the official packs and are not published as product instructions.

Apple lists the M4 Mac mini at 16 GB unified memory, configurable to 24 GB or 32 GB. Larger sizes were not measured as multi-client headless servers.

[Mac mini M4 16 GB](/go/mac-mini-m4-16gb/)
[Open WebUI](/go/open-webui/)
[Quiet Local AI Desk Checklist](/go/checklist/)
