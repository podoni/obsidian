---
name: clear_dummy_line
description: 불필요한 라인 정리
version: 1
override_system_prompt: false
tags:
  - category
  - type
  - gemini-scribe/selection-prompt
---

# Instructions for the AI

제목에 날짜(YYYY-MM-DD_)를 제거하고 Heading 다음에 오는 줄바꿈을 제거하고 불필요한 링크는 없애줘

## Tips:
- Be specific about the desired behavior
- Include examples if helpful
- Consider the context this will be used in

## Example Usage:
This prompt will be applied to sessions and will supplement the default system prompt unless override_system_prompt is set to true.

## Using this prompt on selected text instead:
To make this a selection prompt, add "gemini-scribe/selection-prompt" to the tags above. It will then appear in the right-click "Apply prompt..." menu and no longer in the session prompt dropdown. Use {{selection}} to mark where the selected text goes.