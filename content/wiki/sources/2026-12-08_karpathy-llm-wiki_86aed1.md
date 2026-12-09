---
type: source
created: 2026-12-08
updated: 2026-12-08
tags:
  - "other"
aliases:
  - "2026-12-08_Karpathy LLM Wiki"
  - "Karpathy LLM Wiki Source Note"
contentHash: a9b9-122d64bb
linkHash: a3e2-9f8946d5
source_file: "[[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki.md]]"
generation_complete: true
---

# 2026-12-08_Karpathy LLM Wiki - 요약

## 출처

- 원본 파일: [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki.md]]
- 수집됨: 2026-12-08

## 핵심 내용

본 문서는 [[entities/obsidian|obsidian]]을 위한 오픈소스 플러그인인 [[entities/karpathy-llm-wiki|karpathy-llm-wiki]]의 구현 내용과 주요 기능을 소개하는 클리핑 자료입니다. 이 플러그인은 안드레이 카파시(Andrej Karpathy)가 제안한 [[entities/karpathy-llm-wiki|llm-wiki]] 개념을 구현하여, 사용자의 로컬 노트와 PDF, 이미지, 오피스 문서 등을 임베딩이나 별도의 외부 백엔드 없이 연결된 지식 베이스로 자동 변환해 줍니다. 특히 [[concepts/wiki-link|wiki-link]] 그래프 구조를 활용한 5단계 개인화 페이지랭크([[concepts/personalized-pagerank|personalized-pagerank]]) 기반 검색과 15개 이상의 LLM 프로바이더 지원, 그리고 [[entities/obsidian|obsidian]]의 기본 [[entities/obsidian|Graph View]]와의 연동을 통해 로컬 프라이버시를 유지하면서도 효과적인 지식 탐색과 관리를 제공합니다. 전통적인 [[concepts/rag|rag]] 방식의 청크 분할 한계를 극복하고 그래프 탐색을 통해 거대 언어 모델이 전체 지식 네트워크를 추론할 수 있도록 돕습니다.

## 주요 엔티티

- [[entities/karpathy-llm-wiki|karpathy-llm-wiki]]
- [[entities/obsidian|obsidian]]
- [[entities/mineru|mineru]]
- [[entities/ollama|ollama]]
- [[entities/lm-studio|lm-studio]]
- [[entities/2026-12-08_karpathy-llm-wiki|2026-12-08_karpathy-llm-wiki]]

## 주요 개념

- [[entities/karpathy-llm-wiki|llm-wiki]]
- [[concepts/rag|rag]]
- [[concepts/wiki-link|wiki-link]]
- [[concepts/personalized-pagerank|personalized-pagerank]]
- [[concepts/bm25f|bm25f]]
- [[concepts/codex-oauth|codex-oauth]]

## 주요 사항

- [[entities/karpathy-llm-wiki|karpathy-llm-wiki]]는 [[entities/obsidian|obsidian]] 내에서 작동하며 로컬 노트와 PDF를 연결된 지식 베이스로 자동 변환해 주는 임베딩 없는 오픈소스 플러그인입니다.
- 임베딩 모델이나 벡터 데이터베이스, 파이썬 런타임 등의 외부 종속성이 전혀 없으며 15개 이상의 다양한 LLM 프로바이더를 지원합니다.
- 기존 [[concepts/rag|rag]] 방식의 청크 분할 한계를 극복하기 위해 [[entities/obsidian|obsidian]]의 [[concepts/wiki-link|wiki-link]] 그래프와 5단계 개인화 페이지랭크([[concepts/personalized-pagerank|personalized-pagerank]]) 알고리즘을 활용한 검색 및 쿼리 시스템을 제공합니다.
- 사용자의 기존 원본 노트는 읽기 전용으로 엄격하게 보호되며, 모든 생성된 위키 페이지와 소스 요약은 지정된 wiki/ 폴더 내에 안전하게 저장됩니다.
- [[entities/mineru|mineru]] 백엔드 통합 및 클라우드 프로바이더의 네이티브 PDF 기능을 통해 마크다운 변환과 이미지 및 오피스 문서 인식을 원스톱으로 처리할 수 있습니다.

## 출처 언급

- "Karpathy's LLM Wiki implementation plugin for Obsidian - turns notes and PDFs into a linked, LLM-powered knowledge base with entity pages, concept pages, graph-powered Q&A, and local-first privacy." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "An Obsidian plugin that turns your notes and documents into a connected, queryable knowledge base — the Karpathy LLM Wiki idea, built into the editor where you already write." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Obsidian is the runtime. No terminal, no separate app, no Docker, no Python. Install from Community Plugins, click Ingest, and the wiki lives in your vault from the first second." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Obsidian's native Graph View renders your [[wiki-link]] graph — built in, zero extra bundle size." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Settings -> Wiki Configuration -> Markdown conversion backend -> MinerU online API. Powered by MinerU's Precise parser." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "MinerU multi-format backend — what used to be a separate CLI/UI step is a built-in plugin switch" — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "PDF, images (PNG/JPG/WebP/GIF/BMP), Office (DOC/DOCX/PPT/PPTX/XLS/XLSX) | Settings → Wiki Configuration → Markdown conversion backend → MinerU online API." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Use the MinerU Extractor online service for a quick manual UI without wiring up an API token." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Ollama or LM Studio keep the whole call on your machine." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Ollama, LM Studio, OpenRouter, custom endpoint — out of the box." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Karpathy's argument against RAG is that chunking breaks the LLM's ability to reason across your whole knowledge graph — and that argument holds up in practice." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Most AI search plugins fragment your notes into chunks and embed them in a vector DB. We don't." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "The graph signal is already there — every [[wiki-link]] is a hand-curated 'these are related' edge" — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "Personalized PageRank (Haveliwala 2002) over the [[wiki-link]] graph starting from the candidate seed set." — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]