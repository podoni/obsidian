---
type: concept
created: 2026-12-08
updated: 2026-12-08
sources:
  - "[[sources/2026-12-08_karpathy-llm-wiki_86aed1]]"
tags:
  - "term"
aliases:
  - "위키링크"
generation_complete: true
---

# wiki-link

## 정의

wiki-link는 옵시디언 및 마크다운 기반 위키 시스템에서 문서 간을 양방향으로 연결하기 위해 사용하는 구문(`[[문서이름]]`)입니다. 외부 벡터 데이터베이스나 임베딩 없이도 지식 간의 연관 관계를 직관적으로 파악할 수 있도록 돕는 핵심 링크 구조입니다.

## 주요 특징

- 양방향 문서 연결: `[[문서이름]]` 구문을 사용하여 문서와 문서를 상호 연결합니다.
- 지식 그래프 구축: 사용자가 직접 수동으로 관리하거나 플러그인이 자동으로 생성하는 링크들이 모여 지식 그래프의 노드와 엣지 역할을 수행합니다.
- 알고리즘 기반 맥락 추출: 개인화 페이지랭크(PPR) 및 몬테카를로 무작위 탐색 알고리즘 등이 이 링크 네트워크 위에서 작동하여 다중 홉(multi-hop) 맥락을 효과적으로 추출합니다.

## 응용

- 개인 노트 및 지식 관리 시스템(PKM)에서 문서 간의 유기적 연결
- 외부 임베딩 없이 그래프 구조만을 활용한 LLM 위키 및 지식 탐색 시스템 구축
- 복잡한 다중 홉(multi-hop) 추론 및 맥락 확장

## 관련 개념

## 관련 엔티티

- [[entities/obsidian|Obsidian]]

## 출처 언급

- "Obsidian's native Graph View renders your [[wiki-link]] graph — built in, zero extra bundle size." (옵시디언의 기본 그래프 뷰는 [[wiki-link]] 그래프를 렌더링합니다. 내장되어 있으며 추가 번들 크기가 전혀 없습니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]