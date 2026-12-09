---
type: entity
created: 2026-12-08
updated: 2026-12-09
generation_complete: true
sources:
  - "[[sources/2026-12-08_karpathy-llm-wiki_86aed1]]"
  - "[[sources/2026-12-08_옵시디언-llm-wiki-+-클로드로-나만의-ai-브레인-만들기-26년-9월-최신_1e72e5]]"
  - "[[sources/2026-12-07_karpathy-llm-wiki_e9d009]]"
tags:
  - "event"
  - "term"
  - "field"
  - "product"
aliases:
  - "LLM Wiki"
  - "LLM 위키"
  - "2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)"
---

# Karpathy LLM Wiki

## 설명

Karpathy LLM Wiki는 안드레이 카파시(Andrej Karpathy)가 제안한 지식 관리 개념을 기반으로, 사용자의 노트와 PDF 등의 문서를 상호 연결된 위키 페이지 형태로 자동 구축해 주는 옵시디언 전용 커뮤니티 플러그인 및 개인 지식 시스템입니다. 전통적인 RAG 방식의 청크 분할 및 임베딩이 전체 지식 네트워크에 대한 LLM의 추론 능력을 저하한다는 문제의식에서 출발하여, 매번 원본 문서를 검색하는 대신 AI가 원본 데이터인 1층 로우 데이터를 직접 읽고 구조화된 2층 위키 페이지와 3층 운영 규칙(`CLAUDE.md`)을 스스로 생성 및 유지보수하도록 설계되었습니다. 

터미널이나 파이썬 런타임 없이 옵시디언 내부에서 직접 구동되며, 임베딩 모델이나 별도의 벡터 데이터베이스 없이 14개 언어와 15개 이상의 상용 및 로컬 LLM 프로바이더를 지원하여 로컬 우선 프라이버시를 보장합니다. [[Personalized PageRank|Personalized PageRank(PPR)]] 캐스케이드와 몬테카를로 방식을 기존의 [[wiki-link]] 그래프와 결합하여 강력한 그래프 기반 검색 및 Q&A를 수행하며, [[MinerU]] 멀티포맷 백엔드 통합을 통해 Markdown, PDF, 이미지, Office 문서(DOCX/PPTX/XLSX) 등 다양한 형식을 지원합니다. 옵시디언의 네이티브 [[Obsidian Graph View]]와의 연동을 제공하여 파편화된 메모를 구조화된 엔티티 및 개념 페이지로 변환할 수 있으며, '넣기', '찾기', '정비'라는 세 가지 핵심 동작을 통해 지식이 쌓일수록 더욱 똑똑해지는 지식 생태계를 구축합니다. 사용자는 옵시디언 내에서 터미널 플러그인이나 클로디언 플러그인을 활용하여 클로드 코드를 직접 구동할 수 있으며, 옵시디언 웹클리퍼를 통해 손쉽게 자료를 수집하고 [[Obsidian]] 환경 내에서 지식 베이스를 체계적으로 관리할 수 있습니다.

## 관련 엔티티

- [[entities/obsidian|Obsidian]]
- [[entities/karpathy-llm-wiki|Karpathy LLM Wiki]]
- [[entities/mineru|MinerU]]

## 관련 개념

- [[concepts/wiki-link|wiki-link]]

## 출처 언급

- "Karpathy's LLM Wiki implementation plugin for Obsidian - turns notes and PDFs into a linked, LLM-powered knowledge base with entity pages, concept pages, graph-powered Q&A, and local-first privacy." (옵시디언용 카파시 LLM 위키 구현 플러그인은 노트와 PDF를 엔티티 페이지, 개념 페이지, 그래프 기반 Q&A, 로컬 우선 프라이버시를 갖춘 연결된 LLM 기반 지식 베이스로 변환합니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "An Obsidian plugin that turns your notes and documents into a connected, queryable knowledge base — the Karpathy LLM Wiki idea, built into the editor where you already write." (노트와 문서를 연결되고 쿼리 가능한 지식 베이스로 전환해 주는 옵시디언 플러그인으로, 사용자가 이미 글을 쓰고 있는 편집기에 카파시 LLM 위키 아이디어를 구현했습니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "카르파티의 옵시디언용 LLM 위키 구현 플러그인은 노트와 PDF를 엔티티 페이지, 콘셉트 페이지, 그래프 기반 Q&A, 로컬 우선 프라이버시와 연계된 LLM 기반 지식 베이스로 전환합니다." (Karpathy's LLM Wiki implementation plugin for Obsidian turns notes and PDFs into a linked, LLM-powered knowledge base with entity pages, concept pages, graph-powered Q&A, and local-first privacy.) — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki|2026-12-07_Karpathy LLM Wiki]]
- "LLM 위키란?" (LLM 위키란 무엇인가?) — [[000.InBox/Clippings/AI/2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)|2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)]]
- "AI가 내 지식을 직접 읽고 정리하고 유지하는 개인 지식 시스템이에요." (AI가 내 지식을 직접 읽고 정리하며 유지보수하는 개인 지식 시스템입니다.) — [[000.InBox/Clippings/AI/2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)|2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)]]