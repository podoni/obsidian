---
type: concept
created: 2026-12-08
updated: 2026-12-08
generation_complete: true
type_confirmed: true
sources:
  - "[[sources/skill_303bf1]]"
  - "[[sources/clear_dummy_line_c4c5dd]]"
  - "[[sources/2026-12-08-도구-호출-실패-및-에이전트-중지_184b2f]]"
tags:
  - "product"
  - "term"
  - "method"
aliases:
  - "불필요한 라인 제거 지침"
  - "clear-dummy-line 스킬"
  - "clear_dummy_line"
---

# clear-dummy-line

## 설명

clear-dummy-line은 문서의 불필요한 라인과 공백을 정돈하기 위해 고안된 제품 및 스킬 파일이자 문서 정리 작업을 자동화하기 위한 AI 프롬프트이다. 문서 내 제목의 불필요한 날짜 제거, 헤딩 이후의 과도한 줄바꿈 제거, 광고 및 댓글 성격의 텍스트 삭제 등을 수행하는 가이드라인 역할을 한다. 기본적으로 세션에 적용되며 [[concepts/override_system_prompt|override_system_prompt]]가 true로 설정되지 않는 한 기본 시스템 프롬프트를 보완하는 용도로 사용된다. 본 세션에서는 사용자가 `/clear-dummy-line` 명령어를 입력할 때 호출되어, GTA 6 전투 기술 문서 등의 서식을 최적화하고 불필요한 레이아웃 간격을 줄이는 규칙들을 적용하는 데 핵심적인 역할을 수행했다. [[concepts/날짜-제거|날짜 제거]], [[concepts/줄바꿈-제거|줄바꿈 제거]], [[concepts/링크-제거|링크 제거]] 등의 개념을 활용하여 텍스트 데이터의 품질을 높이고 정제 작업을 자동화하는 데 기여하며, 문서 편집 도구와 유기적으로 연계되어 일관된 형태의 깔끔한 문서를 생성하도록 돕는다.

## 관련 개념

- [[concepts/날짜-제거|날짜 제거]]
- [[concepts/줄바꿈-제거|줄바꿈 제거]]
- [[concepts/링크-제거|링크 제거]]
- [[concepts/override_system_prompt|override_system_prompt]]
- [[concepts/activate_skill|activate_skill]]

## 관련 엔티티

- [[entities/gemini-scribeselection-prompt|gemini-scribe/selection-prompt]]
- [[entities/kane|kane]]
- [[entities/gemini-flash-lite-latest|gemini-flash-lite-latest]]

## 출처 언급

- "name: clear_dummy_line" (name: clear_dummy_line) — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "This prompt will be applied to sessions and will supplement the default system prompt unless override_system_prompt is set to true." (이 프롬프트는 세션에 적용되며 override_system_prompt가 true로 설정되지 않은 한 기본 시스템 프롬프트를 보완합니다.) — [[gemini-scribe/Prompts/clear_dummy_line|clear_dummy_line]]
- "name: clear-dummy-line" (이름: clear-dummy-line) — [[gemini-scribe/Skills/clear-dummy-line/SKILL|SKILL]]
- "# 불필요한 라인 제거 지침" (# 불필요한 라인 제거 지침) — [[gemini-scribe/Skills/clear-dummy-line/SKILL|SKILL]]
- "> [!user]+
> [Current date and time: 2026-12-08T10:26:42.452+09:00]
> 
> /clear-dummy-line" (> [!user]+
> [현재 날짜 및 시간: 2026-12-08T10:26:42.452+09:00]
> 
> /clear-dummy-line) — [[gemini-scribe/Agent-Sessions/2026-12-08 도구 호출 실패 및 에이전트 중지|2026-12-08 도구 호출 실패 및 에이전트 중지]]