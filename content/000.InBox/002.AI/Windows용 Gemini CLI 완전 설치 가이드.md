---
title: Windows용 Gemini CLI 완전 설치 가이드
source: https://pointer81.tistory.com/entry/Windows%EC%9A%A9-Gemini-CLI-%EC%99%84%EC%84%A4-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C
author:
  - "[[물개발자]]"
published: 2025-07-28
created: 2026-12-08
description: Google의 Gemini CLI를 Windows 환경에서 성공적으로 설치하고 사용하려면 Node.js 설치부터 시작해야 합니다. 이 가이드는 초보자도 쉽게 따라할 수 있도록 단계별로 구성되어 있으며, 2024-2025년 최신 정보를 기반으로 합니다.
tags:
  - clippings
  - Gemini
  - AI
---

Google의 Gemini CLI를 Windows 환경에서 성공적으로 설치하고 사용하려면 Node.js 설치부터 시작해야 합니다. 이 가이드는 초보자도 쉽게 따라할 수 있도록 단계별로 구성되어 있으며, 2024-2025년 최신 정보를 기반으로 합니다.

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/9b4a907947bdf2400e8c86b67f174d59_MD5.png|https://blog.kakaocdn.net/dna/BkaN5/btsPuLl5Sdb/AAAAAAAAAAAAAAAAAAAAAIGXZnuYt3ex10zmBsVJ38QyfenNM3Dzgy0SjDtm0Scy/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=vgSYthuNJs1fXstMfjKLYqTQ8LI%3D]]

## 1단계: Node.js 최신 버전 설치 (필수 선행 작업)

### 시스템 요구사항 확인

Windows 7, 8, 10, 11에서 모두 작동하며, **Node.js 18 이상** (권장: 20 이상)이 필요합니다. 현재 최신 LTS 버전은 **v22.17.1 "Jod"** 입니다.

### Windows에서 Node.js 설치하기

**1. 공식 웹사이트에서 다운로드**

- [https://nodejs.org/en/download](https://nodejs.org/en/download) 접속
- **"Windows Installer"** 버튼 클릭하여 LTS 버전 다운로드
- `.msi` 파일이 다운로드됩니다 (보통 다운로드 폴더에 저장)

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/d1d0877317688dc3530f0832aa1a4461_MD5.png|https://blog.kakaocdn.net/dna/c10GAi/btsPvrOdQsm/AAAAAAAAAAAAAAAAAAAAALqwycVqNrksL66SEzenPLUGSV8IjnuugIpplswiToz5/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=hvCP4N65DaqWz1RRhQWFx1HqnGI%3D]]

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/af8aded91e0c043c7e618e1934880d30_MD5.png|https://blog.kakaocdn.net/dna/rBLVP/btsPvVhkoNA/AAAAAAAAAAAAAAAAAAAAAPV16EgBQB1dadh1hezgQLy12zt_sT8utkORo9V5BbeC/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=OGVWvdtzhvm0qWdiM%2BW39GlFRq0%3D]]

**2. 설치 프로그램 실행**

```markdown
1. 다운로드된 .msi 파일을 더블클릭
2. "다음" 버튼을 클릭하여 진행
3. 라이선스 동의 후 "다음" 클릭
4. 설치 경로는 기본값(C:\Program Files\nodejs\) 유지 권장
5. 구성 요소 선택에서 중요한 옵션들:
   ✓ Node.js runtime (기본 선택됨)
   ✓ npm package manager (기본 선택됨)
   ✓ Add to PATH (반드시 체크되어 있어야 함)
6. "설치" 클릭
7. 관리자 권한 요청 시 "예" 클릭
8. "완료" 클릭
```

**3. 설치 확인**  
명령 프롬프트(cmd)를 열고 다음 명령어를 실행:

```coffeescript
node -v
npm -v
```

두 명령어 모두 버전 번호가 출력되면 설치 성공입니다.

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/84e6f923fd240e437cdb3d61cc110b6b_MD5.png|https://blog.kakaocdn.net/dna/onv6Y/btsPupw3YLW/AAAAAAAAAAAAAAAAAAAAAJG6-Z-FGHw0qryrOeOvTkRcAcj05KM7vnGZtphrK2Bd/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=aWzflfOB31YHSEg6vvlQNN0HmEc%3D]]

## 2단계: Gemini CLI 설치

### 기본 설치 방법

**전역 설치 (권장):**

```
npm install -g @google/gemini-cli
```

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/cc156c63827cfd69de71c9698b938921_MD5.png|https://blog.kakaocdn.net/dna/cMKB5i/btsPv5KnZVQ/AAAAAAAAAAAAAAAAAAAAAD5ZrhqrKDmJaweL483CCFSsqbxPRF4gSE2LChJ7ewOR/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=VCN%2BzQvw%2Fp9nGlCQpNVcuTpJQiY%3D]]

### 설치 확인

```applescript
gemini --version
where gemini
```

버전 정보와 설치 경로가 출력되면 설치가 완료된 것입니다.

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/35cff9ce62e640b004e6132189724e24_MD5.png|https://blog.kakaocdn.net/dna/cUKvL6/btsPv8Ak436/AAAAAAAAAAAAAAAAAAAAAIu6NX-7_TrlYS3thrwCNFo-ShUmDPE_UEwq4CU_82GK/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=qEbYWG%2BvTDemUa5dQw2Dg8T%2B1Us%3D]]

## 3단계: 명령 프롬프트에서 Gemini CLI 사용하기

### 기본 사용법

**CLI 시작:**

```
gemini
```

최초 구글 인증 필요

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/bc2f3b242c0c78fdb9a6c3977de1958a_MD5.png|https://blog.kakaocdn.net/dna/UlzKk/btsPvET7Mtk/AAAAAAAAAAAAAAAAAAAAAMYhmncVgYls5dOmOnIXWh-bJb0jZnjOdl-b1Nlzi2fJ/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=HE558C7DOit7hYptOFJGR2lxWpQ%3D]]

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/5299d41b79cdd13833940fa2281e0c16_MD5.png|https://blog.kakaocdn.net/dna/x5Air/btsPuZxD52X/AAAAAAAAAAAAAAAAAAAAAP8Eol3YNlmI0Fj2nxTZp4c4A_BxYxbcgdoFeRp5bedI/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=6J5kgwQi1kS3c3zn%2FxSQGuMoBgc%3D]]

인증성공

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/a972908334efbd67acc2642f68de75bc_MD5.png|https://blog.kakaocdn.net/dna/djL2Zm/btsPuGyx7WA/AAAAAAAAAAAAAAAAAAAAALXBJqyyXYkR8e1TCImX9B8_b6EI1PCJajk8KwHeUuxm/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=bC%2FHyRe7hHrQFpBRsJStNgmYfLg%3D]]

인증성공

![[000.InBox/002.AI/_resources/2026-12-08_Windows용 Gemini CLI 완전 설치 가이드/e93e7604f035f9f001f35b8bfc486728_MD5.png|https://blog.kakaocdn.net/dna/xwSHg/btsPusm3TJ4/AAAAAAAAAAAAAAAAAAAAACAvEVcLf8RUDNBo4zojz9NOjIW8-WXgRJeV-k51SoqU/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&expires=1798729199&allow_ip=&allow_referer=&signature=RB3ZjhFCvrnxYzydxg1THY7ln0E%3D]]

**직접 프롬프트 실행:**

```nginx
gemini "안녕하세요, 테스트입니다"
```

### 주요 명령어들

**도움말 및 정보:**

```bash
gemini --help     # 도움말 표시
gemini --version  # 버전 정보
```

**대화형 모드에서 사용할 수 있는 슬래시 명령어:**

```bash
/help       # 사용 가능한 명령어 표시
/tools      # 내장 도구 목록
/stats      # 세션 통계
/exit       # CLI 종료
/quit       # CLI 종료
/theme      # 색상 테마 변경
```

## 4단계: API 키 설정 방법

### Google AI Studio에서 API 키 발급

**1. Google AI Studio 접속**

- [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) 방문
- Google 계정으로 로그인

**2. API 키 생성**

```markdown
1. 왼쪽 메뉴에서 "Get API Key" 클릭
2. "Create API Key" 버튼 클릭
3. "Create API key in new project" 선택 (신규 사용자)
4. 생성된 API 키를 안전한 곳에 복사해서 저장
```

### Windows 환경 변수 설정

**방법 1: 시스템 속성을 통한 설정 (권장)**

```markdown
1. Windows + R 키를 누르고 sysdm.cpl 입력 후 엔터
2. "고급" 탭 클릭
3. "환경 변수" 버튼 클릭
4. 사용자 변수에서 "새로 만들기" 클릭
5. 변수 이름: GEMINI_API_KEY
6. 변수 값: 발급받은 API 키 입력
7. "확인" 클릭하여 저장
8. 명령 프롬프트를 다시 시작
```

**방법 2: 명령어를 통한 설정**

```nginx
# 현재 사용자만
setx GEMINI_API_KEY "your_api_key_here"

# 시스템 전체 (관리자 권한 필요)
setx GEMINI_API_KEY "your_api_key_here" /m
```

**설정 확인:**

```bash
echo %GEMINI_API_KEY%
```

## 5단계: 간단한 테스트 예제 및 실행

### 기본 테스트

**1. 설치 확인 테스트**

```markdown
gemini
> 안녕하세요, 테스트입니다
```

**2. 파일 작업 테스트**

```
gemini
> 간단한 hello.txt 파일을 만들어 주세요
```

**3. 코드 생성 테스트**

```markdown
gemini
> 원의 넓이를 계산하는 Python 함수를 작성해 주세요
```

### 실용적인 사용 예제

**파일 분석:**

```markdown
cd C:\내프로젝트
gemini
> @파일명.py
> 이 파일의 코드를 설명해 주세요
```

**시스템 명령어 실행:**

```shell
gemini
> !dir                    # 디렉토리 목록 표시
> !echo %PATH%            # PATH 환경변수 표시
```

**프로젝트 작업:**

```
> 이 프로젝트의 README.md 파일을 작성해 주세요
> 모든 .js 파일을 분석하고 코드 구조를 설명해 주세요
```

### 배치 파일을 통한 빠른 테스트

다음 내용으로 `test_gemini.bat` 파일을 만들어 테스트할 수 있습니다:

```bash
@echo off
echo Gemini CLI 설치 테스트 중...

echo 1. Node.js 확인...
node -v

echo 2. npm 확인...
npm -v

echo 3. Gemini CLI 설치 확인...
gemini --version

echo 4. 환경 변수 확인...
echo %GEMINI_API_KEY%

echo 테스트 완료! gemini 명령어로 시작하세요.
pause
```

## 6단계: Windows 환경 문제 해결 방법

### 가장 일반적인 문제들

**1. "'gemini'(이)가 내부 또는 외부 명령이 아닙니다" 오류**

이는 가장 흔한 문제로 PATH 환경변수 설정 오류입니다.

**해결 방법:**

```coffeescript
# npm 전역 디렉토리 확인
npm config get prefix

# PATH에 npm 디렉토리 추가
setx PATH "%PATH%;%AppData%\npm"

# 명령 프롬프트를 다시 시작 후 테스트
gemini --version
```

**2. PowerShell 실행 정책 오류**

오류 메시지: `npm.ps1을 로드할 수 없습니다`

**해결 방법:**

```coffeescript
# PowerShell을 관리자 권한으로 실행
Set-ExecutionPolicy RemoteSigned
# Y를 입력하여 확인
```

**3. 권한 관련 EPERM 오류**

**해결 방법:**

- 명령 프롬프트를 관리자 권한으로 실행
- 또는 nvm-windows 사용 권장

**4. 회사 방화벽/프록시 문제**

**해결 방법:**

```sql
# 프록시 설정
npm config set proxy http://username:password@proxy-server:port
npm config set https-proxy http://username:password@proxy-server:port
npm config set registry http://registry.npmjs.org/
```

**5. API 키 인식 문제**

**해결 방법:**

```bash
# 환경 변수 재설정
setx GEMINI_API_KEY "your_key_here"

# 또는 .env 파일 생성
echo GEMINI_API_KEY=your_key_here > .env
```

### 단계별 문제 진단 방법

**1. 기본 설치 확인:**

```coffeescript
node -v
npm -v
gemini --version
```

**2. PATH 확인:**

```bash
echo %PATH%
where gemini
```

**3. npm 설정 확인:**

```coffeescript
npm config get prefix
npm list -g @google/gemini-cli
```

**4. 권한 테스트:**

```coffeescript
# 관리자 권한으로 명령 프롬프트 실행 후
npm install -g @google/gemini-cli
```

### 완전한 재설치 방법

문제가 계속 발생할 경우:

```coffeescript
# 1. 기존 설치 제거
npm uninstall -g @google/gemini-cli

# 2. npm 캐시 정리
npm cache clean --force

# 3. 재설치
npm install -g @google/gemini-cli

# 4. 확인
gemini --version
```

이 가이드를 따라하면 Windows 환경에서 Gemini CLI를 성공적으로 설치하고 사용할 수 있습니다. 문제가 발생하면 6단계의 문제 해결 방법을 참조하시기 바랍니다.
