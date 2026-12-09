---
type: entity
created: 2026-12-08
updated: 2026-12-08
sources:
  - "[[sources/clear_dummy_line_c4c5dd]]"
tags:
  - "other"
aliases:
  - "gemini-scribe/selection-prompt"
  - "selection-prompt"
generation_complete: true
---

# gemini-scribe/selection-prompt

## 설명

`gemini-scribe/selection-prompt`는 프롬프트를 사용자가 선택한 텍스트에 직접 적용할 수 있도록 설정하는 태그입니다. 이 태그를 추가하면 세션 프롬프트 드롭다운 메뉴 대신 마우스 우클릭의 'Apply prompt...' 메뉴에 해당 프롬프트가 표시됩니다. 사용자는 템플릿 내에서 `{{selection}}` 변수를 사용하여 선택된 텍스트가 배치될 위치를 유연하게 지정할 수 있습니다. 이 기능은 관련 개념인 [[clear_dummy_line]] 및 [[override_system_prompt]]와 함께 사용되어 프롬프트 동작을 세밀하게 제어합니다.

## 관련 엔티티

- [[clear-dummy-line|clear_dummy_line]]

## 관련 개념

- [[concepts/override_system_prompt|override_system_prompt]]

## 출처 언급

- "To make this a selection prompt, add "gemini-scribe/selection-prompt" to the tags above." (선택 프롬프트로 만들려면 위 태그에 "gemini-scribe/selection-prompt"를 추가하세요.) — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "It will then appear in the right-click "Apply prompt..." menu and no longer in the session prompt dropdown." (그러면 우클릭 "Apply prompt..." 메뉴에 나타나며 더 이상 세션 프롬프트 드롭다운에 나타나지 않습니다.) — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]