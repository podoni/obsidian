---
title: Dataview 기본 사용법
aliases:
tags:
  - obsidian
  - dataview
type: lecture
status: inbox
created: 2026-12-10
source:
  - Claude
related:
publish: true
---
# Dataview 사용법 및 쿼리 모음

Obsidian Dataview 플러그인을 활용하여 생성일, 폴더 조건, 제외 필터, 출력 형식 가공, 날짜 연산 및 포맷팅을 수행하는 핵심 쿼리들을 주제별로 정리한 통합 가이드입니다.

---

## 1. 기본 개념 및 주요 필드

| 항목 | 의미 |
| :--- | :--- |
| `file.cday` | 파일 생성 **날짜** (시간 없음) |
| `file.ctime` | 파일 생성 **날짜와 시간** |
| `file.mday` / `file.mtime` | 수정 날짜 / 수정 시각 |
| `date(today)` | 오늘 날짜 |

- **주의사항**: `file.ctime`은 운영체제 파일 생성 시각이므로 파일 복사나 동기화 시 변경될 수 있습니다. 정확한 날짜 관리를 위해 노트 속성에 `created: YYYY-MM-DD`를 기록하고 활용하는 것이 좋습니다.

---

## 2. 날짜별 노트 조회 쿼리

### 오늘 생성한 노트 보기
````markdown
```dataview
LIST
FROM ""
WHERE file.cday = date(today) AND file.path != this.file.path
SORT file.ctime DESC
```
````

### 생성 시각까지 표로 보기
````markdown
```dataview
TABLE file.ctime AS "생성 시각", file.folder AS "폴더"
FROM ""
WHERE file.cday = date(today)
SORT file.ctime DESC
```
````

### 특정 폴더 대상 조회 (예: InBox)
````markdown
```dataview
LIST
FROM "000.InBox"
WHERE file.cday = date(today)
SORT file.ctime DESC
```
````

### 오늘 생성한 노트 + 오늘 수정한 노트 함께 보기
````markdown
```dataview
TABLE file.ctime AS "생성", file.mtime AS "수정"
FROM ""
WHERE file.cday = date(today) OR file.mday = date(today)
SORT file.mtime DESC
```
````

### 과거 데일리 노트 기준 그날 만든 노트 보기
파일명이 `YYYY-MM-DD.md` 형태일 때 사용합니다.
````markdown
```dataview
LIST
FROM ""
WHERE file.cday = date(this.file.name) AND file.path != this.file.path
SORT file.ctime ASC
```
````

---

## 3. 폴더 및 조건별 제외 필터링

### 정확한 경로로 폴더 제외 (`FROM` 절)
하위 폴더를 포함하여 정확히 제외합니다.
````markdown
```dataview
LIST
FROM "" AND -"999.Setting"
WHERE file.cday = date(today)
SORT file.ctime DESC
```
````

### 여러 폴더 및 현재 노트 동시에 제외하기
`-` 폴더 제외
````markdown
```dataview
TABLE file.ctime AS "생성 시각", file.folder AS "폴더"
FROM "" AND -"999.Setting" AND -"000.InBox/001.Daily"
WHERE file.cday = date(today) AND file.path != this.file.path
SORT file.ctime DESC
```
````

### 조건식(`WHERE`)에서 문자열 포함으로 제외하기
````markdown
```dataview
LIST
FROM ""
WHERE file.cday = date(today)
  AND !contains(file.folder, "999.Setting")
  AND !contains(file.folder, "Templates")
SORT file.ctime DESC
```
````

### 특정 태그가 붙은 노트 제외하기
````markdown
```dataview
LIST
FROM "" AND -#template
WHERE file.cday = date(today)
```
````

---

## 4. 결과 출력 형식 및 속성 가공

### 링크와 속성 문자열 이어 붙이기 (`LIST WITHOUT ID`)
````markdown
```dataview
LIST WITHOUT ID file.link + " | publish: " + default(string(publish), "-")
FROM ""
WHERE file.cday = date(today)
SORT file.ctime DESC
```
````

### 폴더별로 묶어서 목록 보기
````markdown
```dataview
LIST WITHOUT ID
  map(rows, (r) => r.file.link + " | publish: " + default(string(r.publish), "-"))
FROM ""
WHERE file.cday = date(today)
GROUP BY file.folder
SORT file.folder ASC
```
````

### 속성 값을 아이콘으로 변환하여 표시하기
````markdown
```dataview
LIST WITHOUT ID file.link + " " + choice(publish = true, "✅", choice(publish = false, "❌", "➖"))
FROM ""
WHERE file.cday = date(today)
SORT file.ctime DESC
```
````

---

## 5. 날짜 범위 및 상대 날짜 계산 (`yesterday`, `dur()` )

### 어제 만든 노트 조회
````markdown
```dataview
LIST WITHOUT ID file.link + " | publish: " + default(string(publish), "-")
FROM ""
WHERE file.cday = date(yesterday)
SORT file.ctime DESC
```
````

### 기간 연산 활용 예시
- **3일 전**: `WHERE file.cday = date(today) - dur(3 days)`
- **어제부터 오늘까지 (이틀치)**: `WHERE file.cday >= date(today) - dur(1 day)`
- **지난 7일간**: `WHERE file.cday >= date(today) - dur(7 days)`

---

## 6. 날짜 포맷팅 및 Luxon 토큰 (`dateformat()` )

### 주요 토큰 정리
| 토큰 | 의미 | 예시 |
| :--- | :--- | :--- |
| `yyyy` | 4자리 연도 | 2026 |
| `MM` | 2자리 월 | 12 |
| `dd` | 2자리 일 | 10 |
| `cccc` | 요일 전체 이름 | 목요일 |
| `ccc` | 요일 약칭 | 목 |

### 한글 요일 직접 지정하기 (영어 출력 방지)
````markdown
```dataview
TABLE WITHOUT ID
  file.link AS "파일링크",
  dateformat(file.cday, "yyyy-MM-dd") + " (" + ["일","월","화","수","목","금","토"][file.cday.weekday % 7] + ")" AS "생성일"
FROM ""
WHERE file.cday = date(today)
```
````

### 요일 포함 리스트 쿼리 조합 예시
````markdown
```dataview
LIST WITHOUT ID file.link + " | " + dateformat(file.cday, "yyyy-MM-dd (cccc)") + " | publish: " + default(string(publish), "-")
FROM "" AND -"999.Setting"
WHERE file.cday = date(today)
SORT file.ctime DESC
```
````
