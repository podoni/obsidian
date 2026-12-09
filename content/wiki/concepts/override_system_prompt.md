---
type: concept
created: 2026-12-08
updated: 2026-12-08
sources:
  - "[[sources/clear_dummy_line_c4c5dd]]"
tags:
  - "term"
aliases:
  - "시스템 프롬프트 오버라이드"
generation_complete: true
---

# override_system_prompt

## 정의

`override_system_prompt`는 기본 시스템 프롬프트의 적용 여부를 제어하는 설정 값입니다. 이 값이 true로 설정되지 않은 경우, 작성된 프롬프트는 세션에 적용되어 기본 시스템 프롬프트를 보완하는 역할을 합니다.

## 주요 특징

- 기본 시스템 프롬프트의 완전한 대체 여부를 결정합니다.
- 설정값이 활성화(`true`)되지 않은 경우, 사용자가 작성한 프롬프트는 기존 기본 시스템 프롬프트를 덮어쓰지 않고 보완하는 방식으로 작동합니다.
- LLM 및 에이전트 세션의 동작 방식을 세밀하게 조정하는 데 사용됩니다.

## 응용

- 사용자 정의 프롬프트가 기본 시스템 프롬프트와 충돌하지 않고 안전하게 병합되어 동작하도록 제어할 때 활용됩니다.
- 특정 세션에서 기본 시스템 프롬프트를 완전히 무시하고 새로운 지시사항만을 적용해야 하는 경우에 사용됩니다.

## 관련 개념

## 관련 엔티티

- [[clear-dummy-line|clear_dummy_line]]

## 출처 언급

- "override_system_prompt: false" (override_system_prompt: false) — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "This prompt will be applied to sessions and will supplement the default system prompt unless override_system_prompt is set to true." (이 프롬프트는 세션에 적용되며 override_system_prompt가 true로 설정되지 않은 한 기본 시스템 프롬프트를 보완합니다.) — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]