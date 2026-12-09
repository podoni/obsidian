---
type: source
created: 2026-12-08
updated: 2026-12-08
tags:
  - "other"
aliases:
  - "Instructions for the AI"
  - "clear_dummy_line 프롬프트 가이드"
contentHash: 297-f0184a45
linkHash: 297-f0184a45
source_file: "[[gemini-scribe/Prompts/clear_dummy_line.md]]"
generation_complete: true
---

# Instructions for the AI - 요약

## 출처

- 원본 파일: [[gemini-scribe/Prompts/clear_dummy_line.md]]
- 수집됨: 2026-12-08

## 핵심 내용

본 소스 파일은 AI 프롬프트 작성 및 설정에 관한 가이드라인을 제공합니다. 특히 문서 정리 작업을 자동화하기 위한 [[clear-dummy-line|clear_dummy_line]] 프롬프트의 지시사항을 정의하며, 제목에서 날짜를 제거하고, 헤딩 다음의 줄바꿈을 없애며, 불필요한 링크를 삭제하는 역할을 수행합니다. 또한 이 프롬프트는 [[concepts/override_system_prompt|override_system_prompt]] 설정에 따라 기본 시스템 프롬프트를 보완하는 세션 프롬프트로 작동하거나, [[entities/gemini-scribeselection-prompt|gemini-scribeselection-prompt]] 태그를 추가하여 선택된 텍스트에 적용되는 셀렉션 프롬프트로 전환될 수 있습니다.

## 주요 엔티티

- [[entities/gemini-scribeselection-prompt|gemini-scribeselection-prompt]]

## 주요 개념

- [[clear-dummy-line|clear_dummy_line]]
- [[concepts/override_system_prompt|override_system_prompt]]

## 주요 사항

- [[clear-dummy-line|clear_dummy_line]] 프롬프트는 제목의 날짜 제거, 헤딩 다음 줄바꿈 제거, 불필요한 링크 삭제를 수행합니다.
- 태그에 `gemini-scribe/selection-prompt`를 추가하여 우클릭 메뉴에서 선택된 텍스트에 적용되는 셀렉션 프롬프트로 전환할 수 있습니다.
- `{{selection}}` 구문을 사용하여 선택된 텍스트가 삽입될 위치를 지정할 수 있습니다.
- [[concepts/override_system_prompt|override_system_prompt]] 설정에 따라 기본 시스템 프롬프트와의 상호작용 방식이 결정됩니다.

## 출처 언급

- "To make this a selection prompt, add "gemini-scribe/selection-prompt" to the tags above." — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "It will then appear in the right-click "Apply prompt..." menu and no longer in the session prompt dropdown." — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "name: clear_dummy_line" — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "This prompt will be applied to sessions and will supplement the default system prompt unless override_system_prompt is set to true." — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "override_system_prompt: false" — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]