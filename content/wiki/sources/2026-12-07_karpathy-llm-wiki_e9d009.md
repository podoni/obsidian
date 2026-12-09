---
type: source
created: 2026-12-09
updated: 2026-12-09
tags:
  - "clippings"
aliases:
  - "2026-12-07_Karpathy LLM Wiki"
  - "Karpathy LLM Wiki 소스 문서"
contentHash: 9579-0d7e9c4b
linkHash: 94f3-18494421
source_file: "[[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki.md]]"
generation_complete: true
---

# 2026-12-07_Karpathy LLM Wiki - 요약

## 출처

- 원본 파일: [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki.md]]
- 수집됨: 2026-12-09

## 핵심 내용

본 소스는 옵시디언(Obsidian)을 위한 오픈소스 플러그인인 [[entities/karpathy-llm-wiki|karpathy-llm-wiki]]의 공식 문서 및 소개 내용을 담고 있습니다. 이 플러그인은 안드레 카르파티(Andrej Karpathy)가 제안한 LLM 위키 아이디어를 구현한 것으로, 로컬 노트와 PDF, 이미지, 오피스 문서 등을 별도의 임베딩이나 벡터 데이터베이스 없이 LLM과 양방향 링크(wiki-link)를 활용하여 상호 연결된 지식 베이스로 자동 전환해 줍니다. 15개 이상의 LLM 제공업체를 지원하며, [[concepts/personalized-pagerank|personalized-pagerank]] 알고리즘을 통한 그래프 기반 쿼리 및 인용 기능을 제공하여 사용자의 노트 자산을 효율적으로 탐색하고 관리할 수 있도록 돕습니다. 또한 [[entities/mineru|mineru]] 백엔드와 [[concepts/bm25f|bm25f]] 기반의 렉스 패스트 패스를 결합하여 고품질의 검색 성능을 보장합니다.

## 주요 엔티티

- [[entities/karpathy-llm-wiki|karpathy-llm-wiki]]
- [[entities/mineru|mineru]]
- [[entities/2026-12-07_karpathy-llm-wiki|2026-12-07_karpathy-llm-wiki]]

## 주요 개념

- [[concepts/personalized-pagerank|personalized-pagerank]]
- [[concepts/bm25f|bm25f]]

## 주요 사항

- Karpathy LLM Wiki는 옵시디언 노트와 PDF를 LLM 기반의 양방향 연결 지식 베이스로 전환해 주는 로컬 우선 플러그인입니다.
- 벡터 데이터베이스나 외부 임베딩 모델 없이 기존의 옵시디언 [[wiki-link]] 그래프와 [[concepts/personalized-pagerank|personalized-pagerank]] 알고리즘을 결합하여 강력한 그래프 기반 검색을 수행합니다.
- 15개 이상의 LLM 제공업체와 14개 언어를 지원하며, 사용자의 기존 원본 노트는 읽기 전용으로 보호하고 생성된 위키 페이지는 별도의 wiki/ 폴더에 격리하여 관리합니다.
- [[entities/mineru|mineru]] 백엔드 통합을 통해 PDF, 이미지, 오피스 문서 등 다양한 포맷의 문서를 정교하게 수집하고 분석할 수 있습니다.
- [[concepts/bm25f|bm25f]]와 [[concepts/personalized-pagerank|personalized-pagerank]]를 활용한 5단계 검색 캐스케이드 및 내장된 Lint 기능을 통해 방대한 지식 베이스의 건강 상태와 품질을 유지합니다.

## 출처 언급

- "카르파티의 옵시디언용 LLM 위키 구현 플러그인은 노트와 PDF를 엔티티 페이지, 콘셉트 페이지, 그래프 기반 Q&A, 로컬 우선 프라이버시와 연계된 LLM 기반 지식 베이스로 전환합니다." — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki|2026-12-07_Karpathy LLM Wiki]]
- "1. 🧾 Built-in MinerU backend — PDF, images (PNG/JPG/WebP/GIF/BMP), Office (DOC/DOCX/PPT/PPTX/XLS/XLSX) — Settings → Wiki Configuration → Markdown conversion backend → MinerU online API." — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki|2026-12-07_Karpathy LLM Wiki]]
- "5. PPR 그래프 확장 - 개인화된 페이지랭크(Haveliwala 2002) [[wiki-link]] 그래프 후보 시드 세트에서 시작하는 그래프." — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki|2026-12-07_Karpathy LLM Wiki]]
- "1. Lex fast path — BM25F over every entity/concept title, aliases, summary, and body text, with per-field saturation and IDF over a real document-frequency table." — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki|2026-12-07_Karpathy LLM Wiki]]