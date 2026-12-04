---
aliases:
tags:
---
**TL;DR:** Windows에서는 **공식 설치 파일(Git for Windows)** 로 설치하는 게 가장 쉽습니다. 설치 후 `git --version`으로 확인하고, 이름/이메일을 한 번 등록하면 끝입니다. 명령어 한 줄로 설치하는 **winget** 방법도 있습니다.

---

## 방법 1. 공식 설치 파일 (권장)

1. 브라우저에서 **git-scm.com** 접속
2. **Download for Windows** 클릭 → 64-bit 설치 파일(`Git-x.x.x-64-bit.exe`) 다운로드
3. 설치 파일 실행 (관리자 권한 요청 시 **예**)
4. 설치 옵션은 아래 표를 참고하세요. 대부분 **기본값(Next)** 으로 진행해도 됩니다.

|설치 화면|권장 선택|
|---|---|
|Select Components|기본값 유지 (Git Bash Here, Git GUI 포함)|
|Choosing the default editor|**Visual Studio Code** 또는 **Notepad++** (Vim은 익숙하지 않으면 비추천)|
|Initial branch name|**Override → `main`** (GitHub 기본값과 일치)|
|PATH environment|**Git from the command line and also from 3rd-party software** (기본값)|
|Line ending conversions|**Checkout Windows-style, commit Unix-style** (기본값)|
|Terminal emulator|기본값 (MinTTY)|
|나머지|기본값 유지 후 **Install**|

5. 설치 완료 후 **Finish**

---

## 방법 2. winget으로 설치 (명령어 한 줄)

Windows 10/11에는 보통 winget이 들어 있습니다. **PowerShell**이나 **명령 프롬프트**에서 실행하세요.

```powershell
winget install --id Git.Git -e --source winget
```

> `winget`을 인식하지 못하면 방법 1을 사용하세요.

---

## 설치 확인

**새로** 명령 프롬프트나 PowerShell을 열고 입력합니다. (설치 전에 열어둔 창에서는 인식되지 않습니다.)

```bash
git --version
```

`git version 2.xx.x.windows.x` 처럼 버전이 출력되면 성공입니다.

---

## 초기 설정 (필수, 1회)

커밋에 기록될 이름과 이메일을 등록합니다. **GitHub 계정의 이메일**과 맞추는 것을 권장합니다.

```bash
git config --global user.name "내이름"
git config --global user.email "your@email.com"
```

확인:

```bash
git config --global --list
```

> 💡 이메일을 공개하기 싫다면 GitHub의 `Settings → Emails`에서 제공하는 **noreply 주소**(`숫자+아이디@users.noreply.github.com`)를 쓰면 됩니다.

---

## 자주 겪는 문제

|증상|해결|
|---|---|
|`'git'은(는) 내부 또는 외부 명령...이 아닙니다`|터미널을 **완전히 닫고 새로 열기**. 그래도 안 되면 PC 재부팅|
|설치 파일 실행이 막힘|우클릭 → **관리자 권한으로 실행**|
|회사/병원 PC에서 설치 불가|관리자 권한이 필요하거나 보안 정책으로 막혀 있을 수 있으니 **IT 부서에 먼저 문의**|

---

## 다음 단계

Quartz를 쓰려면 Git 외에 **Node.js**도 필요합니다. Git 설치가 끝나면 아래 순서로 진행하세요.

1. **Node.js LTS 설치** (nodejs.org)
2. `node -v`, `npm -v`, `git --version` 확인
3. Quartz 내려받기 (`git clone ...`)

Git 설치가 끝나면 **Node.js 설치 방법**도 이어서 안내해 드릴게요.

[[2026-12-04 Git 설치가 끝나면 Node.js 설치 방법도 이어서 안내해 드릴게요.]]
