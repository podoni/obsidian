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
  - "Best Matching 25 Fields"
---

# BM25F

## 설명

BM25F는 Karpathy LLM Wiki의 5단계 검색 캐스케이드 중 첫 번째 단계인 '렉스 패스트 패스(Lex fast path)'에서 사용되는 본문 인식형 어휘 점수 산정 방법입니다. 문서의 제목, 별칭(aliases), 요약, 본문 텍스트 등 여러 필드를 독립적으로 분석하고 가중치와 필드별 포화도, 실제 문서 빈도(IDF) 표를 복합적으로 평가하여 텍스트 유사도를 계산합니다. 이 방식은 별도의 대규모 언어 모델(LLM) 호출 없이 로컬에서 즉시 실행되어 비용을 절감하며, 프로젝트 내에서 검색 재현율을 크게 향상시킨 핵심 텍스트 스코어링 메커니즘으로 기능합니다. 대량의 노트 중에서 관련도가 높은 후보를 빠르고 정확하게 선별하는 전처리 단계로 활용됩니다.

## 관련 개념

- [[concepts/personalized-pagerank|Personalized PageRank]]

## 관련 엔티티

## 정의

BM25F는 엔티티와 개념의 제목, 별칭, 요약문, 본문 텍스트 등 여러 필드를 가중치에 따라 복합적으로 평가하여 텍스트 유사도를 계산하는 본문 인식형 어휘 검색 방식입니다.

## 주요 특징

- 다중 필드 평가: 문서 내의 여러 필드(제목, 본문, 메타데이터 등)를 독립적으로 분석하고 가중치를 적용하여 관련성을 평가합니다.
- 빠른 경로(Fast Path) 수행: 별도의 대규모 언어 모델(LLM) 호출 없이도 신속하게 동작하여, 대량의 노트 중에서 관련도가 높은 후보를 정확하게 선별합니다.
- 어휘 기반 검색: 전통적인 BM25 알고리즘을 확장하여 구조화된 문서 검색에 최적화되어 있습니다.

## 응용

- 지식 베이스 및 위키 시스템 내에서 키워드 기반의 관련 문서 및 후보군 검색
- 대규모 텍스트 데이터에서 빠른 초기 후보 필터링을 위한 검색 파이프라인의 전처리 단계

## 출처 언급

- "Body-aware lexical scoring — the fast path scores title, aliases, summary, and body text with BM25F, so the longest text on a page reaches the scorer." (본문 인식형 어휘 점수 산정 — 빠른 경로는 BM25F를 사용하여 제목, 별칭, 요약 및 본문 텍스트의 점수를 매기므로, 페이지의 가장 긴 텍스트도 스코어러에 도달합니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "1. Lex fast path — BM25F over every entity/concept title, aliases, summary, and body text, with per-field saturation and IDF over a real document-frequency table." (1. 렉스 패스트 패스 — 모든 엔티티/콘셉트 제목, 별칭, 요약, 본문에 대한 BM25F 적용.) — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki|2026-12-07_Karpathy LLM Wiki]]