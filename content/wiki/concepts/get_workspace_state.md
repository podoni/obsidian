---
type: concept
created: 2026-12-08
updated: 2026-12-08
sources:
  - "[[sources/2026-12-08-도구-호출-실패-및-에이전트-중지_184b2f]]"
tags:
  - "method"
aliases:
  - "워크스페이스 상태 조회"
  - "workspace state tool"
generation_complete: true
---

# get_workspace_state

## 정의

`get_workspace_state`는 현재 워크스페이스의 상태와 열려 있는 파일 목록 등을 조회하기 위해 사용되는 도구 및 메서드이다. 에이전트가 현재 활성화된 문서의 상태를 파악하고 편집 대상을 정확히 식별하기 위해 활용된다.

## 주요 특징

- 현재 워크스페이스의 전체적인 상태를 파악할 수 있다.
- 열려 있는 파일 목록 및 활성화된 문서의 정보를 조회한다.
- 에이전트가 후속 편집 및 도구 호출 작업을 수행하기 전 대상 식별을 돕는다.

## 응용

- 에이전트 세션 내에서 작업 중인 문서의 정확한 상태와 위치를 확인하는 용도로 사용된다.
- 편집 대상을 올바르게 식별하기 위해 수차례 호출되어 시스템의 무결성을 유지하는 데 기여한다.

## 관련 개념

- [[concepts/activate_skill|activate_skill]]
- [[concepts/clear-dummy-line|clear-dummy-line]]
- [[concepts/override_system_prompt|override_system_prompt]]
- [[concepts/skill|skill]]

## 관련 엔티티

- [[entities/gemini-flash-lite-latest|gemini-flash-lite-latest]]
- [[entities/gemini-scribeselection-prompt|gemini-scribeselection-prompt]]

## 출처 언급

- "> [!tools]- Tool Execution
> 🔧 `activate_skill` name="clear-dummy-line" → success (1ms)
> 🔧 `get_workspace_state` → success (1ms)" (> [!tools]- 도구 실행
> 🔧 `activate_skill` name="clear-dummy-line" → 성공 (1ms)
> 🔧 `get_workspace_state` → 성공 (1ms)) — [[gemini-scribe/Agent-Sessions/2026-12-08 도구 호출 실패 및 에이전트 중지|2026-12-08 도구 호출 실패 및 에이전트 중지]]