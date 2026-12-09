---
title: Quartz Css
aliases:
tags:
  - quartz
  - obsidian
type:
status: inbox
created: 2026-12-09
source:
related:
publish:
---
# Quartz Css

```css
@use "./variables.scss" as *;

// put your custom CSS here!
// 전체 페이지 최대 폭 확대 (기본: 약 1500px)
.page {
  max-width: 100% !important;
}

html,
body,
.markdown-preview-view {
  --line-width: 100% !important;
  --max-width: 100% !important;
  --content-margin-start: 0px !important;
  --content-line-width: 100% !important;
}
```