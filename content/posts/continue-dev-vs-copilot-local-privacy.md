---
title: "Continue.dev vs GitHub Copilot: privacy and pricing, from official pages"
date: 2026-11-28T21:38:25+05:30
draft: false
slug: "continue-dev-vs-copilot-local-privacy"
categories: ["Guides"]
tags: ["continue", "dev", "copilot", "local", "privacy", "guides"]
description: "GitHub's 28 Nov 2026 Copilot pages list Free, Pro ($10 USD/user/month), Pro+ ($39), and Max ($100) plans, and say Individual plans may use prompts and suggestions for training unless you opt out. A local Ollama plus Continue.dev setup is the alternative this post compares, without unofficial sterling prices or unmeasured tok/s figures."
affiliate: true
---

> **Affiliate disclosure:** Product links on this page are affiliate links (marked *Ad*). As an Amazon Associate I earn from qualifying purchases, at no extra cost to you. See [Disclosure](/disclosure/).

# Continue.dev vs GitHub Copilot: privacy and pricing, from official pages

A local Continue.dev plus Ollama setup on a 16 GB Mac mini M4 keeps inference on the machine you control. GitHub Copilot is a cloud coding assistant with published plans and a published account of how GitHub uses Copilot data. This post stays inside those official pages (fetched 28 Nov 2026) and does not state sterling prices, electricity costs, break-even months, or token-per-second figures for an M2 or M3 chip.

## Privacy: what GitHub's own pages say

The GitHub Copilot product page (github.com/features/copilot, S15) answers "What personal data does GitHub Copilot process?" by saying that Copilot processes personal data based on how it is accessed (GitHub.com, mobile, IDE extensions, CLI, and similar), and that the types of data may include prompts and related usage. For the exact list, use that page and the GitHub Privacy Statement.

On training, the same page distinguishes Individual plans from Business and Enterprise:

* For Individual (Free, Pro, and Pro+) subscribers, GitHub may use Copilot interaction data, including prompts (inputs), suggestions (outputs), and code snippets generated during Copilot sessions, to train and improve AI models. Individual subscribers can opt out at https://github.com/settings/copilot/features. Opting out does not affect access to Copilot features.
* For Business and Enterprise subscribers, the same FAQ describes operational uses (delivering and maintaining the service, troubleshooting, billing, legal obligations, abuse detection, and aggregated reports) and points to GitHub's Data Protection Agreement and Copilot Trust Center. That extract does not describe the Individual-plan training use for Business and Enterprise. This post does not add a stronger "never trains" claim than that.

The older wording that "Microsoft states this data is used only for model training" is not what the 28 Nov page says, and is not used here. A local Ollama model, used through Continue.dev without sending the prompt to GitHub, does not depend on those cloud training settings. That is the practical privacy contrast. This post does not claim that every tool on the machine has no network traffic, and it does not state an `askai` application-support path as the place your prompts live. Ollama's model files are managed by Ollama; use Ollama's own documentation for store locations.

## Pricing: official USD figures, no unofficial sterling totals

GitHub's Copilot pricing on 28 Nov 2026, from the same product page, lists these individual plans in USD per user per month:

| Plan | Official price (USD, 28 Nov 2026) | What the page lists in the same block |
| :--- | :--- | :--- |
| Free | $0 | 2,000 completions per month, listed entry-level models, community support |
| Pro | $10 per user / month | Unlimited code completion and next-edit suggestions, model selection, $15 monthly total credits |
| Pro+ | $39 per user / month | Premium models, audit logs, $70 monthly total credits |
| Max | $100 per user / month | Higher included usage than Pro+, $200 monthly total credits |

The page also says verified students have access to the GitHub Copilot Student plan. It does not list a $5/month student price in the extract, so that figure is not used here. GitHub AI Credits are described as 1 credit = $0.01 USD, with a monthly allowance and the option to set a further dollar budget.

Mac mini hardware prices, a £120/year conversion, a £360 three-year total, a £30/year electricity figure, and a 12-18 month break-even were not measured and are not official maker prices in the pack. They are not used here. Prices change, so check the live GitHub plans page.

Apple lists the M4 Mac mini at 16 GB unified memory, configurable to 24 GB or 32 GB. That is the hardware fact; it is not a price.

## Quality and tooling, without unmeasured speeds

Local models on 16 GB are smaller than typical cloud models. This desk's measured `qwen3.5:4b` and `qwen3.5:9b` generation rates on a 16 GB M4 are in the low-to-mid 20s tok/s in `qa/bench-20261102-long` and the mid-20s in `qa/bench-20261127`. Figures of 15-40 tok/s on an M2 or M3 chip were not measured here and are not used. A 70B full-precision model was not measured; do not assume it fits in 16 GB. This post also does not state an 8B-24B "restriction" as a hard official limit.

Continue's current configuration file, per the 28 Nov Continue docs, is `~/.continue/config.yaml`. `config.json` is deprecated. Point the official YAML at a local Ollama model rather than an unofficial `ollama://` URI. Continue is an open-source VS Code and JetBrains extension (docs.continue.dev). It is not GitHub Copilot's own extension, and it is not accurate to say it is "the same IDE extension as the cloud version" with only the backend swapped.

## Verdict

Choose GitHub Copilot if you want the hosted product, the published USD plans above, and GitHub's published data-use terms, including the Individual-plan training default and opt-out. Choose a local Continue.dev plus Ollama setup if you want inference to stay on the Mac mini you control, and you are willing to use smaller local models at the speeds actually measured on this 16 GB M4. Read GitHub's current plans and privacy pages, and Continue's current config.yaml reference, before you decide. Those pages can change after 28 Nov 2026.

[Get the Mac Mini M4 16GB](/go/mac-mini-m4-16gb/)
[Get the Ollama Server](/go/ollama/)
