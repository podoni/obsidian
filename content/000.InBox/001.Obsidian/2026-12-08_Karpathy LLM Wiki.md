---
title: "Karpathy LLM Wiki"
source: "https://community.obsidian.md/plugins/karpathywiki"
author:
published:
created: 2026-12-08
description: "Karpathy's LLM Wiki implementation plugin for Obsidian - turns notes and PDFs into a linked, LLM-powered knowledge base with entity pages, concept pages, graph-powered Q&A, and local-first privacy."
tags:
  - "clippings"
  - "obsidian"
publish: false
---
Karpathy's LLM Wiki implementation plugin for Obsidian - turns notes and PDFs into a linked, LLM-powered knowledge base with entity pages, concept pages, graph-powered Q&A, and local-first privacy.

[Add to Obsidian](obsidian://show-plugin?id=karpathywiki)

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/67ff2fbe207f6722ab35cd9a136a0afd_MD5.jpg|https://community.obsidian.md/_next/image?url=%2Fapi%2Fimages%2F17677&w=1920&q=75]] ![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/675d12cca9ad13857dd932ce40677af6_MD5.jpg|https://community.obsidian.md/_next/image?url=%2Fapi%2Fimages%2F7969&w=1920&q=75]] ![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/9847b8ef48a171df7c14cb58345a2fac_MD5.jpg|https://community.obsidian.md/_next/image?url=%2Fapi%2Fimages%2F16778&w=1920&q=75]]

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/721b6b624b99bbcc19f6ef2f638a21c2_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/llm_wiki_banner.webp]]

## 🧠 Karpathy LLM Wiki Plugin for Obsidian

An Obsidian plugin that turns your notes and documents into a connected, queryable knowledge base — the [Karpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) idea, built into the editor where you already write.

**Zero-embedding graph retrieval • Native PDF, image & Office ingest • 15+ LLM providers • 14 languages • Local-first & No backend**

English | [简体中文](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_CN.md) | [繁體中文](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_ZH-Hant.md) | [日本語](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_JA.md) | [한국어](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_KO.md) | [Deutsch](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_DE.md) | [Français](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_FR.md) | [Español](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_ES.md) | [Português](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_PT.md) | [Italiano](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_IT.md) | [Русский](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_RU.md) | [Nederlands](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_NL.md) | [Polski](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_PL.md) | [ไทย](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_TH.md)

[Official Site](https://llmwiki.greenerai.top/) | [Obsidian Marketplace](https://community.obsidian.md/plugins/karpathywiki) | [Blog](https://llmwiki.greenerai.top/blog/) | [Discussions](https://github.com/GD4AI/obsidian-llm-wiki/discussions)

🤔 [Why this plugin?](#-why-this-plugin) | 🚀 [Quick Start](#-quick-start) | ✨ [Features](#-features) | 🌐 [Ecosystem](#-ecosystem) | 🔍 [How retrieval works](#-how-retrieval-works) | 🤖 [Models](#-models) | ❓ [FAQ](#-faq) | 🔒 [Privacy](#-privacy)

---

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/4cbd98ab40c882ac84a78319ec6d9fe1_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-01-before-after.webp]]  
***Left:** your untouched original note. **Right:** the interlinked wiki page generated from it — properties, aliases, description, and related concepts.*

## 🤔 Why this plugin?

You write notes. They sit in folders. Finding what relates to what means remembering threads you forgot months ago.

Other open-source reimplementations of Karpathy's LLM Wiki idea exist — but none ships as a one-click Obsidian plugin. Most are CLI tools, Claude Code skills, or separate desktop apps; this one runs inside Obsidian — Graph View, ribbons, and command palette included.

### Three things we chose on purpose, not by accident

- 🪟 **Obsidian is the runtime.** No terminal, no separate app, no Docker, no Python. Install from Community Plugins, click Ingest, and the wiki lives in your vault from the first second. Obsidian's native Graph View renders your `[[wiki-link]]` graph — built in, zero extra bundle size.
- 🧭 **Clean and self-contained.** Zero dependencies: no embedding model, no vector database, no pip package. One plugin reads your notes, talks to an LLM, and writes pages into your vault.
- 🔌 **Any model you already pay for.** Anthropic, Bedrock, OpenAI, ChatGPT Plan (Codex OAuth), Gemini, DeepSeek, Qwen, Grok, Kimi, GLM, MiniMax, Step, Hunyuan, MiMo, Gemma, Ollama, LM Studio, OpenRouter, Anthropic-compatible, custom endpoint — fifteen-plus providers, none of them required to have an embedding endpoint.

### Your original notes are never touched

The plugin treats your existing folders as strictly **read-only**. Everything it creates lives inside a dedicated `wiki/` folder — trivial to inspect, query with Dataview, or separate in `git diff`:

```
your-vault/
├── notes/                       # 🔒 Strictly read-only — never modified or rewritten
│   ├── machine-learning.md
│   └── attention-paper.pdf
└── wiki/                        # ✨ Generated & maintained by the plugin
    ├── index.md                 # Auto-maintained directory of pages and aliases
    ├── sources/                 # Source summaries + grounded verbatim quotes
    ├── entities/                # People, organizations, products, events
    └── concepts/                # Theories, methods & terms linked via [[wiki-links]]
```

### Who it is for

- **You want a 5-minute setup.** Install from Community Plugins → pick a provider → ingest one note. Wiki pages appear in `wiki/` within seconds, with no CLI, no Python, and no vector database to stand up first.
- **You want answers from your own notes**, with every answer citing the pages it came from. Ollama or LM Studio keep the whole call on your machine.
- **You write in or read from any of 14 languages.** Interface and wiki output are independent: a Chinese wiki behind an English interface is a supported setup.
- **You want one-click maintenance.** Lint health scan and Smart fix all keep duplicates, dead links, and orphans in check without hand-curating.

*Not for you if* you want a general-purpose ChatGPT replacement, RAG over external corpora such as Confluence or arXiv, or a hosted service with team collaboration. Answers come from your vault, ingest covers your vault plus standalone files, and there is no backend to share.

📊 **How we compare with CLI and desktop LLM Wiki implementations**

|  | Karpathy LLM Wiki (this plugin) | nashsu / llm\_wiki | SamurAIGPT / llm-wiki-agent | atomicstrata / llm-wiki-compiler |
| --- | --- | --- | --- | --- |
| **Delivery** | ✅ One-click Obsidian plugin | 🟡 Tauri desktop app | 🟡 Claude Code / Codex / OpenCode / Gemini CLI skill | 🟡 TypeScript CLI pipeline |
| **Dependencies** | ✅ None — plugin only | 🟡 Python runtime + sqlite | 🟡 Claude Code / Codex / OpenCode runtime | ❌ Embedding model + vector DB (per their docs) |
| **i18n (UI + wiki output)** | ✅ 14 languages | 🟡 EN / 中文 | ❌ EN only | ❌ EN only |
| **LLM providers** | ✅ 15+ (Anthropic, OpenAI, Bedrock, Gemini, DeepSeek, Qwen, Grok, Kimi, GLM, MiniMax, Step, Hunyuan, MiMo, Gemma, Codex OAuth, Ollama, LM Studio, OpenRouter, Anthropic-Compatible, …) | 🟡 OpenAI-compatible | 🟡 Subscription via Claude Code / Codex | 🟡 OpenAI-compatible |
| **Retrieval & query pipeline** | ✅ PPR + Monte Carlo over `[[wiki-link]]` graph | 🟡 2-hop decay (4-signal heuristic) | 🟡 Louvain community detection | 🟡 BM25 + semantic over chunks |
| **Graph visualization** | ✅ Obsidian's native Graph View (built in, zero extra size) | 🟡 Custom sigma.js + graphology in desktop app | 🟡 vis.js graph.html (separate file) | ❌ Read-only browser viewer |
| **Ingest formats** | ✅ Markdown + PDF + images + Office (DOCX/PPTX/XLSX) — one switch flips between native PDF (Anthropic / OpenAI / Bedrock / Gemini) and the built-in MinerU multi-format backend | 🟡 Markdown + PDF | 🟡 Markdown / code files only | 🟡 Markdown only |

---

## 🚀 Quick Start

**Requirements:** Obsidian 1.11.4 or newer, desktop or mobile. Nothing else — no Node, no Python, no container. Your own API key, or a local model with no key at all; credentials live in Obsidian SecretStorage, which is why 1.11.4 is the floor.

1. **Install.** Obsidian → Settings → Community plugins → Browse → search **"Karpathy LLM Wiki"** → Install → Enable. Or visit the [Community Plugin page](https://community.obsidian.md/plugins/karpathywiki) and click **Add to Obsidian**.

	![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/390ad7aef1fae28bbcb35c6c3cc4e526_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-02-install.webp]]
2. **Configure a provider.** Open Settings → Karpathy LLM Wiki → pick a provider (OpenAI, Anthropic, Ollama, ChatGPT Plan (Codex OAuth), etc.) → enter API key (not needed for local) → click **Test Connection** → **Save Settings**.
3. **Ingest one note.** Two ways:
	- ⌨️ **Keyboard:** `Cmd+P` / `Ctrl+P` → **"Ingest single source"** → pick any Markdown or PDF file.
	- 🖱️ **Toolbar icon:** Click the sticker icon in Obsidian's left ribbon to instantly ingest the currently-open note — no menu hunting.

	Your first wiki pages appear in `wiki/sources/`, `wiki/entities/`, and `wiki/concepts/` within seconds.
4. **Query your wiki.** Two ways:
	- ⌨️ **Keyboard:** `Cmd+P` / `Ctrl+P` → **"Query wiki"**.
	- 🖱️ **Toolbar icon:** Click the message-circle icon in Obsidian's left ribbon.

	A right-docked side panel opens (Copilot-style) where you can chat with your wiki. Answers carry `[[wiki-links]]` back into your knowledge graph.

	![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/8960c628b8029bf96f86f108785fa6af_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-07-query-citations.webp]]

That's it. Both **Ingest** and **Query wiki** are pinned to the left ribbon for one-click access anytime. (`Cmd` on macOS, `Ctrl` on Windows/Linux.)

### Core commands

| Command | What it does |
| --- | --- |
| 📥 **Ingest single source** | `Cmd+P` / `Ctrl+P` → "Ingest single source" — pick a Markdown or PDF file, get entity/concept/wiki pages. Also: 🖱️ ribbon sticker icon on the active note. |
| 📂 **Ingest from folder** | `Cmd+P` / `Ctrl+P` → "Ingest from folder" — batch-ingest every note in a folder, skipping the ones already ingested. |
| 📑 **Ingest multiple files** | `Cmd+P` / `Ctrl+P` → "Ingest multiple files" — pick a subset via a two-pane file tree (with live queue + per-file cancel). |
| 🔍 **Query wiki** | `Cmd+P` / `Ctrl+P` → "Query wiki" — chat with your wiki in a right-docked side panel; answers carry `[[wiki-links]]`. Also: 🖱️ ribbon message-circle icon. |
| 🛠️ **Lint wiki** | `Cmd+P` / `Ctrl+P` → "Lint wiki" — full health scan: duplicates, dead links, empty pages, orphans, missing aliases, contradictions. |
| ⚡ **Smart fix all** | Inside Lint Modal — one-click causal-order repair with per-phase report. |
| 📋 **Regenerate index** | `Cmd+P` / `Ctrl+P` → "Regenerate index" — rebuild `wiki/index.md` with current pages and aliases. |
| 🕸️ **Render the configured LLM Wiki graph** | `Cmd+P` / `Ctrl+P` → "Render the configured LLM Wiki graph" — opens Obsidian's own graph view filtered to your wiki folder, one colour group per configured tag. Also: 🖱️ ribbon book-open icon. |
| ⏹ **Cancel** | `Cmd+P` / `Ctrl+P` → "Cancel current ingestion" or click the status bar — stops cleanly at the next batch boundary. |
| 📊 **Ingestion history** | `Cmd+P` / `Ctrl+P` → "View operation history" — searchable UI for past ingestions, lint reports, and maintenance runs. |

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/15ad4e057c36dbb779374a5eb2bb8afb_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-03-commands.webp]]

| Before | After |
| --- | --- |
| `notes/machine-learning.md` (a flat file) | `wiki/concepts/supervised-learning.md` with `[[bidirectional links]]`, aliases, source attribution, and an entry in `wiki/index.md` |

📖 Walkthroughs in [GitHub Discussions → Guides](https://github.com/GD4AI/obsidian-llm-wiki/discussions/categories/guides). Found it useful? [Star the repo](https://github.com/GD4AI/obsidian-llm-wiki) to follow releases.

---

## ✨ Features

### 📚 Knowledge quality

- 🔍 **Entity & concept extraction** — LLM extracts entities (people, orgs, products, events) and concepts (theories, methods, terms) into standalone pages. Granularity is configurable (Minimal → Fine, plus Custom) so you trade cost vs. depth.
- 🏷️ **Mandatory aliases** — every page ships with at least one alias (translation, abbreviation, variant) so cross-language duplicate detection works.
- 🔄 **Tiered duplicate detection** — Tier 1 (direct name match: cross-language, abbreviation, high-similarity titles) is always verified; Tier 2 (shared links, medium similarity) fills remaining token budget.
- 🧩 **Smart merge & contradiction state** — duplicates merge while preserving aliases; contradictions are flagged with source attribution; `reviewed: true` pages are protected from overwrite.
- 🎨 **One tag vocabulary, yours** — the tags a page may carry come from your notes' nested tags, the tags already on wiki pages, and the Custom (user-defined) list in Settings → Wiki Configuration → Tag Vocabulary Configuration. Prompt, write gate, lint, and retag all read that one list, so what the model is offered is what lands on disk; a value outside it is dropped, never written. Small models still drift (about one run in ten returns the model's own taxonomy) — the gate catches it and Lint reports the page. Design anchor: [Issue #328](https://github.com/GD4AI/obsidian-llm-wiki/issues/328).

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/1b943eeb11ae797d455adf5be30a6e53_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-04-entity-page.webp]]

### 📄 Document / PDF / Image ingest

Six on-ramps, switchable per ingest:

| On-ramp | Formats | How it works |
| --- | --- | --- |
| **1\. 🧾 Built-in MinerU backend** | PDF, images (PNG/JPG/WebP/GIF/BMP), Office (DOC/DOCX/PPT/PPTX/XLS/XLSX) | Settings → Wiki Configuration → Markdown conversion backend → **MinerU online API**. Powered by [MinerU's Precise parser](https://mineru.net/apiManage/docs). Ideal for scanned papers and Office files where layout matters. |
| **2\. ☁️ Cloud providers with native PDF** | PDF | Anthropic, OpenAI, Google Gemini, and AWS Bedrock (Anthropic + OpenAI variants) read PDFs as file parts out of the box. No setup beyond provider selection. |
| **3\. 🖥️ Local OCR on Apple Silicon** | PDF | [oMLX](https://github.com/jundot/omlx) bundles Microsoft Markitdown + local vision OCR ([Baidu Unlimited-OCR](https://huggingface.co/baidu/Unlimited-OCR)). Point the plugin at oMLX as a Custom OpenAI-Compatible provider with **Force PDF support** enabled. The PDF never leaves your machine. |
| **4\. 🛠️ Third-party extractor (MinerU online UI)** | PDF, Office, images | Use the [MinerU Extractor online service](https://mineru.net/OpenSourceTools/Extractor) for a quick manual UI without wiring up an API token. Drop the downloaded `.md` into your vault and ingest as a regular Markdown note. |
| **5\. 🔌 Force PDF support** | PDF | For any other OpenAI/Anthropic-compatible endpoint that accepts file parts (Settings → LLM Configuration → Advanced LLM parameters). Failures surface as a localized Notice. |
| **6\. 🖼️ Embedded Markdown images** | Local `![[image.png]]` & `![alt](image.png)` inside `.md` | Turn on **Analyze embedded images during Markdown ingestion** under Show advanced settings. Each local image is analyzed alongside its nearest Markdown paragraphs. |

🔧 **Plumbing, bounded cache, token limits & Office format caveats**
- **MinerU caps & token lifecycle** — Token lives in SecretStorage and expires after about 90 days (a `401` notice names the renewal page). Caps are 200 MB / 200 pages per PDF and 256 MB / 10,000 files per archive.
- **Embedded image caps & audit trail** — Sent in 20 MiB visual-evidence packages, capped at 10 MiB per image; remote URLs are never downloaded. Optionally enable **Save embedded image visual evidence to source page** to add a collapsible audit section to the generated source page.
- **🗄️ Bounded cache** — `.obsidian/plugins/karpathywiki/pdf-cache/` stores converted Markdown keyed by content hash + model + converter version; 100 MB total / 1,000 entries / 10 MB single-entry caps with LRU-by-mtime eviction.
- **📝 Optional vault sidecar** — Settings → Wiki Configuration → Wiki Folder → **Write converted Markdown to Vault** writes `<basename>.pdf.md` next to the source PDF (off by default — cache-only is the default).
- **🛡️ Verbatim transcriber prompt** — OCR-style conversion with `[illegible]` / `[figure: ...]` anti-hallucination markers; markdown-fence-wrapping from small local models is auto-cleaned before cache write.
- **🔁 Source-page verbatim quotes** — Every generated `sources/<slug>.md` page carries a *Mentions in Source* section built from the same verbatim quotes the extraction captured per entity/concept, so the underlying document has a grounded trail back to its source text.
- **Caveat for Office formats** — Obsidian does not natively render `.docx` / `.xlsx` / `.pptx` ([file-formats](https://obsidian.md/help/file-formats)), so the practical workflow is: MinerU converts to `.md`, the plugin ingests that `.md` into wiki pages, and the original Office file is kept for reference. Use a community plugin like Pandoc Plugin / Docxer / Md Importer / Office Reader if you need inline Office previews.

📖 Full setup walkthroughs for all paths (cloud providers, oMLX hardware tiers, MinerU installation, cache housekeeping) → **[docs/PDF-OCR-GUIDE.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/PDF-OCR-GUIDE.md)**

### 💬 Query & maintenance

**Retrieval and answers**

- 🧭 **5-stage PPR cascade** — Personalized PageRank over `[[wiki-link]]` gives graph-aware multi-hop context (see [How retrieval works](#-how-retrieval-works)).
- 🔤 **Body-aware lexical scoring** — the fast path scores title, aliases, summary, and body text with BM25F, so the longest text on a page reaches the scorer. It is the single largest recall improvement the project has made.
- 🧩 **Related-page shaping** — one hub page can no longer drag every other page toward it. Related lists are recomputed on every write from the names that survived, ranked, and capped.
- 📏 **16,000-token answer budget** — the pipeline states explicitly when the budget runs out instead of stopping silently. Context is fitted to a page budget before assembly, so 20 pages enter the prompt by plan rather than by luck.
- 🔖 **Academic-style citations** — every claim footnotes the wiki pages it came from. The composer grows with your content, and clear history clears the record.
- 🪟 **Right-docked side panel** — Query Wiki opens in a Copilot-style right sidebar leaf instead of a centered modal.
- 🕸️ **Tag-coloured graph view** — one command opens Obsidian's own graph view filtered to your wiki folder, with a colour group per configured tag. Every tag gets a distinct hue, so the legend stays readable past ten tags, and a colour you set by hand is never repainted. `index.md` and `log.md` are excluded because node size is link count: an index that links every page turns the graph into a star where nothing is worth looking at.

**Maintenance and repair**

- 🔍 **Lint health scan** — a single command catches duplicates, dead links, empty pages, orphans, missing aliases, and contradictions. It also lists hub pages whose neighbourhood has crystallized — a hub standing in for connections that content can no longer make.
- ⚡ **Smart fix all** — one-click causal-order repair: fill aliases → merge duplicates → fix dead links → link orphans → expand empty pages, with a per-phase report.
- 📊 **Operation history panel** — searchable, filterable UI for past ingestions, lint reports, and maintenance runs.

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/b46a0fee458de46b0165986de077b7b0_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-08-lint-report.webp]]

⚙️ **Gates that run before a call is paid for & settings that shape a run**

**Pre-call gates & fallback controls**

- 🛡️ **Pre-ingest gate** — empty, whitespace, or frontmatter-only notes are rejected before any LLM call; content-hash dedup catches identical files across paths.
- 🚦 **Ingest candidate gate** — opt-in (`skipMentionOnlyCandidates`, off by default). A candidate named only inside parentheses, an enumeration, or a short list item is pruned before it costs a generation and a dedup call. Applies only to languages with a measured profile; cross-language notes are never gated silently.
- 🚧 **Fix Dead Links leave-it outcome** — Settings → Show advanced settings → **Create stub pages for unresolvable links** (on by default). Turn it off and a dead link stays visible in every lint report until a real source defines it, instead of becoming an empty placeholder page.
- 🔁 **Legacy query scorer switch** — Settings → Show advanced settings → **Legacy query scorer** runs the previous hand-tuned linear ranking instead of the default BM25F scorer.

**Eight settings that shape a run**

Most of what the plugin does is decided for you. These eight settings change that, and each one is the answer to a failure someone hit:

| Setting | Where | What it changes |
| --- | --- | --- |
| **Stream ingest calls** | Show advanced settings | `auto` streams on mobile; `always` and `never` force the choice. Streaming keeps a long ingest under a provider's idle timeout. |
| **Thinking level** | Advanced LLM parameters | `default` / `low` / `medium` / `high`. The AI SDK translates the level per provider, so no hand-written provider field is involved. |
| **Max output tokens per call** | Advanced LLM parameters | Works in both directions: raise it when a reasoning model spends the budget before writing, lower it to cap cost. Empty asks the model for its own ceiling. |
| **Model context window** | Advanced LLM parameters | The ceiling can no longer exceed the window, so a small local model is never sent a number it cannot accept. |
| **LLM Concurrency** | LLM Configuration | 1–20 parallel calls. Higher finishes a large ingest sooner; lower keeps a local model inside its memory. |
| **Extraction Focus and Content Requirements** | Show advanced settings | Free text written into `schema/config.md`. Shapes what the model extracts without editing the schema by hand. |
| **Per-step output mode and thinking** | Advanced LLM parameters | Override text mode or thinking level for one step — extraction, merge, query — without changing the others. |
| **Excluded files** | Obsidian's own list | Folder ingest, the file watcher, and the automatic path all honour the exclusions you set in Obsidian. |

### 🦙 Local-first

- 🖥️ **Ollama, LM Studio, OpenRouter, custom endpoint** — out of the box. Local models work well for query (smaller context windows); ingest on a 2,000-page vault usually benefits from a long-context cloud model.
- 📄 **Fully local PDF OCR on Apple Silicon** — see [Document / PDF / Image ingest](#-document--pdf--image-ingest) above.
- 🔐 **ChatGPT Plan (Codex OAuth)** — desktop loopback or mobile device-code; credentials live only in Obsidian SecretStorage.

### 🌐 Language

- 🌍 **14 UI languages** — English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français, Español, Português, Italiano, Русский, Nederlands, Polski, ไทย. UI and wiki-output language are independent — your wiki can be Chinese while the interface is English.
- 📚 **14 wiki-output languages** — same set; pick in Settings → Wiki Configuration, plus a Custom input option for ad-hoc prompts.
- **All UI strings translated per locale** — every label, modal, and notice. Adding another language is contributor-driven (PR #159 pattern).

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/7bfa53739bda8121b7544dbddd523ea6_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-06-language-settings.webp]]

### 📝 Frontmatter keys the plugin reads

These keys on your own notes change what ingest does. All are optional, and a note without them behaves exactly as it always has.

| Key | Shape | What the plugin does with it |
| --- | --- | --- |
| `aliases` | list | Other titles the note answers to. Carried onto the `sources/` page written for the note, and counted when deciding whether the note's own subject already has a page. |
| `tags` | list | Proposed as `domains:` on the page written for the note's own subject. |
| `language` | string | The note's language. When it differs from your wiki output language, the plugin skips the check that drops names a text only mentions, because those names are translations. |
| `sourceLemma` | `false` | Stops the page ingest would otherwise create for the note's own filename. |

**Why `sourceLemma: false` exists.** Ingest writes a page for a note's own topic, because extraction records what a text mentions, not what it is about. That is right for `Klotho.md`, and wrong for `2026-06-01 meeting.md` or a clipped article: the filename names a container, nothing will ever link to it, and the page is one you did not ask for. Add the key to those notes. Every note without it is unchanged.

---

## 🌐 Ecosystem

The plugin composes with the rest of your Obsidian stack — each tool below plugs into the `[[wiki-link]]` graph without code changes.

- 📄 **[MinerU multi-format backend](https://mineru.net/apiManage/docs)** — what used to be a separate CLI/UI step is a built-in plugin switch; see [Document / PDF / Image ingest](#-document--pdf--image-ingest). The [MinerU online service](https://mineru.net/OpenSourceTools/Extractor) and [self-hosted MinerU](https://github.com/opendatalab/mineru) are also supported.
- 🕸️ **Obsidian Graph View** — open the native graph on any wiki page; every `[[wiki-link]]` becomes a node, every back-link an edge. Built in, zero extra bundle size. The **Render the configured LLM Wiki graph** command opens the same view already filtered to your wiki folder and coloured by tag.

	![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/15cf8c7f38cdfc047de2a7e005f8e046_MD5.webp|https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-05-graph-view.webp]]
- ✂️ **[Obsidian Web Clipper](https://obsidian.md/clipper)** — official browser extension. Save web pages (articles, blog posts, Reddit threads, Hacker News, research papers, YouTube transcripts) into any folder of your vault, then run **Ingest from folder** to batch-extract entities and concepts.
- 📊 **[Dataview](https://github.com/blacksmithgu/obsidian-dataview)** — query the wiki like a database with DQL (`LIST FROM "wiki/entities" WHERE contains(tags, "person")`) or JS API. The plugin writes standard frontmatter (`tags:`, `type:`, `aliases:`) on every page.
- 🌿 **Git** — version your vault with any Git client. Because the plugin never rewrites your source files and only writes under `wiki/`, `git diff` cleanly separates your edits from LLM-generated content.
- 🎞️ **[Marp Slides](https://github.com/samuele-cozzi/obsidian-marp-slides)** — turn any wiki page into slide decks via Marp frontmatter (`marp: true`).
- 🖼️ **Canvas** — drag wiki cards onto Obsidian's native infinite canvas to assemble study guides, mind maps, or research overviews from `[[wiki-links]]`.

---

## 🔍 How retrieval works

Most "AI search" plugins fragment your notes into chunks and embed them in a vector DB. We don't. [Karpathy's argument against RAG](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) is that chunking breaks the LLM's ability to reason across your whole knowledge graph — and that argument holds up in practice. Instead, we walk the graph you already maintain by writing `[[wiki-links]]`.

```
flowchart LR
    Q([User Query]) --> S1["1. Lex Fast Path<br/>(Local BM25F)"]
    S1 -- "Enough signal (0 LLM calls)" --> S5
    S1 -- "Weak signal" --> S2["2. Cross-Language<br/>Keyword Gen (1 call)"]
    S2 --> S3["3. Local Substring<br/>Scan (0 calls)"]
    S3 -- "Enough signal" --> S5
    S3 -- "Still weak" --> S4["4. LLM KB<br/>Semantic Fallback"]
    S4 --> S5["5. Monte Carlo PPR<br/>over [[wiki-links]]"]
    S5 --> A([Cited Answer])
```

### The 5-stage seed-selection cascade

When you ask *"Who founded Microsoft?"*, Query Wiki runs five stages before any answer generation:

1. **Lex fast path** — BM25F over every entity/concept title, aliases, summary, and body text, with per-field saturation and IDF over a real document-frequency table. Free, instant, and the gating step for everything that follows.
2. **LLM keyword generation** — the LLM proposes 8–12 cross-language keywords from your query (handles synonyms, abbreviations, and token-overlap-resistant terms in one LLM call).
3. **Local substring scan** — every generated keyword is re-matched locally against page titles, aliases, and body snippets. No extra LLM call; rounds out noise-tolerant recall.
4. **LLM KB fallback** — when lex + keyword scan returns weak signals, the LLM re-seeds the top-N candidates against the full wiki for one semantic pass.
5. **PPR graph expansion** — Personalized PageRank (Haveliwala 2002) over the `[[wiki-link]]` graph starting from the candidate seed set. This gives graph-aware multi-hop context: *"Bill Gates"* → *"Microsoft"* → *"competitors"*, not just literal title overlap.

The cascade truncates at whichever stage returned enough signal — no fixed 5-stage cost, no LLM calls when lex is sufficient, and semantic fallback only when lex + keyword scan alone isn't enough.

### Query expansion, and a way back

When the cascade reaches the graph stage, the query is expanded twice before the seeds are chosen: once with the wiki's own terms, then again with LLM-proposed terms. Each pass is weighted, and the gain is measured on the project's own vaults rather than assumed — on the two vaults written by the current release, the expansion is worth `+0.086` and `+0.113` at `r@10`, with the interval excluding zero in both cases. The claim is deliberately narrow: the weighted form is not measurably better than simple concatenation, and the switch that runs the previous scorer (`Settings → Advanced → Legacy query scorer`) is there for any reader whose results got worse.

### Personalized PageRank at scale

We use Monte Carlo PPR (Fogaras 2005) — 3,000 random walks × 50 steps each — with the dead-end rule from Haveliwala 2002. Cost is $O(K \\times L)$ ($K$ = walks, $L$ = steps per walk), independent of the number of pages, so a 2,000-page vault sees the same expansion latency as a 200-page one.

`PPR @5 = 27.1%` vs. pure-kNN baseline `24.1%` on a project vault. The corpus is not public, so read the number as the comparison the project measured for itself rather than a claim about your vault; `tools/dev-instrument/run-recall-harness.mjs` is the harness that measures recall against a vault.

### Why no embeddings

We deliberately rejected the embedding path in [Issue #175](https://github.com/GD4AI/obsidian-llm-wiki/issues/175). The graph signal is already there — every `[[wiki-link]]` is a hand-curated *"these are related"* edge, and most providers we support (Ollama, LM Studio, Anthropic, Bedrock, Kimi, GLM, MiniMax) don't ship a `/v1/embeddings` endpoint at all. Adding an embedding model would mean a per-page download, a per-provider adapter, and zero benefit on retrieval quality.

---

## 🤖 Models

Fifteen named providers, plus any OpenAI- or Anthropic-compatible endpoint. The full pick-by-tier table — cloud, local, OCR, quantization, hardware — lives in **[docs/MODEL-GUIDE.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/MODEL-GUIDE.md)**, verified against [models.dev](https://models.dev/).

- **Frontier cloud** — Anthropic, OpenAI, Google Gemini, xAI Grok, Moonshot Kimi, Zhipu GLM, MiniMax. Native PDF on Anthropic, OpenAI, and Gemini.
- **Budget and open-weight** — DeepSeek, Alibaba Qwen, Step, Tencent Hunyuan, Xiaomi MiMo, Google Gemma.
- **Enterprise** — AWS Bedrock (Anthropic and OpenAI variants, with API key, SSO, or IAM auth) and ChatGPT Plan through Codex OAuth.
- **Local and gateways** — Ollama, LM Studio, OpenRouter, Anthropic-compatible gateways.

### What matters

- 🧠 **Context window ≥ 200K tokens** for vaults over about 500 pages. Below 200K the cascade may drop earlier stages to fit.
- ⚖️ **Instruction-following quality matters more than raw IQ** for extraction — pick a model that follows the schema template, not just the biggest leaderboard number.
- 🔌 **Embedding endpoint is irrelevant** — we don't use embeddings. A provider that lacks `/v1/embeddings` works seamlessly.
- 🦙 **Local works for query, cloud for ingest** — ingest on a 2,000-page vault usually needs a long-context cloud model; a 262K local model covers most queries.
- 🔧 **Custom Headers & resilient streaming** — each provider includes a free-text Custom Headers field below the API Base URL (ships with an OpenCode preset and a `/v1/responses` variant). When a cross-origin request is refused on desktop, streaming retries over `node:https` transport instead of degrading to a buffered answer.
🔐 **Provider auth boundaries: Codex OAuth & AWS Bedrock (API Key / SSO / IAM)**

### Anthropic vs OpenAI vs Codex OAuth — they are distinct providers

- **Anthropic (and its Bedrock variant)** — separately billed Anthropic Platform API key.
- **OpenAI** — separately billed OpenAI Platform API key.
- **ChatGPT Plan (Codex OAuth)** — experimental, distinct provider that uses eligible Codex allowance after browser or device-code sign-in; availability follows OpenAI Codex authentication and allowance policies, not plan name. Third-party Codex compatibility, not an OpenAI partnership or a general ChatGPT API.

### AWS Bedrock — three auth modes

Settings → LLM Configuration → Bedrock (Anthropic / OpenAI) supports three auth modes, asking only for the inputs that mode requires:

- **API key** — bearer token path; recommended for users who already use a Bedrock API key.
- **SSO** — IAM Identity Center device flow. Click **Sign in with AWS SSO**, paste the verification code in the browser, and the plugin exchanges the SSO token in SecretStorage for temporary role credentials, signing every request with hand-rolled SigV4 (no AWS SDK added).
- **IAM** — static access keys for environments without SSO (CI, scheduled batch jobs), stored in SecretStorage with in-memory credential memoization.

All three modes share Obsidian SecretStorage discipline (no credentials in `data.json`, logs, or docs) and a zero-AWS-SDK hand-rolled OIDC + SigV4 implementation.

📖 Full pick table (cloud + local + PDF OCR + Codex OAuth + quantization + hardware tiers) → **[docs/MODEL-GUIDE.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/MODEL-GUIDE.md)**

---

## ❓ FAQ

### What does the plugin actually do?

Pick a note, folder, or file selection: the LLM extracts entities and concepts and writes an interlinked wiki with `[[bidirectional links]]` under `wiki/`. Ask a question and the answer comes from those pages, with citations. Your original notes are never modified.

### Is my existing wiki safe across upgrades?

✅ Backward compatible since v1.0.0. Set `reviewed: true` on any page to protect it from overwrite. Upgrades never rewrite your vault, and PDF conversion is cache-only by default unless you opt into vault sidecars.

### How is this different from a RAG chatbot?

No chunking, no embeddings, no vector database. Personalized PageRank runs over the `[[wiki-link]]` graph you already maintain, giving multi-hop context at zero embedding cost.

### How do I control API costs?

Use **Coarse** or **Minimal** extraction granularity for batch ingest. Files that were already ingested are skipped automatically. Auto Maintenance is **OFF** by default, and Lint shows exact counts before running fixes — nothing is charged without your approval.

### How do I cancel a running operation?

Click the status bar (shows *"Ingesting... click to cancel"*) or run `Cmd+P` / `Ctrl+P` → **"Cancel current ingestion"**. It stops cleanly at the next batch boundary.

### Where do I get help?

[GitHub Issues](https://github.com/GD4AI/obsidian-llm-wiki/issues) for bug reports · [GitHub Discussions](https://github.com/GD4AI/obsidian-llm-wiki/discussions) for questions and feature requests · Developer Console (`Ctrl+Shift+I` / `Cmd+Option+I`) for plugin logs.

---

## 🔒 Privacy

This plugin is listed on the Obsidian Community Plugin Market and undergoes automated review for security and permissions.

- 🚫 **No backend of its own, no telemetry, no data collection.** Pure local software running inside Obsidian. The plugin operates no server and reports nothing anywhere.
- 🔐 **Network access is opt-in and explicit.** It exists only to reach services you configure: your LLM provider, and — if you turn on the MinerU document backend — `mineru.net`. That second one is the exception worth naming: it uploads the document to a jurisdiction you did not choose and that publishes no retention statement. [Where your document is processed](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/PDF-OCR-GUIDE.md#-where-your-document-is-processed) lists every path and where the file goes.
- 📁 **Vault file access** is used exclusively for wiki management (reading notes, generating pages under `wiki/`, scanning dead links, detecting duplicates). The plugin never modifies your source files.
- 📋 **Clipboard access** is used exclusively by the "Copy" button in the Query panel — and only when you click it.

For complete data locality, use **Ollama** or **LM Studio**. With a local provider, your data never leaves your machine.

---

## 💖 Support

Karpathy LLM Wiki is free, self-hosted, and has no backend of its own. If it has become a meaningful part of your knowledge workflow:

- ☕ **[Buy me a Ko-fi](https://ko-fi.com/greenerdalii)** — one-time or monthly
- 💳 **[Tip via PayPal](https://paypal.me/greenerdalii)** — one-time tip
- ⭐ **[Star the repository](https://github.com/GD4AI/obsidian-llm-wiki)** — helps others discover the project

Thanks to the following for supporting the project: [@jameses-cyber](https://github.com/jameses-cyber), [@issaqua](https://github.com/issaqua), Dikson Choi

---

### 🛠️ Contributing

Bug reports and pull requests are both welcome. [CONTRIBUTING.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/CONTRIBUTING.md) covers the build, the test loop, and the checks a change must pass; [CODE\_OF\_CONDUCT.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/CODE_OF_CONDUCT.md) is short. [ROADMAP.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/ROADMAP.md) shows what is planned, and [CHANGELOG.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/CHANGELOG.md) records what shipped.

**Building from source:** `pnpm install`, `pnpm build:dev`, `pnpm gate:1` — the last one runs lint, architecture check, type check, build, test, and CSS lint in one command. `tools/dev-instrument/` is the dev-only measurement instrument: it runs the real `WikiEngine.ingestSource` against a folder on disk with no Obsidian runtime and prints per-task token and wall-clock accounting, which is where the performance numbers in the changelog come from. The user-facing CLI is a sibling repo — `npm i -g karpathywiki-cli`.

## 🔭 Other projects

- **[obsidian-llm-wiki-cli](https://github.com/green-dalii/obsidian-llm-wiki-cli)** — the same `WikiEngine` with no renderer: `npm i -g karpathywiki-cli`, then `karpathywiki-cli ingest --sources <path> --wiki <path> --provider <id> --key <key>`.
- **[pi-shift-router](https://github.com/green-dalii/pi-shift-router)** — a task-level router for [pi-coding-agent](https://github.com/earendil-works/pi): a small judge marks each turn routine or consequential, and the tier it picks drives the model, the tools, and the fallback chain. MIT. → [shiftrouter.greenerai.top](https://shiftrouter.greenerai.top/)
- **[dsh-shift-router](https://github.com/green-dalii/dsh-shift-router)** — the same routing design for the [dsh-coding-agent](https://github.com/earendil-works/dsh) runtime. MIT.
- **[dsh-plugin-dev-skill](https://github.com/green-dalii/dsh-plugin-dev-skill)** — the DSH-side Obsidian plugin workflow: scaffolds a workspace, drives a Red→Green loop, runs the same quality gates this repository uses, and leaves a release-ready `feat/*` or `fix/*` branch.

---

## 📜 License & Credits

Apache License, Version 2.0 — see [LICENSE](https://github.com/gd4ai/obsidian-llm-wiki/blob/HEAD/LICENSE), [NOTICE](https://github.com/gd4ai/obsidian-llm-wiki/blob/HEAD/NOTICE), and [THIRD-PARTY-NOTICES.md](https://github.com/gd4ai/obsidian-llm-wiki/blob/HEAD/THIRD-PARTY-NOTICES.md).

**Built on:**

- 💡 [Andrej Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the original concept
- 🛠️ [Obsidian Plugin API](https://docs.obsidian.md/Plugins/Getting+started/Build+a+plugin)
- 🔌 [Vercel AI SDK v7](https://ai-sdk.dev/) (`@ai-sdk/openai`, `@ai-sdk/anthropic`, `@ai-sdk/openai-compatible`) via Obsidian `requestUrl`
- 🧮 [Personalized PageRank (Haveliwala 2002)](https://www-cs.stanford.edu/~taherh/papers/topic-sensitive-pagerank-tkde.pdf) and [Monte Carlo PPR (Fogaras 2005)](https://www.cs.cmu.edu/~dpelleg/download/pagerank.pdf) — retrieval algorithms

**Maintainers:** [@green-dalii](https://github.com/green-dalii) (author) · [@DocTpoint](https://github.com/DocTpoint) (co-maintainer since September 2026)

![[000.InBox/001.Obsidian/_resources/2026-12-08_Karpathy LLM Wiki/7f5cdce2f1fbab013c4acc58a3b74ce1_MD5.svg|https://www.star-history.com/?repos=green-dalii%2Fobsidian-llm-wiki&type=timeline&legend=bottom-right]]

## Related plugins

### [Local LLM Helper](https://community.obsidian.md/plugins/local-llm-helper)

Use a local LLM server to augment your notes

### [Khoj](https://community.obsidian.md/plugins/khoj)

An AI personal assistant for your digital brain.

### [Vault Curate](https://community.obsidian.md/plugins/vault-curate)

A local-first second brain for Obsidian, Desktop / Mobile ok, semantic search · relation graph · semantic paths · Hot/Cold rediscovery · strong Chinese/CJK · WebGPU on-device · no API keys. RAG LLM.

### [Smart Lookup](https://community.obsidian.md/plugins/smart-lookup)

Semantic search for your vault. Ask in natural language, find notes by meaning when exact words fail, preview matching notes, and turn forgotten ideas into links, context, and next steps.

### [Self-hosted LiveSync](https://community.obsidian.md/plugins/obsidian-livesync)

Sync vaults securely to self-hosted servers or WEBRTC.

### [Claudian](https://community.obsidian.md/plugins/realclaudian)

Embeds Claude Code/Codex and other local Agents as AI collaborators in your vault.

### [Smart Connections](https://community.obsidian.md/plugins/smart-connections)

Find related notes and excerpts while writing. Your AI link building copilot displays relevant content in graph + list view. A local embedding model powers semantic search. Zero setup. No API key.

### [Fast Note Sync](https://community.obsidian.md/plugins/fast-note-sync)

Real-time sync of your vaults across server, mobile, and web; shareable with anyone; supports REST and MCP integrations to build your personal AI knowledge base.

### [ChatGPT MD](https://community.obsidian.md/plugins/chatgpt-md)

A seamless integration of ChatGPT, OpenRouter.ai and local LLMs via Ollama into your notes.