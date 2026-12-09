---
type: concept
created: 2026-12-08
updated: 2026-12-08
sources:
  - "[[sources/2026-12-07-obsidian-필수-플러그인-줄바꿈-정리_940ab0]]"
tags:
  - "term"
aliases:
  - "Front Matter"
  - "프런트매터"
  - "메타데이터 영역"
generation_complete: true
---

# frontmatter

## 정의

마크다운 문서 상단에 YAML 형식으로 작성되어 문서의 태그, 생성일, 발행 여부 등의 메타데이터를 정의하는 영역입니다.

## 주요 특징

- 마크다운 파일의 가장 첫 부분에 3개의 하이픈(`---`)으로 시작하고 끝나는 블록 형태로 위치합니다.
- YAML 구문을 사용하여 키-값(Key-Value) 쌍으로 데이터를 구조화합니다.
- 문서의 태그(`tags`), 생성일(`created`), 발행 여부(`publish`) 등 다양한 속성을 지정하는 데 사용됩니다.
- 프로그램이나 플러그인이 문서를 파싱하고 색인화하거나 속성을 제어하는 기준 정보를 제공합니다.

## 응용

- 각 플러그인 노트에 `obsidian` 태그 및 `publish: false` 속성을 일괄적으로 추가하거나 수정하는 작업에 활용됩니다.
- 문서 관리 자동화 및 노트의 상태(발행 여부, 생성 일자 등)를 체계적으로 추적하는 데 사용됩니다.

## 관련 개념

- [[notebook-navigator|notebook-navigator]]
- [[concepts/spaced-repetition|spaced-repetition]]

## 관련 엔티티

- [[wiki/concepts/outliner|Outliner]]
- [[entities/various-complements|Various Complements]]
- [[entities/editing-toolbar|Editing Toolbar]]
- [[wiki/concepts/templater|templater]]

## 출처 언급

- "각 파일에 tags 에 obisidan 을 추가해줘" — [[gemini-scribe/Agent-Sessions/2026-12-07 Obsidian 필수 플러그인 줄바꿈 정리|2026-12-07 Obsidian 필수 플러그인 줄바꿈 정리]]
- "000.InBox/001.Obsidian/001.02.Plugin 폴더 내의 모든 노트 프론트매트 속성 `publish` 값을 `false`로 일괄 변경 완료했습니다." — [[gemini-scribe/Agent-Sessions/2026-12-07 Obsidian 필수 플러그인 줄바꿈 정리|2026-12-07 Obsidian 필수 플러그인 줄바꿈 정리]]