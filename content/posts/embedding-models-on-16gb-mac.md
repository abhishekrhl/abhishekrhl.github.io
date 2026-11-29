---
title: "Embedding Models on a 16 GB Mac mini M4: nomic-embed-text vs bge-m3 vs mxbai-embed-large"
date: 2026-10-30T11:40:00+05:30
draft: false
slug: "embedding-models-on-16gb-mac"
categories: ["Guides"]
tags: ["local-ai", "apple-silicon", "ollama", "rag", "mac-mini"]
description: "Official Ollama listings fetched 28 Nov 2026: nomic-embed-text is 274 MB with a 2K context window, mxbai-embed-large is 670 MB with a 512 context window, and bge-m3 is 1.2 GB with an 8K context window. Resident RAM figures and a 14 GB swap claim were not measured."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Embedding Models on a 16 GB Mac mini M4: nomic-embed-text vs bge-m3 vs mxbai-embed-large

This post compares three embedding models that Ollama lists for local use on a 16 GB Mac mini M4, using the official Ollama library pages and Hugging Face model cards fetched on 28 Nov 2026. Earlier wording that a heavy embedding model plus `qwen3.5:9b` "pushes unified memory past 14 GB and forces SSD swap" is not used: that swap event and those combined footprints were not measured in `qa/bench-*`.

If you are still sizing a base machine, see the [16 GB Ollama RAM model matrix](/posts/ram-model-matrix-16gb-ollama/) and [context window vs RAM guide](/posts/context-window-vs-ram-16gb-desk/).

## What the official listings say

All three models can be pulled with `ollama pull <model>`. The Ollama library pages show an `api/embed` example against `http://localhost:11434/api/embed`. Disk size and context below are from those Ollama pages, not from a RAM meter.

| Model (`ollama pull`) | What Ollama lists (28 Nov 2026) | What the official model card adds | Resident RAM in `qa/bench-*` |
| :--- | :--- | :--- | :--- |
| `nomic-embed-text` | 274 MB; 2K context window; tag `137m-v1.5-fp16` is also listed at 274 MB / 2K | Hugging Face `nomic-ai/nomic-embed-text-v1.5` documents 768-dimensional embeddings and an 8,192 sequence length for that card. That 8,192 figure is not what the Ollama listing prints (it prints 2K). | Not measured |
| `mxbai-embed-large` | 670 MB; 512 context window; listed as 335m | Hugging Face `mixedbread-ai/mxbai-embed-large-v1` lists 0.3B params. A 1,024-dimension figure is not in the 28 Nov pack extract, so it is not stated here. The card does show examples that set a 512 dimension. | Not measured |
| `bge-m3` | 1.2 GB; 8K context window; listed as 567m | Hugging Face `BAAI/bge-m3` lists dimension 1024 and sequence length 8192, and describes multilingual dense, sparse, and ColBERT-style retrieval, including long documents up to 8192 tokens. | Not measured |

*Sources: ollama.com/library/nomic-embed-text, mxbai-embed-large, and bge-m3; Hugging Face cards for the same models; all fetched 28 Nov 2026.*

The earlier table's RAM figures (~0.45 GB, ~0.95 GB, and ~1.60 GB) and a 9B-plus-embedding "14 GB" total are not in those pages or in `qa/bench-*`. macOS "about 3.5 GB", background daemons "about 0.5 GB", and "2.5 to 3.5 GB reclaimable" were also not measured and are not used.

What this desk has measured is the chat model, not the embedder: `qwen3.5:9b` at 8K context was 8.11 GB resident in `qa/bench-20261102-long`, and 8.4-8.8 GB in `qa/bench-20261127`. Whether a given embedder can sit beside that 9B model without swap is not recorded in those files. A cautious pattern is still reasonable: index in a batch after unloading the chat model, then unload the embedder before interactive chat, but treat that as operational advice, not a measured memory budget.

## Unload, then embed, if you want them not to overlap

```zsh
curl -fsS http://127.0.0.1:11434/api/generate -d '{"model":"qwen3.5:9b","keep_alive":0}'

curl -fsS http://127.0.0.1:11434/api/embed -d '{
  "model": "nomic-embed-text",
  "input": ["First markdown chunk...", "Second markdown chunk..."],
  "keep_alive": "5m"
}'
```

## Choosing among the three, inside the official facts

* `nomic-embed-text` is the smallest on the Ollama listing (274 MB, 2K context as listed there). If you need the 8,192 sequence length described on the Hugging Face card, confirm what the running Ollama tag actually accepts; do not assume the Ollama 2K listing is 8,192.
* `mxbai-embed-large` is listed at 670 MB with a 512-token context, so longer notes need chunking. This post does not claim a 1,024-dimension width for it.
* `bge-m3` is the largest on the Ollama listing (1.2 GB) and, on its model card, is the one documented for multilingual retrieval and 8192-token inputs at 1024 dimensions. It is the one most worth unloading the 9B chat model for, but that is a size comparison, not a measured swap result.

Apple lists 16 GB, 24 GB, and 32 GB M4 memory sizes. 24 GB and 32 GB were not measured with these embedders.

[Mac mini M4 16 GB](/go/mac-mini-m4-16gb/)
[Quiet Local AI Desk Checklist](/go/checklist/)
