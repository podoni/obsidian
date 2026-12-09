---
type: concept
created: 2026-12-08
updated: 2026-12-09
generation_complete: true
sources:
  - "[[sources/2026-12-08_karpathy-llm-wiki_86aed1]]"
  - "[[sources/2026-12-07_karpathy-llm-wiki_e9d009]]"
tags:
  - "method"
aliases:
  - "PPR"
  - "Monte Carlo PPR"
  - "Personalized PageRank"
---

# Personalized PageRank

## 설명

Personalized PageRank(PPR)는 지식 그래프 상에서 사용자 쿼리 및 시드 노드 집합을 기반으로 다중 홉 맥락을 탐색하기 위해 사용되는 핵심 그래프 탐색 알고리즘입니다. 전통적인 벡터 임베딩 방식 대신 노드 간의 수동 및 자동 위키 링크를 활용하여 문맥 파악의 정확도를 높여줍니다. 몬테카를로 방식을 적용하여 3,000회의 무작위 산책(random walk)과 각 50단계의 연산을 수행하며, 데드엔드 규칙(Haveliwala 2002)을 적용합니다. 이 연산 비용은 문서 수에 구애받지 않고 일정한 확장 지연 시간을 유지하므로 대규모 볼트에서도 고정된 성능을 보장하며, 순수 kNN 기준선보다 우수한 검색 재현율(recall) 성능을 제공합니다.

## 관련 개념

- [[concepts/wiki-link|wiki-link]]
- [[concepts/rag|RAG]]

## 관련 엔티티

- [[entities/karpathy-llm-wiki|Karpathy LLM Wiki]]
- [[entities/클로드-코드|클로드-코드]]

## 정의

Personalized PageRank(PPR)는 지식 그래프 상에서 사용자 쿼리 및 시드 노드 집합을 기반으로 다중 홉 맥락을 탐색하기 위해 사용되는 그래프 알고리즘입니다. 전통적인 벡터 임베딩 방식 대신 노트 간의 수동 및 자동 위키 링크를 활용하여 문맥 파악의 정확도를 높여줍니다.

## 주요 특징

- 지식 그래프 상에서 사용자 쿼리 및 시드 노드 집합을 기반으로 다중 홉 맥락을 탐색합니다.
- 몬테카를로 방식을 적용하여 3,000회의 무작위 산책(random walk)과 각 50단계의 연산을 수행합니다.
- 문서 수에 구애받지 않고 일정한 성능으로 그래프 확장 및 관련 정보 탐색을 수행할 수 있습니다.
- 전통적인 벡터 임베딩 방식 대신 노드 간의 수동 및 자동 위키 링크를 활용합니다.

## 응용

- 지식 그래프 기반의 정보 검색 및 관련 문서 탐색
- 대규모 문서 네트워크에서의 다중 홉 맥락 파악 및 연관 정보 확장
- RAG 시스템의 검색 성능 및 정확도 향상

## 출처 언급

- "Personalized PageRank (Haveliwala 2002) over the [[wiki-link]] graph starting from the candidate seed set." (후보 시드 집합에서 출발하여 [[wiki-link]] 그래프 위에서 수행되는 Personalized PageRank(Haveliwala 2002) 알고리즘입니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]