---
type: concept
created: 2026-12-08
updated: 2026-12-09
generation_complete: true
sources:
  - "[[sources/2026-12-08_karpathy-llm-wiki_86aed1]]"
  - "[[sources/2026-12-08_옵시디언-llm-wiki-+-클로드로-나만의-ai-브레인-만들기-26년-9월-최신_1e72e5]]"
  - "[[sources/2026-12-07_local-llm-helper_8a5d10]]"
tags:
  - "method"
aliases:
  - "검색 증강 생성"
  - "Retrieval-Augmented Generation"
---

# RAG

## 설명

RAG(검색 증강 생성)는 사용자가 질문을 던졌을 때 외부 문서나 코퍼스에서 관련 조각을 검색하여 대규모 언어 모델(LLM)의 프롬프트 컨텍스트로 주입하는 전통적인 정보 검색 및 생성 기법입니다. 매번 원본 데이터를 일일이 검색하고 문서를 작은 청크 단위로 분할하여 관리하는 특징이 있으며, [[entities/local-llm-helper|Local LLM Helper]] 같은 도구에서는 임베딩 모델을 이용해 노트를 색인화하고 의미 기반 검색을 수행하여 금고 전반에 걸친 질의응답을 지원합니다. 그러나 이러한 전통적인 방식은 문서 간의 복잡한 맥락이나 지식 그래프 전체를 아우르는 LLM의 심층적인 추론 능력을 저해할 수 있다는 비판을 받기도 합니다. 사전에 원본을 구조화된 위키 문주로 요약·저장해 두는 LLM 위키 방식과 대비되는 개념으로 자주 언급됩니다.

## 관련 개념

## 관련 엔티티

- [[entities/karpathy-llm-wiki|Karpathy LLM Wiki]]
- [[entities/obsidian|Obsidian]]
- [[entities/mineru|MinerU]]
- [[entities/2026-12-07-obsidian-필수-플러그인-줄바꿈-정리|2026-12-07-obsidian-필수-플러그인-줄바꿈-정리]]

## 정의

RAG(검색 증강 생성)는 외부 문서나 코퍼스에서 관련 조각을 검색하여 대규모 언어 모델(LLM)의 프롬프트에 주입하는 전통적인 정보 검색 및 생성 기법입니다.

## 주요 특징

- 문서를 작은 청크 단위로 분할하여 관리합니다.
- 벡터 데이터베이스와 임베딩 모델을 활용하여 유사도를 계산하고 관련 문서를 탐색합니다.
- 전통적인 방식은 문서 간의 복잡한 맥락이나 지식 그래프 전체를 아우르는 LLM의 심층적인 추론 능력을 저해할 수 있다는 비판을 받기도 합니다.

## 응용

- 외부 지식을 참조하여 LLM의 환각(Hallucination) 현상을 줄이고 최신 정보나 사내 문서 기반의 답변을 생성하는 데 활용됩니다.

## 출처 언급

- "Karpathy's argument against RAG is that chunking breaks the LLM's ability to reason across your whole knowledge graph — and that argument holds up in practice." (RAG에 반대하는 카파시의 주장은 청킹이 전체 지식 그래프에 걸쳐 LLM이 추론하는 능력을 깨뜨린다는 것이며, 그 주장은 실제로 타당합니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "이 개념이 등장하기 전에는 레그라는 기술이 있었습니다." (이 개념이 등장하기 전에는 RAG라는 기술이 있었습니다.) — [[000.InBox/Clippings/AI/2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)|2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)]]
- "이 레그는 계속 질문을 할 때마다 원본 데이터를 참조를 하게 됩니다." (이 RAG 기술은 질문할 때마다 원본 데이터를 직접 참조합니다.) — [[000.InBox/Clippings/AI/2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)|2026-12-08_옵시디언 LLM Wiki + 클로드로 나만의 AI 브레인 만들기 (26년 9월 최신)]]
- "의미 검색, 관련 노트, RAG 채팅을 위해 임베딩 모델도 설치합니다:" (의미 검색, 관련 노트, RAG 채팅을 위해 임베딩 모델도 설치합니다:) — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Local LLM Helper|2026-12-07_Local LLM Helper]]
- "레이더는 임베딩 인덱스가 필요하지 않습니다. RAG 채팅 및 관련 노트를 사용하려면 노트를 실행합니다:임베딩 모델을 구성한 후 RA G에 대한 인덱스 노트 를 한 번 작성합니다." (레이더는 임베딩 인덱스가 필요하지 않습니다. RAG 채팅 및 관련 노트를 사용하려면 노트를 실행합니다:임베딩 모델을 구성한 후 RA G에 대한 인덱스 노트 를 한 번 작성합니다.) — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Local LLM Helper|2026-12-07_Local LLM Helper]]