---
aliases:
tags:
---


<%*
const date = tp.date.now("YYYY-MM-DD");
if (tp.file.title.startsWith("Untitled") || tp.file.title.startsWith("제목 없음")) {
  await tp.file.rename(date + " ");
} else if (!tp.file.title.startsWith(date)) {
  await tp.file.rename(date + " " + tp.file.title);
}
-%>
# <% tp.file.title %>