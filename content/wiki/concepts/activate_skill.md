---
type: concept
created: 2026-12-08
updated: 2026-12-08
sources:
  - "[[sources/2026-12-08-도구-호출-실패-및-에이전트-중지_184b2f]]"
tags:
  - "method"
aliases:
  - "스킬 활성화"
generation_complete: true
---

# activate_skill

## 정의

`activate_skill`은 에이전트가 특정 스킬을 호출하여 활성화하기 위해 사용하는 도구 기능이다. 세션 내에서 특정 명령어(예: `/clear_dummy_line`)를 처리하는 과정에서 스킬을 불러오고 관련 지침을 로드하는 데 사용된다.

## 주요 특징

- 에이전트가 외부 스킬을 동적으로 호출하고 활성화할 수 있는 도구 기능을 제공한다.
- 초기 호출 시 올바르지 않은 스킬 이름이나 경로로 인해 오류를 발생시킬 수 있다.
- 올바른 스킬 이름이 전달되면 정상적으로 실행되어 불필요한 라인 제거 지침 등 필요한 지침을 불러온다.

## 응용

- 에이전트 작업 중 사용자 명령어에 대응하는 특정 스킬 및 지침을 세션에 로드할 때 활용된다.
- 시스템의 확장성을 높이기 위해 동적으로 기능을 활성화하는 상황에서 사용된다.

## 관련 개념

- [[concepts/clear-dummy-line|clear-dummy-line]]
- [[concepts/get_workspace_state|get_workspace_state]]
- [[concepts/override_system_prompt|override_system_prompt]]
- [[concepts/skill|skill]]

## 관련 엔티티

- [[entities/gemini-flash-lite-latest|gemini-flash-lite-latest]]
- [[entities/kane|kane]]
- [[entities/gemini-scribeselection-prompt|gemini-scribeselection-prompt]]

## 출처 언급

- "> [!tools]- Tool Execution
> 🔧 `activate_skill` name="clear_dummy_line" → error: Skill "clear_dummy_line" not found (1ms)" (> [!tools]- 도구 실행
> 🔧 `activate_skill` name="clear_dummy_line" → 오류: 스킬 "clear_dummy_line"을 찾을 수 없음 (1ms)) — [[gemini-scribe/Agent-Sessions/2026-12-08 도구 호출 실패 및 에이전트 중지|2026-12-08 도구 호출 실패 및 에이전트 중지]]