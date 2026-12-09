<%*
// 1. 제목 입력받기
const input = await tp.system.prompt("노트 제목을 입력하세요");
if (!input || !input.trim()) {
  new Notice("제목이 입력되지 않아 취소되었습니다.");
  return;
}

// 2. 파일명에 쓸 수 없는 문자 제거
const title = input.trim().replace(/[\\/:*?"<>|#^\[\]]/g, "-");

// 3. 같은 이름의 파일이 있으면 중단
const path = "000.InBox/" + title;
if (await tp.file.exists(path + ".md")) {
  new Notice("같은 이름의 노트가 이미 있습니다: " + title);
  return;
}

// 4. 이름 변경 + 폴더 이동 (한 번에)
await tp.file.move(path);
-%>
---
title: <% title %>
aliases:
tags:
type:
status: inbox
created: <% tp.date.now("YYYY-MM-DD") %>
source:
related:
publish:
---
# <% title %>