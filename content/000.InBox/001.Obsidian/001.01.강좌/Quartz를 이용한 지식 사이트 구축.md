---
title: Quartz를 이용한 지식 사이트 구축
aliases:
tags:
type: lecture
status: inbox
created: 2026-12-09
source:
  - Claude
related:
publish: true
---
# Quartz를 이용한 지식 사이트 구축
## 요약
1. Obsidian 설치 후 Vault 생성
2. Quartz 폴더 내에 content를 Obsidian Vault 경로 링크 
3. GitHub 저장소 Push`
4. GitHub Action을 이용하여 자동 빌드
5. GitHUb Pages로 사이트 제공
**옵시디언 볼트 → Quartz 프로젝트의 `content` 폴더 → GitHub 저장소 push → GitHub Actions가 자동 빌드 → GitHub Pages로 공개**하는 흐름입니다. 한 번 설정해 두면 이후에는 노트를 수정하고 `git push`만 하면 사이트가 자동 갱신됩니다.

현재 Quartz 최신 버전은 **v5**입니다. v4와 달리 설정 파일이 YAML(`quartz.config.yaml`)이고, 빌드 전에 플러그인 설치 단계가 필요합니다. 아래는 v5 기준입니다.

---
## 사전 준비
- **Node.js / npm**: Quartz v4 문서 기준 Node v22 이상, npm v10.9.2 이상이 필요합니다. v5의 정확한 요구 버전은 공식 설치 문서에서 한 번 확인해 주세요.
- **Git** 설치
- **GitHub 계정**

```bash
node -v
npm -v
git --version
```

---
## 1단계. GitHub에서 저장소 만들기
1. GitHub에서 **Fork** (`jackyzha0/quartz`) 하거나, 빈 저장소를 새로 만듭니다.
2. 저장소 이름은 자유입니다. (예: `my-notes`) 이 이름이 나중에 사이트 주소(`https://<아이디>.github.io/my-notes/`)에 들어갑니다.

## 2단계. Quartz 내려받기
```bash
git clone https://github.com/jackyzha0/quartz.git
cd quartz
git checkout v5        # v5 브랜치 사용
npm i
```

## 3단계. 초기 설정 (옵시디언 템플릿 선택)
```bash
npx quartz create
```

마법사에서 템플릿(`default`, `obsidian`, `ttrpg`, `blog`, `docs`)을 고르는데, 옵시디언 볼트를 쓴다면 `obsidian` 템플릿이 권장됩니다.

콘텐츠 방식(content strategy)은 다음 중 선택합니다.

- **Copy**: 볼트 폴더를 `content/`로 복사 (가장 단순)
- **Symlink**: 볼트와 `content/`를 연결해 항상 최신 상태 유지 (Windows는 관리자 권한이 필요할 수 있음)

## 4단계. 로컬에서 미리보기
```bash
npx quartz build --serve
```

브라우저에서 `http://localhost:8080`을 열어 노트가 제대로 보이는지 확인합니다.

> 💡 v5부터는 URL이 **소문자+하이픈**으로 변환됩니다. 예: `My Notes/Hello World.md` → `/my-notes/hello-world`

## 5단계. 사이트 설정 수정
`quartz.config.yaml`에서 `pageTitle`, `baseUrl` 등을 수정합니다.

```yaml
configuration:
  pageTitle: "내 노트"
  baseUrl: "<아이디>.github.io/<저장소이름>"
```

`baseUrl`에는 `https://`를 붙이지 않습니다. 이 값이 틀리면 링크나 스타일이 깨질 수 있습니다.

## 6단계. 내 저장소와 연결 후 push
```bash
git remote set-url origin https://github.com/<아이디>/<저장소이름>.git
git add .
git commit -m "Initial commit"
git push -u origin v5
```

fork한 경우 `origin`이 이미 내 저장소이므로 `remote set-url`은 생략해도 됩니다. 이후에는 GitHub 저장소 **Settings → General → Default branch**를 `v5`로 바꿔 두는 것이 좋습니다.

## 7단계. GitHub Actions 워크플로 만들기
`.github/workflows/deploy.yml` 파일을 만듭니다.

```yaml
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches:
      - v5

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
      - run: npm ci
      - name: Install Quartz plugins
        run: npx quartz plugin install
      - name: Build Quartz
        run: npx quartz build
      - uses: actions/upload-pages-artifact@v3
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

Quartz 5는 빌드 전에 플러그인 설치가 필요하므로 `npx quartz plugin install` 단계가 반드시 들어가야 합니다. 액션 버전(`@v4` 등)은 시간이 지나면 올라갈 수 있으니 Quartz 공식 Hosting 문서의 최신 예시와 비교해 보세요.

## 8단계. GitHub Pages 활성화
1. 저장소 **Settings → Pages**
2. **Source**를 **GitHub Actions**로 선택
3. **Actions** 탭에서 워크플로가 성공(초록색)했는지 확인

`github-pages` 환경의 보호 규칙 때문에 배포 오류가 나면, 기존 GitHub Pages 환경을 삭제한 뒤 다시 시도하면 됩니다.

## 9단계. 접속 확인
`https://<아이디>.github.io/<저장소이름>/` 에 접속합니다. 배포 직후에는 1~2분 정도 걸릴 수 있습니다.

---

## 이후 노트 업데이트 방법
```bash
# (Copy 방식이라면) 볼트 → content 폴더로 다시 복사한 뒤
git add .
git commit -m "노트 업데이트"
git push
```

push하면 Actions가 자동으로 빌드·배포합니다.

---

## 자주 겪는 문제
|증상|원인 / 해결|
|---|---|
|스타일이 깨지거나 링크가 404|`baseUrl` 오타, 저장소 이름 불일치|
|Actions 빌드 실패|Node 버전, `plugin install` 단계 누락 확인|
|이미지가 안 보임|첨부파일 폴더가 `content/` 안에 포함됐는지 확인, 파일명에 공백·한글이 있다면 링크 형식 점검|
|비공개로 두고 싶은 노트가 올라감|frontmatter에 `draft: true` 추가, 또는 `ignorePatterns`로 폴더 제외|
|옛 주소 접속 시 404|v5는 URL을 소문자로 바꿈. 기존 대문자 URL은 리다이렉트 처리됨|

---

## 다른 방법 (참고)
- **Cloudflare Pages / Netlify / Vercel**: 빌드 명령을 `npx quartz plugin install && npx quartz build`로 지정. 무료 플랜도 있고, 커스텀 도메인 연결이 편합니다.
- **Quartz GitHub Action**: 노트와 설정만 있는 저장소라면 Quartz 소스 복사본 없이도 Quartz GitHub Action으로 빌드할 수 있습니다. 저장소를 가볍게 유지하고 싶을 때 유용합니다.

---

⚠️ **공개 주의**: GitHub Pages는 기본적으로 **누구나 접근 가능**합니다. 업무 정보, 개인정보, 특히 병원 관련 내부 자료가 볼트에 섞여 있다면 공개 폴더만 `content/`에 넣는 것을 권장합니다.

원하시면 **옵시디언 볼트와 `content`를 자동 동기화하는 방법**(Obsidian Git 플러그인 활용)이나 **특정 폴더만 공개하는 설정**도 이어서 설명드리겠습니다.