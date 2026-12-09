---
title: GIthub에서 Quartz를 이용하여 자동 배포하는 방법
aliases:
tags:
  - obsidian
  - quartz
  - github
type:
status: inbox
created: 2026-12-09
source:
related:
publish:
---
## TL;DR

GitHub 서버가 HTML을 만들어 주는 기능은 **GitHub Actions**입니다. 저장소에 `.github/workflows/deploy.yml` 파일을 만들고 **Settings → Pages → Source를 "GitHub Actions"로 바꾸면**, `git push`할 때마다 GitHub가 `npx quartz build`로 HTML을 만들어 자동 배포합니다. 로컬에서 HTML을 만들어 올릴 필요가 없습니다.

---

## 1단계. 워크플로 파일 만들기

내 PC의 `quartz` 프로젝트 **루트**에 `.github/workflows/deploy.yml`을 만듭니다.

```powershell
mkdir .github\workflows
notepad .github\workflows\deploy.yml
```

```yaml
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches:
      - v5
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Cache Quartz plugins
        uses: actions/cache@v4
        with:
          path: .quartz/plugins
          key: ${{ runner.os }}-plugins-${{ hashFiles('quartz.lock.json') }}
          restore-keys: |
            ${{ runner.os }}-plugins-

      - name: Install Dependencies
        run: npm ci

      - name: Install Quartz plugins
        run: npx quartz plugin install

      - name: Build Quartz
        run: npx quartz build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: public

  deploy:
    needs: build
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

핵심 포인트는 세 가지입니다.

- `branches: - v5`: **내가 push하는 브랜치 이름과 같아야 합니다.** `main`에 올리고 있다면 `main`으로 바꾸세요.
- Quartz v5는 빌드 시점에 커뮤니티 플러그인을 내려받으므로, `npx quartz plugin install`이 `npx quartz build`보다 먼저 실행되어야 합니다.
- 빌드 결과물은 `public` 폴더에 생기고, 이것이 배포됩니다.

액션 버전(`@v4` 등)은 시간이 지나면 바뀔 수 있으니, 공식 Hosting 문서의 최신 예시와 비교해 보세요.

## 2단계. GitHub Pages 소스 변경

1. GitHub 저장소 → **Settings → Pages**
2. **Source**를 **GitHub Actions**로 선택

이 설정을 빠뜨리면 빌드가 성공해도 사이트가 열리지 않습니다.

## 3단계. push

```powershell
git add .github quartz.config.yaml quartz.lock.json
git commit -m "Add GitHub Pages deploy workflow"
git push
```

`quartz.lock.json`이 저장소에 없다면 먼저 `npx quartz plugin install`을 실행해 생성한 뒤 함께 커밋하세요. `.quartz/plugins` 캐시는 `quartz.lock.json`을 키로 사용하므로, 설정을 바꿀 때만 플러그인이 다시 내려받아집니다.

## 4단계. 빌드 결과 확인

1. 저장소의 **Actions** 탭을 엽니다.
2. "Deploy Quartz site to GitHub Pages" 실행이 **초록색 체크**가 되는지 확인합니다.
3. 완료되면 `https://<아이디>.github.io/<저장소이름>/`로 접속합니다.

빨간색 ❌이면 해당 실행을 클릭하고 실패한 단계의 로그를 보세요.

---

## 자주 나는 오류

|증상|원인 / 해결|
|---|---|
|Actions 탭에 실행이 아예 없음|`branches`가 실제 브랜치명과 다름, 또는 워크플로 파일 위치가 `.github/workflows/` 가 아님|
|`Could not resolve...` / 모듈 없음|`plugin install` 단계 누락|
|`ExternalPlugin.X is not a function`|플러그인 미설치. 로컬에서 `npx quartz plugin install` 후 `quartz.lock.json` 커밋|
|`github-pages` 환경 보호 규칙 오류|저장소 Settings → Environments에서 기존 `github-pages` 환경 삭제 후 재실행|
|빌드는 성공인데 404|Pages Source가 GitHub Actions가 아님, 또는 `baseUrl` 불일치|
|스타일 깨짐 / 링크 404|`quartz.config.yaml`의 `baseUrl`을 `아이디.github.io/저장소이름`(https:// 없이)으로 수정|

---

## 참고: 소스 전체 없이 쓰는 방법

노트와 설정 파일만 있는 저장소라면 Quartz GitHub Action(`quartz-community/action`)이 `content/` 폴더의 노트를 읽어 빌드해 주므로, Quartz 소스 복사본 없이도 배포할 수 있습니다. 다만 Quartz 컴포넌트나 레이아웃을 직접 수정했다면 지금처럼 Quartz 소스를 포함한 저장소가 필요합니다.

---

Actions 탭에서 실패한 로그가 있다면 에러 메시지 부분을 붙여 주세요. 어느 단계에서 막혔는지 바로 짚어드리겠습니다.