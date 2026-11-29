---
title: "Local RAG Over Markdown Notes on a 16 GB Mac mini: SQLite-vec + Ollama Setup"
date: 2026-10-30T11:46:00+05:30
draft: false
slug: "local-rag-notes-mac-mini-setup"
categories: ["Local AI"]
tags: ["local-ai", "apple-silicon", "ollama", "rag", "mac-mini"]
description: "A Docker-free local RAG sketch for markdown notes on a 16 GB Mac mini M4, using Ollama, nomic-embed-text, and a file-backed vector store. Official Ollama listings and measured 4B/9B resident sizes are used; unofficial RAM budgets are not."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Local RAG over markdown notes on a 16 GB Mac mini: a Docker-free sketch

This post sketches a local retrieval setup for markdown notes on a 16 GB Mac mini M4, using [Ollama](/go/ollama/), `nomic-embed-text`, and a file-backed vector store, or [Open WebUI](/go/open-webui/) run natively. Earlier wording that a Dockerised vector database "eats 2 to 3 GB of Linux VM overhead" is not used: that figure was not measured here.

See [embedding models on a 16 GB Mac](/posts/embedding-models-on-16gb-mac/) for the official Ollama listings.

## Memory: measured chat models, official embedder listing, no unofficial memory budget

Apple lists the M4 Mac mini at 16 GB unified memory, configurable to 24 GB or 32 GB. The following resident sizes for the chat models come from this desk's bench files, not from a RAG run:

* `qwen3.5:4b` at 8K: 4.41 GB last resident in `qa/bench-20261102-long`; up to 5.5 GB (short) or 8.3 GB (long) in `qa/bench-20261127`.
* `qwen3.5:9b` at 8K: 8.11 GB last resident in `qa/bench-20261102-long`; 8.4-8.8 GB in `qa/bench-20261127`.

`nomic-embed-text` is listed on ollama.com/library/nomic-embed-text (28 Nov 2026) at 274 MB with a 2K context window. The Hugging Face card for `nomic-ai/nomic-embed-text-v1.5` documents 768-dimensional embeddings and an 8,192 sequence length for that card. Do not treat the Ollama 2K listing as 8,192, and do not treat 274 MB of disk as a measured resident size. A ~0.45 GB embedder, a <0.15 GB SQLite process, "macOS plus Tailscale ~3.5 GB", and a 4 GB safety buffer were not measured and are not used.

A Docker Desktop or OrbStack VM size is also not measured here. A file-backed index (for example sqlite-vec, or whatever vector store Open WebUI currently documents) avoids a second always-on database server, which is the practical reason to skip Docker on 16 GB, not a measured 2-3 GB saving.

## Pull the models

```zsh
ollama pull nomic-embed-text
ollama pull qwen3.5:9b
```

Confirm Ollama is listening on `127.0.0.1:11434` first. Chunk notes on heading boundaries if you want to keep tables and code blocks intact. Then embed with the official `/api/embed` shape from the Ollama library page:

```zsh
curl -fsS http://127.0.0.1:11434/api/embed -d '{
  "model": "nomic-embed-text",
  "input": ["Document title and heading, then the chunk text"],
  "keep_alive": "5m"
}'
```

If you use the Hugging Face 768-dimension card as your schema, confirm the running Ollama tag actually returns that width. This post does not print a measured `768` output.

Open WebUI's documentation (docs.openwebui.com, 28 Nov 2026) lists RAG among its essentials and supports Ollama as a provider. The exact Settings labels for an embedding engine were not in that extract, so use the current Open WebUI docs rather than an unverified click-path.

Keep the index on a fast disk if queries feel slow. That is ordinary storage advice, not a measured USB-versus-NVMe result. How many chunks a 16 GB or 24 GB machine can hold was not measured.

[Mac mini M4 16 GB](/go/mac-mini-m4-16gb/)
[Quiet Local AI Desk Checklist](/go/checklist/)
