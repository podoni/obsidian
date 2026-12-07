---
title: "Karpathy LLM Wiki"
source: "https://community.obsidian.md/plugins/karpathywiki"
author:
published:
created: 2026-12-07
description: "Karpathy's LLM Wiki implementation plugin for Obsidian - turns notes and PDFs into a linked, LLM-powered knowledge base with entity pages, concept pages, graph-powered Q&A, and local-first privacy."
tags:
  - "clippings"
  - "GTA6"
---
## 카르파티 LLM 위키

카르파티의 옵시디언용 LLM 위키 구현 플러그인은 노트와 PDF를 엔티티 페이지, 콘셉트 페이지, 그래프 기반 Q&A, 로컬 우선 프라이버시와 연계된 LLM 기반 지식 베이스로 전환합니다.

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/67ff2fbe207f6722ab35cd9a136a0afd_MD5.jpg]]
[Source](https://community.obsidian.md/_next/image?url=%2Fapi%2Fimages%2F17677&w=1920&q=75) ![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/675d12cca9ad13857dd932ce40677af6_MD5.jpg]]
[Source](https://community.obsidian.md/_next/image?url=%2Fapi%2Fimages%2F7969&w=1920&q=75) ![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/9847b8ef48a171df7c14cb58345a2fac_MD5.jpg]]
[Source](https://community.obsidian.md/_next/image?url=%2Fapi%2Fimages%2F16778&w=1920&q=75)

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/721b6b624b99bbcc19f6ef2f638a21c2_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/llm_wiki_banner.webp)

## 🧠 옵시디언용 Karpathy LLM 위키 플러그인

노트와 문서를 연결되고 쿼리 가능한 지식 베이스로 변환하는 Obsidian 플러그인으로, 이미 글을 쓰는 편집기에 내장된 K [arpathy LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 아이디어입니다.

**제로 임베딩 그래프 검색 - 네이티브 PDF, 이미지 및 Office 수집 - 15개 이상의 LLM 제공업체 - 14개 언어 - 로컬 우선 및 백엔드 없음**

영어 | [简体中文](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_ZH-Hant.md) | [繁體中文](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_JA.md) | [日本語](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_KO.md) | [한국어](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_TH.md) | [도이치](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_DE.md) | [프랑세](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_FR.md) 즈 | 에스 [파뇰](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_ES.md) | [포르투갈](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_PT.md) | 이탈리아노 | [р](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_RU.md) [усский](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_TH.md) | 네덜란드 | 폴 [스키](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_PL.md) | [ไทย](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/README_TH.md)

[공식 사이트](https://llmwiki.greenerai.top/) | [옵시디언](https://community.obsidian.md/plugins/karpathywiki) [마켓](https://llmwiki.greenerai.top/) [플레이스](https://community.obsidian.md/plugins/karpathywiki) | [블로그](https://llmwiki.greenerai.top/blog/) | [토론](https://llmwiki.greenerai.top/)

🤔 [왜 이 플러그인인가](#-why-this-plugin) 요? | [🚀](#-features) 빠른 시작 | [✨](#-ecosystem) [특징](#-features) | [🌐](#-how-retrieval-works) [생태계](#-ecosystem) | [🔍](#-models) [검색 방법](#-how-retrieval-works) | [🤖](#-faq) [모델](#-models) | [❓](#-privacy) [FAQ](#-faq) | [🔒](#-privacy) [개인정보](#-privacy) 보호

---

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/4cbd98ab40c882ac84a78319ec6d9fe1_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-01-before-after.webp)  
***Left:** your untouched original note. **Right:** the interlinked wiki page generated from it — properties, aliases, description, and related concepts.*

## 🤔 Why this plugin?

You write notes. They sit in folders. Finding what relates to what means remembering threads you forgot months ago.

Other open-source reimplementations of Karpathy's LLM Wiki idea exist — but none ships as a one-click Obsidian plugin. Most are CLI tools, Claude Code skills, or separate desktop apps; this one runs inside Obsidian — Graph View, ribbons, and command palette included.

### Three things we chose on purpose, not by accident

- 🪟 **옵시디언은 실행 시간입니다**. 터미널도 없고, 별도의 앱도 없으며, 도커도 없고, 파이썬도 없습니다. 커뮤니티 플러그인에서 설치하고 수집을 클릭하면 첫 번째 순간부터 위키가 볼트에 저장됩니다. 옵시디언의 네이티브 그래프 뷰는 다음과 같은 기능을 제공합니다 `[[wiki-link]]` 그래프 — 내장, 추가 번들 크기 제로.
- 🧭 **Clean and self-contained.** Zero dependencies: no embedding model, no vector database, no pip package. One plugin reads your notes, talks to an LLM, and writes pages into your vault.
- 🔌 **Any model you already pay for.** Anthropic, Bedrock, OpenAI, ChatGPT Plan (Codex OAuth), Gemini, DeepSeek, Qwen, Grok, Kimi, GLM, MiniMax, Step, Hunyuan, MiMo, Gemma, Ollama, LM Studio, OpenRouter, Anthropic-compatible, custom endpoint — fifteen-plus providers, none of them required to have an embedding endpoint.

### Your original notes are never touched

플러그인은 기존 폴더를 엄격 **하게 읽기 전용** 으로 취급합니다. 그것이 만들어내는 모든 것은 헌신적인 내부에서 살아갑니다 `wiki/` 폴더 - 검사, 데이터뷰로 조회 또는 분리하기에 사소한 문제 `git diff`:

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

- **당신은 5분짜리 설정을 원합니다.** 커뮤니티 플러그인에서 설치하기 → 제공자를 선택하기 → 노트 하나를 수집하기. 위키 페이지는 다음과 같습니다 `wiki/` 몇 초 만에 CLI도, 파이썬도, 벡터 데이터베이스도 없이 먼저 일어설 수 있습니다.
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
| **Retrieval & query pipeline** | ✅ PPR + 몬테카를로 오버 `[[wiki-link]]` 그래프 | 🟡 2-hop decay (4-signal heuristic) | 🟡 Louvain community detection | 🟡 BM25 + semantic over chunks |
| **Graph visualization** | ✅ Obsidian's native Graph View (built in, zero extra size) | 🟡 Custom sigma.js + graphology in desktop app | 🟡 vis.js graph.html (separate file) | ❌ Read-only browser viewer |
| **Ingest formats** | ✅ Markdown + PDF + images + Office (DOCX/PPTX/XLSX) — one switch flips between native PDF (Anthropic / OpenAI / Bedrock / Gemini) and the built-in MinerU multi-format backend | 🟡 Markdown + PDF | 🟡 Markdown / code files only | 🟡 Markdown only |

---

## 🚀 Quick Start

**Requirements:** Obsidian 1.11.4 or newer, desktop or mobile. Nothing else — no Node, no Python, no container. Your own API key, or a local model with no key at all; credentials live in Obsidian SecretStorage, which is why 1.11.4 is the floor.

1. **Install.** Obsidian → Settings → Community plugins → Browse → search **"Karpathy LLM Wiki"** → Install → Enable. Or visit the [Community Plugin page](https://community.obsidian.md/plugins/karpathywiki) and click **Add to Obsidian**.

	![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/390ad7aef1fae28bbcb35c6c3cc4e526_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-02-install.webp)
2. **Configure a provider.** Open Settings → Karpathy LLM Wiki → pick a provider (OpenAI, Anthropic, Ollama, ChatGPT Plan (Codex OAuth), etc.) → enter API key (not needed for local) → click **Test Connection** → **Save Settings**.
3. **Ingest one note.** Two ways:
	- ⌨️ **키보드**: `Cmd+P` / `Ctrl+P` → **"단일 소스 입력** " → 마크다운 또는 PDF 파일을 선택합니다.
	- 🖱️ **Toolbar icon:** Click the sticker icon in Obsidian's left ribbon to instantly ingest the currently-open note — no menu hunting.

	첫 번째 위키 페이지는 다음과 같습니다 `wiki/sources/`, `wiki/entities/`,그리고. `wiki/concepts/` 몇 초 안에.
4. **Query your wiki.** Two ways:
	- ⌨️ **키보드**: `Cmd+P` / `Ctrl+P` → **"쿼리 위키** "
	- 🖱️ **Toolbar icon:** Click the message-circle icon in Obsidian's left ribbon.

	오른쪽 잠금 측면 패널이 열려(코파일럿 스타일) 위키와 채팅할 수 있습니다. 답변은 다음과 같습니다 `[[wiki-links]]` 당신의 지식 그래프로 돌아갑니다.

	![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/8960c628b8029bf96f86f108785fa6af_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-07-query-citations.webp)

바로 그겁니다. **수집** **및** 쿼리 **위키** 는 언제든지 원클릭 액세스할 수 있도록 왼쪽 리본에 고정되어 있습니다`Cmd` macOS에서, `Ctrl` Windows/Linux에서.)

### Core commands

| Command | What it does |
| --- | --- |
| 📥 **Ingest single source** | `Cmd+P` / `Ctrl+P` → "단일 소스 입력" — Markdown 또는 PDF 파일을 선택하고 엔티티/컨셉/위키 페이지를 가져옵니다. 또한: 활성 노트에 있는 🖱️ 리본 스티커 아이콘. |
| 📂 **Ingest from folder** | `Cmd+P` / `Ctrl+P` → "폴더에서 가져오기" — 폴더에 있는 모든 노트를 일괄 입력하여 이미 수집된 노트를 건너뛰는 방식입니다. |
| 📑 **Ingest multiple files** | `Cmd+P` / `Ctrl+P` → "여러 파일 검색" — 두 개의 창으로 이루어진 파일 트리를 통해 하위 집합을 선택합니다(라이브 큐 + 파일당 취소 포함). |
| 🔍 **Query wiki** | `Cmd+P` / `Ctrl+P` → "위키 쿼리" — 오른쪽 잠금 측면 패널에서 위키와 채팅하고 답변을 전달합니다 `[[wiki-links]]`. 또한: 🖱️ 리본 메시지-circle 아이콘. |
| 🛠️ **Lint wiki** | `Cmd+P` / `Ctrl+P` → "Lint wiki" — 전체 건강 스캔: 중복, 데드 링크, 빈 페이지, 고아, 누락된 가명, 모순. |
| ⚡ **Smart fix all** | Inside Lint Modal — one-click causal-order repair with per-phase report. |
| 📋 **Regenerate index** | `Cmd+P` / `Ctrl+P` → "지수 재생성" — 재구성 `wiki/index.md` 현재 페이지와 별칭으로. |
| 🕸️ **Render the configured LLM Wiki graph** | `Cmd+P` / `Ctrl+P` → "구성된 LLM 위키 그래프 렌더링" — 구성된 태그당 하나의 색상 그룹으로 필터링된 Obsidian의 자체 그래프 보기를 엽니다. 또한: 🖱️ 리본 책 열기 아이콘. |
| ⏹ **Cancel** | `Cmd+P` / `Ctrl+P` → "현재 수집 취소" 또는 상태 표시줄을 클릭하면 다음 배치 경계에서 깔끔하게 멈춥니다. |
| 📊 **Ingestion history** | `Cmd+P` / `Ctrl+P` → "작업 기록 보기" — 과거 수집, 보풀 보고서 및 유지 관리 실행에 대한 검색 가능한 UI입니다. |

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/15ad4e057c36dbb779374a5eb2bb8afb_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-03-commands.webp)

| Before | After |
| --- | --- |
| `notes/machine-learning.md` (플랫 파일) | `wiki/concepts/supervised-learning.md` 와 함께 `[[bidirectional links]]`, 별칭, 출처 속성 및 항목 `wiki/index.md` |

📖 Walkthroughs in [GitHub Discussions → Guides](https://github.com/GD4AI/obsidian-llm-wiki/discussions/categories/guides). Found it useful? [Star the repo](https://github.com/GD4AI/obsidian-llm-wiki) to follow releases.

---

## ✨ Features

### 📚 Knowledge quality

- 🔍 **Entity & concept extraction** — LLM extracts entities (people, orgs, products, events) and concepts (theories, methods, terms) into standalone pages. Granularity is configurable (Minimal → Fine, plus Custom) so you trade cost vs. depth.
- 🏷️ **Mandatory aliases** — every page ships with at least one alias (translation, abbreviation, variant) so cross-language duplicate detection works.
- 🔄 **Tiered duplicate detection** — Tier 1 (direct name match: cross-language, abbreviation, high-similarity titles) is always verified; Tier 2 (shared links, medium similarity) fills remaining token budget.
- 🧩 **스마트 병합 및 모순 상태** — 별칭을 유지하면서 병합을 복제합니다; 모순은 소스 속성으로 플래그가 지정됩니다; `reviewed: true` 페이지는 덮어쓰기로부터 보호됩니다.
- 🎨 **One tag vocabulary, yours** — the tags a page may carry come from your notes' nested tags, the tags already on wiki pages, and the Custom (user-defined) list in Settings → Wiki Configuration → Tag Vocabulary Configuration. Prompt, write gate, lint, and retag all read that one list, so what the model is offered is what lands on disk; a value outside it is dropped, never written. Small models still drift (about one run in ten returns the model's own taxonomy) — the gate catches it and Lint reports the page. Design anchor: [Issue #328](https://github.com/GD4AI/obsidian-llm-wiki/issues/328).

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/1b943eeb11ae797d455adf5be30a6e53_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-04-entity-page.webp)

### 📄 Document / PDF / Image ingest

Six on-ramps, switchable per ingest:

| On-ramp | Formats | How it works |
| --- | --- | --- |
| **1\. 🧾 Built-in MinerU backend** | PDF, images (PNG/JPG/WebP/GIF/BMP), Office (DOC/DOCX/PPT/PPTX/XLS/XLSX) | Settings → Wiki Configuration → Markdown conversion backend → **MinerU online API**. Powered by [MinerU's Precise parser](https://mineru.net/apiManage/docs). Ideal for scanned papers and Office files where layout matters. |
| **2\. ☁️ Cloud providers with native PDF** | PDF | Anthropic, OpenAI, Google Gemini, and AWS Bedrock (Anthropic + OpenAI variants) read PDFs as file parts out of the box. No setup beyond provider selection. |
| **3\. 🖥️ Local OCR on Apple Silicon** | PDF | [oMLX](https://github.com/jundot/omlx) bundles Microsoft Markitdown + local vision OCR ([Baidu Unlimited-OCR](https://huggingface.co/baidu/Unlimited-OCR)). Point the plugin at oMLX as a Custom OpenAI-Compatible provider with **Force PDF support** enabled. The PDF never leaves your machine. |
| **4\. 🛠️ Third-party extractor (MinerU online UI)** | PDF, Office, images | Min [erU Extractor 온라인 서비스](https://mineru.net/OpenSourceTools/Extractor) 를 사용하면 API 토큰을 연결하지 않고도 빠른 수동 UI를 얻을 수 있습니다. 다운로드한 파일을 삭제합니다 `.md` 금고에 들어가서 정기적인 마크다운 노트로 섭취하세요. |
| **5\. 🔌 Force PDF support** | PDF | For any other OpenAI/Anthropic-compatible endpoint that accepts file parts (Settings → LLM Configuration → Advanced LLM parameters). Failures surface as a localized Notice. |
| **6\. 🖼️ Embedded Markdown images** | 현지의 `![[image.png]]` & `![alt](image.png)` 안에서. `.md` | Turn on **Analyze embedded images during Markdown ingestion** under Show advanced settings. Each local image is analyzed alongside its nearest Markdown paragraphs. |

🔧 **Plumbing, bounded cache, token limits & Office format caveats**
- **MinerU 캡 및 토큰 라이프사이클** - 토큰은 **Sec** retStorage에 보관되며 약 90일 후에 만료됩니다(**a)** `401` 공지사항에 갱신 페이지 이름을 지정합니다). 캡은 PDF당 200MB/200페이지, 아카이브당 256MB/10,000개의 파일입니다.
- **Embedded image caps & audit trail** — Sent in 20 MiB visual-evidence packages, capped at 10 MiB per image; remote URLs are never downloaded. Optionally enable **Save embedded image visual evidence to source page** to add a collapsible audit section to the generated source page.
- **🗄️ 제한된 캐시** — `.obsidian/plugins/karpathywiki/pdf-cache/` 콘텐츠 해시 + 모델 + 변환기 버전으로 변환된 Markdown을 저장합니다. 총 100MB / 1,000개의 항목 / 10MB 단일 항목 캡에 LRU 바이 m타임 퇴거 기능이 포함되어 있습니다.
- **📝** **볼트 사이드카 옵션** - 설정 → 위키 구성 **→** **위키** 폴더 **→ 볼트** 로 **변환된 마크다운 쓰기** 쓰기 `<basename>.pdf.md` 소스 PDF 옆에 있습니다(기본적으로 비활성화 - 캐시 전용이 기본값입니다).
- **🛡️ 버바팀 전사 프롬프트** - 다음과 같은 OCR 스타일 변환 `[illegible]` / `[figure: ...]` halluc 방지 마커; 작은 로컬 모델의 마크다운 fence wrapping는 캐시 쓰기 전에 자동으로 cleaned됩니다.
- **🔁 출처-페이지 동사 인용문** - 생성된 모든 **것** `sources/<slug>.md` 페이지에는 엔티티/개념별로 캡처된 추출을 동일한 동사 인용문으로 구성된 출처 *언급* 섹션이 있으므로, 기본 문서는 출처 텍스트로 돌아가는 근거가 있습니다.
- **오피스 형식에 대한 주의** 사항 - Obsidian은 기본적으로 렌더링하지 않습니다 `.docx` / `.xlsx` / `.pptx` ([파일 형식](https://obsidian.md/help/file-formats)) 따라서 실용적인 워크플로우는 다음과 같습니다: MinerU는 다음과 같이 변환합니다 `.md`, 플러그인은 다음을 수집합니다 `.md` 위키 페이지에 들어가면 원본 Office 파일이 참고용으로 보관됩니다. 인라인 오피스 미리보기가 필요한 경우 Pandoc 플러그인 / Docxer / MD 임포터 / Office Reader와 같은 커뮤니티 플러그인을 사용하세요.

📖 Full setup walkthroughs for all paths (cloud providers, oMLX hardware tiers, MinerU installation, cache housekeeping) → **[docs/PDF-OCR-GUIDE.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/PDF-OCR-GUIDE.md)**

### 💬 Query & maintenance

**Retrieval and answers**

- 🧭 **5단계** PP **R 캐스케이드** - 개인화된 페이지랭크 오버 `[[wiki-link]]` 그래프 인식 멀티홉 컨텍스트를 제공합니다([검색 작동 방식](#-how-retrieval-works) 참조).
- 🔤 **Body-aware lexical scoring** — the fast path scores title, aliases, summary, and body text with BM25F, so the longest text on a page reaches the scorer. It is the single largest recall improvement the project has made.
- 🧩 **Related-page shaping** — one hub page can no longer drag every other page toward it. Related lists are recomputed on every write from the names that survived, ranked, and capped.
- 📏 **16,000-token answer budget** — the pipeline states explicitly when the budget runs out instead of stopping silently. Context is fitted to a page budget before assembly, so 20 pages enter the prompt by plan rather than by luck.
- 🔖 **Academic-style citations** — every claim footnotes the wiki pages it came from. The composer grows with your content, and clear history clears the record.
- 🪟 **Right-docked side panel** — Query Wiki opens in a Copilot-style right sidebar leaf instead of a centered modal.
- 🕸️ **태그 색상 그래프 보기** — 하나의 명령어로 위키 폴더에 필터링된 Obsidian의 그래프 보기를 열 수 있으며, 구성된 태그마다 색상 그룹이 표시됩니다. 모든 태그는 고유한 색상을 가지며, 따라서 전설은 열 개 이상의 태그를 읽을 수 있게 유지되며, 손으로 설정한 색상은 다시 칠하지 않습니다. `index.md` 그리고. `log.md` 노드 크기가 링크 수이기 때문에 제외됩니다: 모든 페이지를 연결하는 인덱스는 그래프를 볼 가치가 없는 별로 바꿉니다.

**Maintenance and repair**

- 🔍 **Lint health scan** — a single command catches duplicates, dead links, empty pages, orphans, missing aliases, and contradictions. It also lists hub pages whose neighbourhood has crystallized — a hub standing in for connections that content can no longer make.
- ⚡ **Smart fix all** — one-click causal-order repair: fill aliases → merge duplicates → fix dead links → link orphans → expand empty pages, with a per-phase report.
- 📊 **Operation history panel** — searchable, filterable UI for past ingestions, lint reports, and maintenance runs.

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/b46a0fee458de46b0165986de077b7b0_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-08-lint-report.webp)

⚙️ **Gates that run before a call is paid for & settings that shape a run**

**Pre-call gates & fallback controls**

- 🛡️ **Pre-ingest gate** — empty, whitespace, or frontmatter-only notes are rejected before any LLM call; content-hash dedup catches identical files across paths.
- **🚦 후보 게이트 수집** - 옵트인 (`skipMentionOnlyCandidates`, 기본적으로 꺼짐). 괄호 안에 이름만 있는 후보자, 열거 항목 또는 짧은 목록 항목은 세대와 중복 호출 비용이 들기 전에 가지치기됩니다. 프로필이 측정된 언어에만 적용되며, 언어 간 노트는 절대 조용히 연결되지 않습니다.
- 🚧 **Fix Dead Links leave-it outcome** — Settings → Show advanced settings → **Create stub pages for unresolvable links** (on by default). Turn it off and a dead link stays visible in every lint report until a real source defines it, instead of becoming an empty placeholder page.
- 🔁 **Legacy query scorer switch** — Settings → Show advanced settings → **Legacy query scorer** runs the previous hand-tuned linear ranking instead of the default BM25F scorer.

**Eight settings that shape a run**

Most of what the plugin does is decided for you. These eight settings change that, and each one is the answer to a failure someone hit:

| Setting | Where | What it changes |
| --- | --- | --- |
| **Stream ingest calls** | Show advanced settings | `auto` 모바일 스트리밍; `always` 그리고. `never` 선택을 강요합니다. 스트리밍은 공급자의 유휴 시간 초과 상태에서도 장시간 사용할 수 있습니다. |
| **Thinking level** | Advanced LLM parameters | `default` / `low` / `medium` / `high`. AI SDK는 제공자별 레벨을 번역하므로, 손글씨로 작성된 제공자 필드는 포함되지 않습니다. |
| **Max output tokens per call** | Advanced LLM parameters | Works in both directions: raise it when a reasoning model spends the budget before writing, lower it to cap cost. Empty asks the model for its own ceiling. |
| **Model context window** | Advanced LLM parameters | The ceiling can no longer exceed the window, so a small local model is never sent a number it cannot accept. |
| **LLM Concurrency** | LLM Configuration | 1–20 parallel calls. Higher finishes a large ingest sooner; lower keeps a local model inside its memory. |
| **Extraction Focus and Content Requirements** | Show advanced settings | 무료 텍스트 `schema/config.md`. 스키마를 손으로 편집하지 않고 모델이 추출한 것을 모양으로 만듭니다. |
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

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/7bfa53739bda8121b7544dbddd523ea6_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-06-language-settings.webp)

### 📝 Frontmatter keys the plugin reads

These keys on your own notes change what ingest does. All are optional, and a note without them behaves exactly as it always has.

| Key | Shape | What the plugin does with it |
| --- | --- | --- |
| `aliases` | list | 노트가 답변하는 다른 제목들. 계속해서 `sources/` 노트를 위해 작성된 페이지이며, 노트의 제목에 이미 페이지가 있는지 여부를 결정할 때 카운트됩니다. |
| `tags` | list | 다음과 같이 제안됨 `domains:` 노트의 제목에 맞게 작성된 페이지에서. |
| `language` | string | The note's language. When it differs from your wiki output language, the plugin skips the check that drops names a text only mentions, because those names are translations. |
| `sourceLemma` | `false` | Stops the page ingest would otherwise create for the note's own filename. |

**존재 이유.** Ingest는 노트의 주제에 대한 페이지를 작성합니다. 왜냐하면 추출은 텍스트가 언급한 내용이 아니라 텍스트가 언급한 내용을 기록하기 때문입니다. 맞습니다 `Klotho.md`, 그리고 잘못된 `2026-06-01 meeting.md` 또는 클리핑된 기사: 파일 이름에 컨테이너 이름이 붙으면 아무것도 연결되지 않으며, 페이지는 요청하지 않은 것입니다. 그 노트에 키를 추가하세요. 그것이 없는 모든 음표는 변하지 않습니다.

---

## 🌐 Ecosystem

플러그인은 아래의 각 도구가 나머지 옵시디언 스택과 함께 구성됩니다 `[[wiki-link]]` 코드 변경 없이 그래프를 그리세요.

- 📄 **[MinerU multi-format backend](https://mineru.net/apiManage/docs)** — what used to be a separate CLI/UI step is a built-in plugin switch; see [Document / PDF / Image ingest](#-document--pdf--image-ingest). The [MinerU online service](https://mineru.net/OpenSourceTools/Extractor) and [self-hosted MinerU](https://github.com/opendatalab/mineru) are also supported.
- 🕸️ **옵시디언** 그래프 보기 — 모든 위키 페이지에서 기본 그래프 열기 `[[wiki-link]]` 노드가 되며, 모든 백링크는 엣지가 됩니다. 내장, 추가 번들 크기 제로. **Render the configured** L **LM Wiki graph** 명령어는 이미 위키 폴더에 필터링되어 태그별로 색칠된 동일한 보기를 엽니다.

	![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/15cf8c7f38cdfc047de2a7e005f8e046_MD5.webp]]
[Source](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/assets/readme/readme-05-graph-view.webp)
- ✂️ **[Obsidian Web Clipper](https://obsidian.md/clipper)** — official browser extension. Save web pages (articles, blog posts, Reddit threads, Hacker News, research papers, YouTube transcripts) into any folder of your vault, then run **Ingest from folder** to batch-extract entities and concepts.
- **[📊 Dataview](https://github.com/blacksmithgu/obsidian-dataview)** — DQL이 있는 데이터베이스처럼 위키를 쿼리합니다 (`LIST FROM "wiki/entities" WHERE contains(tags, "person")`) 또는 JS API. 플러그인은 표준 프론트매터를 작성합니다 (`tags:`, `type:`, `aliases:`) 모든 페이지에서.
- **🌿** G **it** — 모든 Git 클라이언트와 함께 볼트를 버전화합니다. 플러그인은 원본 파일을 다시 작성하지 않고 다음과 같이 쓰기만 하기 때문입니다 `wiki/`, `git diff` 편집 내용과 LLM 생성 콘텐츠를 깔끔하게 분리합니다.
- 🎞️ Mar **[p 슬라이드](https://github.com/samuele-cozzi/obsidian-marp-slides)** — 모든 위키 페이지를 Marp 프론트매터를 통해 슬라이드 덱으로 전환합니다 (`marp: true`).
- 🖼️ **캔버스** - 위키 카드를 Obsidian의 네이티브 무한 캔버스로 드래그하여 학습 가이드, 마인드 맵 또는 연구 개요를 수집합니다 `[[wiki-links]]`.

---

## 🔍 How retrieval works

대부분의 "AI 검색" 플러그인은 노트를 덩어리로 분해하여 벡터 DB에 삽입합니다. 그렇지 않습니다. [카르파티가 RAG에 반대하는 주장](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 은 청킹이 전체 지식 그래프에서 LLM의 추론 능력을 깨뜨린다는 것이며, 그 주장은 실제로도 유효합니다. 대신, 우리는 당신이 이미 유지하고 있는 그래프를 글로 씁니다 `[[wiki-links]]`.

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
5. **PPR 그래프 확장** - 개인화된 페이지랭크(Haveliwala 2002) `[[wiki-link]]` 후보 시드 세트에서 시작하는 그래프. 이는 그래프 인식 멀티홉 컨텍스트를 제공합니다*:* " *Bill Gates* " *→* *"Microsoft* " *→* " *경쟁사"* 로, 단순히 직함 중복이 아닙니다.

The cascade truncates at whichever stage returned enough signal — no fixed 5-stage cost, no LLM calls when lex is sufficient, and semantic fallback only when lex + keyword scan alone isn't enough.

### Query expansion, and a way back

캐스케이드가 그래프 단계에 도달하면 시드가 선택되기 전에 쿼리가 두 번 확장됩니다: 한 번은 위키의 자체 용어로, 다른 한 번은 LLM이 제안한 용어로 확장됩니다. 각 패스는 가중치가 부여되며, 이득은 가정하지 않고 프로젝트 자체의 볼트에서 측정됩니다 - 현재 릴리스에서 작성된 두 개의 볼트에서 확장은 가치가 있습니다 `+0.086` 그리고. `+0.113` 에서 `r@10`, 두 경우 모두에서 0을 제외한 간격. 주장은 의도적으로 좁습니다: 가중치 형식이 단순한 연결보다 측정상 더 나은 것은 아니며, 이전 점수를 실행하는 스위치입니다 (`Settings → Advanced → Legacy query scorer`) 결과가 나빠진 모든 독자를 위한 것입니다.

### Personalized PageRank at scale

We use Monte Carlo PPR (Fogaras 2005) — 3,000 random walks × 50 steps each — with the dead-end rule from Haveliwala 2002. Cost is $O(K \\times L)$ ($K$ = walks, $L$ = steps per walk), independent of the number of pages, so a 2,000-page vault sees the same expansion latency as a 200-page one.

`PPR @5 = 27.1%` 순수 kNN 기준선 대비 `24.1%` 프로젝트 금고에서. 말뭉치는 공개되지 않으므로 금고에 대한 주장보다는 프로젝트가 자체적으로 측정한 비교로 수치를 읽어보세요; `tools/dev-instrument/run-recall-harness.mjs` 금고에 대한 리콜을 측정하는 하네스입니다.

### Why no embeddings

[우리](https://github.com/GD4AI/obsidian-llm-wiki/issues/175) 는 [의도](https://github.com/GD4AI/obsidian-llm-wiki/issues/175) 적으로 [이슈 #175](https://github.com/GD4AI/obsidian-llm-wiki/issues/175) 의 임베딩 경로를 거부했습니다. 그래프 신호는 이미 존재합니다 - 모두 `[[wiki-link]]` 수작업으로 큐레이션 *된 "이것들은 관련된* " 엣지이며, 저희가 지원하는 대부분의 제공업체(Ollama, LM Studio, Anthropic, Break, Kimi, GLM, MiniMax)는 배송하지 않습니다 `/v1/embeddings` 엔드포인트가 전혀 없습니다. 임베딩 모델을 추가하면 페이지별 다운로드, 공급자별 어댑터, 검색 품질에 아무런 이점이 없습니다.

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
- **🔌 임베딩 엔드포인트는 중요하지** 않습니다 — 우리는 임베딩을 사용하지 않습니다. 부족한 제공자 `/v1/embeddings` 원활하게 작동합니다.
- 🦙 **Local works for query, cloud for ingest** — ingest on a 2,000-page vault usually needs a long-context cloud model; a 262K local model covers most queries.
- **🔧 사용자 지정 헤더 및 복원력 있는 스트리밍** - 각 제공업체는 API 기본 URL 아래에 무료 텍스트 사용자 지정 헤더 필드를 포함합니다(OpenCode 사전 설정 및 `/v1/responses` 변형). 데스크톱에서 교차 출처 요청이 거부되면 스트리밍이 다시 시도됩니다 `node:https` 버퍼링된 답변으로 전락하는 대신 교통수단.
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

세 가지 모드 모두 옵시디언 시크릿스토리지 규율을 공유합니다(자격 증명 없음) `data.json`, 로그 또는 문서)와 제로 AWS-SDK 핸드롤링 OIDC + SigV4 구현.

📖 Full pick table (cloud + local + PDF OCR + Codex OAuth + quantization + hardware tiers) → **[docs/MODEL-GUIDE.md](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/MODEL-GUIDE.md)**

---

## ❓ FAQ

### What does the plugin actually do?

노트, 폴더 또는 파일 선택: LLM은 엔티티와 개념을 추출하고 다음과 같은 링크가 있는 위키를 작성합니다 `[[bidirectional links]]` 아래 `wiki/`. 질문을 하면 그 페이지에서 인용문이 나옵니다. 원래 노트는 절대 수정되지 않습니다.

### Is my existing wiki safe across upgrades?

✅ v1.0.0부터 이전 버전과 호환됩니다. 세트 `reviewed: true` 덮어쓰기 방지를 위해 모든 페이지에서. 업그레이드는 볼트를 다시 작성하지 않으며, 볼트 사이드카를 선택하지 않는 한 PDF 변환은 기본적으로 캐시 전용입니다.

### How is this different from a RAG chatbot?

청킹, 임베딩, 벡터 데이터베이스가 없습니다. 개인화된 페이지랭크는 다음을 통해 실행됩니다 `[[wiki-link]]` 이미 유지 관리하고 있는 그래프로, 임베딩 비용이 전혀 들지 않는 멀티홉 컨텍스트를 제공합니다.

### How do I control API costs?

Use **Coarse** or **Minimal** extraction granularity for batch ingest. Files that were already ingested are skipped automatically. Auto Maintenance is **OFF** by default, and Lint shows exact counts before running fixes — nothing is charged without your approval.

### How do I cancel a running operation?

상태 표시줄을 클릭합니다(*"시작 중..."* 표시)*...* *취소하려면 클릭* 하세요) 또는 실행 `Cmd+P` / `Ctrl+P` → **현재 섭취를 취소** 합니다. 다음 배치 경계에서 깨끗하게 멈춥니다.

### Where do I get help?

버그 보고서에 대한 [GitHub 문제](https://github.com/GD4AI/obsidian-llm-wiki/issues) · 질문 및 기능 요청에 대한 [G](https://github.com/GD4AI/obsidian-llm-wiki/issues) [itHub 토론](https://github.com/GD4AI/obsidian-llm-wiki/discussions) · 개발자 콘솔 (`Ctrl+Shift+I` / `Cmd+Option+I`플러그인 로그용.

---

## 🔒 Privacy

This plugin is listed on the Obsidian Community Plugin Market and undergoes automated review for security and permissions.

- 🚫 **No backend of its own, no telemetry, no data collection.** Pure local software running inside Obsidian. The plugin operates no server and reports nothing anywhere.
- **🔐 네트워크 액세스는 옵트인이며 명시적입니다**. 당신이 설정한 서비스에 도달하기 위해서만 존재합니다: LLM 제공자, 그리고 - MinerU 문서 백엔드를 켜면 - `mineru.net`. 두 번째는 이름을 붙일 만한 예외입니다: 선택하지 않은 관할 구역에 문서를 업로드하고 보존 문구를 게시하지 않습니다. [문서가 처리되는 위치](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/PDF-OCR-GUIDE.md#-where-your-document-is-processed) 는 모든 경로와 파일이 이동하는 위치를 나열합니다[.](https://github.com/GD4AI/obsidian-llm-wiki/blob/main/docs/PDF-OCR-GUIDE.md#-where-your-document-is-processed)
- **📁 볼트 파일 액세스는** 위키 관리(노트 읽기, 페이지 생성)에만 사용됩니다 `wiki/`, 데드 링크 스캔, 중복 감지). 플러그인은 소스 파일을 수정하지 않습니다.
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

**출처에서 구축하기:** `pnpm install`, `pnpm build:dev`, `pnpm gate:1` — 마지막 명령어는 하나의 명령어로 보푸라기, 아키텍처 검사, 타입 검사, 빌드, 테스트, CSS 보푸라기를 실행합니다. `tools/dev-instrument/` 개발자 전용 측정 도구입니다: 실제 값을 실행합니다 `WikiEngine.ingestSource` 디스크의 폴더에 Obsidian 런타임이 없는 경우 작업별 토큰과 월클럭 계정을 출력합니다. 여기서 변경 로그의 성능 수치가 나옵니다. 사용자 대면 CLI는 형제자매 레포입니다 — `npm i -g karpathywiki-cli`.

## 🔭 Other projects

- **[흑요석-llm-wiki-클리](https://github.com/green-dalii/obsidian-llm-wiki-cli)** - 동일 `WikiEngine` 렌더러 없이: `npm i -g karpathywiki-cli`,그리고나서 `karpathywiki-cli ingest --sources <path> --wiki <path> --provider <id> --key <key>`.
- **[pi-shift-router](https://github.com/green-dalii/pi-shift-router)** — a task-level router for [pi-coding-agent](https://github.com/earendil-works/pi): a small judge marks each turn routine or consequential, and the tier it picks drives the model, the tools, and the fallback chain. MIT. → [shiftrouter.greenerai.top](https://shiftrouter.greenerai.top/)
- **[dsh-shift-router](https://github.com/green-dalii/dsh-shift-router)** — the same routing design for the [dsh-coding-agent](https://github.com/earendil-works/dsh) runtime. MIT.
- **[dsh-plugin-dev-skill](https://github.com/green-dalii/dsh-plugin-dev-skill)** — **[DS](https://github.com/green-dalii/dsh-plugin-dev-skill)** H 측 **[옵](https://github.com/green-dalii/dsh-plugin-dev-skill)** 시디언 플러그인 워크플로우: 작업 공간을 스캐폴딩하고**[, Red](https://github.com/green-dalii/dsh-plugin-dev-skill)** →Green 루프를 구동하며, 이 저장소가 사용하는 것과 동일한 품질 게이트를 실행하고, 릴리스 준비 상태로 남깁니다 `feat/*` 또는 `fix/*` 분점.

---

## 📜 License & Credits

Apache License, Version 2.0 — see [LICENSE](https://github.com/gd4ai/obsidian-llm-wiki/blob/HEAD/LICENSE), [NOTICE](https://github.com/gd4ai/obsidian-llm-wiki/blob/HEAD/NOTICE), and [THIRD-PARTY-NOTICES.md](https://github.com/gd4ai/obsidian-llm-wiki/blob/HEAD/THIRD-PARTY-NOTICES.md).

**Built on:**

- 💡 [Andrej Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the original concept
- 🛠️ [Obsidian Plugin API](https://docs.obsidian.md/Plugins/Getting+started/Build+a+plugin)
- [🔌](https://ai-sdk.dev/) V [ercel AI SDK v](https://ai-sdk.dev/) 7 (`@ai-sdk/openai`, `@ai-sdk/anthropic`, `@ai-sdk/openai-compatible`) 옵시디언 경유 `requestUrl`
- 🧮 [Personalized PageRank (Haveliwala 2002)](https://www-cs.stanford.edu/~taherh/papers/topic-sensitive-pagerank-tkde.pdf) and [Monte Carlo PPR (Fogaras 2005)](https://www.cs.cmu.edu/~dpelleg/download/pagerank.pdf) — retrieval algorithms

**Maintainers:** [@green-dalii](https://github.com/green-dalii) (author) · [@DocTpoint](https://github.com/DocTpoint) (co-maintainer since September 2026)

![[000.InBox/001.Obsidian/_resources/2026-12-07_Karpathy LLM Wiki/714a9f7c7419d7003030fdf567231181_MD5.svg]]
[Source](https://www.star-history.com/?repos=green-dalii%2Fobsidian-llm-wiki&type=timeline&legend=bottom-right)

[

헬스훌륭합니다.

검토통과된

](#scorecard)

대해서

카르파티의 옵시디언용 LLM 위키 구현 플러그인은 노트와 PDF를 엔티티 페이지, 콘셉트 페이지, 그래프 기반 Q&A, 로컬 우선 프라이버시와 연계된 LLM 기반 지식 베이스로 전환합니다.

세부 사항

현재 버전

1.33.0

마지막 업데이트

4일 전

창조했다

7개월 전

업데이트

90개의 릴리스

다운로드

77k

호환 가능

흑요석 1.11.4 +

플랫폼

데스크톱, 모바일

면허증.

Apache-2.0

스폰서

## 관련 플러그인

### [로컬 LLM 도우미](https://community.obsidian.md/plugins/local-llm-helper)

로컬 LLM 서버를 사용하여 노트를 보강합니다

### [코즈](https://community.obsidian.md/plugins/khoj)

당신의 디지털 두뇌를 위한 AI 개인 비서.

### [볼트 큐레이트](https://community.obsidian.md/plugins/vault-curate)

Obsidian을 위한 지역 최초의 두 번째 뇌, 데스크탑/모바일 OK, 의미 검색 · 관계 그래프 · 의미 경로 · 핫/콜드 재발견 · 강한 중국어/CJK · WebGPU 온디바이스 · API 키 없음. RAG LLM.

### [스마트 조회](https://community.obsidian.md/plugins/smart-lookup)

볼트에 대한 의미 검색. 자연어로 묻고, 정확한 단어가 실패했을 때 의미 있는 메모를 찾고, 일치하는 메모를 미리 보고, 잊혀진 아이디어를 링크, 맥락, 다음 단계로 전환합니다.

### [자체 호스팅 라이브싱크](https://community.obsidian.md/plugins/obsidian-livesync)

볼트를 자체 호스팅 서버 또는 WEBRTC에 안전하게 동기화합니다.

### [클라우디안](https://community.obsidian.md/plugins/realclaudian)

클로드 코드/코덱스 및 기타 로컬 에이전트를 금고에 AI 협력자로 영입합니다.

### [스마트 연결](https://community.obsidian.md/plugins/smart-connections)

글을 쓰면서 관련 노트와 발췌문을 찾아보세요. AI 링크 구축 부파일럿은 그래프 + 목록 보기에 관련 콘텐츠를 표시합니다. 로컬 임베딩 모델은 의미 검색을 지원합니다. 제로 설정. API 키가 없습니다.

### [빠른 노트 동기화](https://community.obsidian.md/plugins/fast-note-sync)

서버, 모바일, 웹에서 실시간으로 볼트 동기화, 누구와도 공유 가능, REST 및 MCP 통합을 지원하여 개인 AI 지식 기반을 구축할 수 있습니다.

### [ChatGPT MD](https://community.obsidian.md/plugins/chatgpt-md)

ChatGPT, OpenRouter.ai 및 Ollama를 통한 로컬 LLM을 노트에 원활하게 통합할 수 있습니다.