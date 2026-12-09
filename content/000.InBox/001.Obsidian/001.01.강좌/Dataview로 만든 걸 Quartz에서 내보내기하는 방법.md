---
title: Dataview로 만든 걸 Quartz에서 내보내기하는 방법
aliases:
tags:
type:
status: inbox
created: 2026-12-09
source:
  - Claude
related:
publish:
---
# Dataview로 만든 걸 Quartz에서 내보내기하는 방법
## 요약

**Quartz는 Dataview 쿼리를 직접 실행하지 못합니다.** Dataview는 Obsidian 안에서만 동작하는 플러그인이라, 그대로 배포하면 사이트에는 쿼리 코드가 문자 그대로 나옵니다. 해결 방법은 **Obsidian 안에서 쿼리 결과를 먼저 마크다운으로 바꾼 다음 Quartz로 넘기는 것**입니다.

---

## 왜 안 되는가

- Quartz 개발자들은 Dataview가 공식 Obsidian 플러그인이 아니라는 이유로 직접 지원하지 않는다고 답했습니다.
- Dataview는 Obsidian의 내장 기능과 강하게 결합되어 있어서, Obsidian 밖에서 쿼리를 파싱하려면 파서 전체를 새로 구현해야 하는 수준이라고 설명합니다.
- 그래서 가장 쉬운 방법은 Obsidian 안에서 플러그인으로 쿼리를 처리한 뒤 그 결과를 마크다운으로 Quartz에 넘기는 것입니다.

GitHub Actions로 배포하는 구조라면, Actions가 빌드하는 시점에는 Obsidian이 없으므로 이 변환은 **내 PC에서 push 하기 전에** 해야 합니다.

---

## 방법 비교

|방법|설명|추천도|
|---|---|---|
|**Quartz Syncer**|게시할 때 Dataview 결과를 정적 마크다운으로 자동 변환|⭐⭐⭐ 가장 자연스러움|
|**Dataview Publisher**|쿼리 결과를 노트 안에 마크다운으로 출력하고 갱신|⭐⭐|
|**수동 변환**|결과를 복사해 일반 마크다운으로 붙여넣기|⭐ 소규모일 때만|
|**Quartz 기본 기능으로 대체**|폴더별 목록이면 Quartz의 내비게이션 기능 활용|⭐⭐⭐ 쿼리가 단순할 때|

---

## 방법 1. Quartz Syncer (권장)

Quartz 공식 문서도 Dataview 지원은 Quartz Syncer를 통해 이루어지고, 동기화할 때 Dataview 쿼리를 정적 콘텐츠로 내보낸다고 안내합니다.

지원하는 형식은 dataview 코드 블록, dataviewjs 코드 블록, 인라인 쿼리, 인라인 JS 쿼리입니다. 쿼리가 들어 있는 파일은 자동으로 감지되어, Publication Center를 열 때마다 다시 컴파일되므로 결과가 vault의 현재 상태를 반영합니다.

**진행 순서**

1. 설정 → 커뮤니티 플러그인에서 **Quartz Syncer** 설치 및 활성화
2. 플러그인 설정에서 Quartz 저장소(GitHub), 토큰, 브랜치 입력
3. Dataview 연동 옵션(Integrations → Dataview)을 켜기
4. **Publication Center**에서 게시할 노트를 선택해 동기화

주의할 점은 이미 직접 올리고 있는 Quartz 저장소의 `content` 폴더와 Syncer가 관리하는 파일이 섞일 수 있다는 것입니다. 지금 방식(수동 push)과 병행하기 전에 테스트용 저장소나 브랜치에서 먼저 확인해 보세요. 설정 항목 이름은 버전에 따라 다를 수 있습니다.

## 방법 2. Dataview Publisher

Dataview 쿼리의 결과를 마크다운으로 출력하고 최신 상태로 유지해 주는 플러그인입니다. 다만 HTML은 렌더링하지 않으므로 Dataview의 렌더 함수 대신 마크다운 문자열을 마지막 값으로 출력해야 합니다. 또 목록상 마지막 업데이트가 2년 전이라, 최신 Obsidian과의 호환은 설치 후 직접 확인해야 합니다.

## 방법 3. 지금 쿼리는 Quartz 기본 기능으로 대체 가능

앞서 작성하신 쿼리는 "publish가 true인 노트를 폴더별로 나열"하는 목록입니다. 이 용도라면 쿼리를 변환하기보다 Quartz가 기본으로 제공하는 **Explorer(폴더 트리)와 폴더/태그 목록 페이지**로 같은 역할을 하는 편이 더 간단하고 안정적입니다. 이 기능의 정확한 사용법은 사용 중인 Quartz 버전의 문서에서 확인하세요.

---

## 추천

|상황|선택|
|---|---|
|폴더별 글 목록 정도만 필요|방법 3 (Quartz 기본 기능)|
|표, 집계 등 다양한 쿼리를 계속 쓸 계획|방법 1 (Quartz Syncer)|
|쿼리가 한두 개뿐|수동 변환|

어떤 쿼리를 사이트에 보이게 하고 싶은지(목록인지 표인지, 어느 노트에서 쓰는지) 알려주시면, 그에 맞는 방법으로 구체적인 설정 단계를 안내해 드리겠습니다.