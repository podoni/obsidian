---
title: "Local LLM Helper"
source: "https://community.obsidian.md/plugins/local-llm-helper"
author:
published:
created: 2026-12-07
description: "Use a local LLM server to augment your notes"
tags:
  - "clippings"
  - "GTA6"
---
## 로컬 LLM 도우미

[마니모한인](https://community.obsidian.md/users/manimohans) 17,000 다운로드

로컬 LLM 서버를 사용하여 노트를 보강합니다

[옵시디언에 추가](obsidian://show-plugin?id=local-llm-helper)

![[000.InBox/001.Obsidian/_resources/2026-12-07_Local LLM Helper/2d518b360d58fa3848436b76499cefd5_MD5.png]]
[Source](https://raw.githubusercontent.com/manimohans/obsidian-local-llm-helper/HEAD/assets/logo.png)

## 로컬 LLM 도우미

**당신의 노트는 이미 다음에 무엇이 중요한지 알고 있습니다. 찾아서 증거를 확인하세요.**

인용된 볼트 레이더 요약, 노트 기반 채팅, 의미 발견 및 승인 게이트 워크플로우  
올라마 또는 모든 오픈으로 구동되는 옵시디언 내부AI 호환 엔드포인트.

[설치](#install) · [빠른 시작](#quick-start-with-ollama) · [개인정보 보호](#what-leaves-your-vault) · [릴리스](https://github.com/manimohans/obsidian-local-llm-helper/releases)

![[000.InBox/001.Obsidian/_resources/2026-12-07_Local LLM Helper/2ecb015fe2f7d32448339f21fb7d6867_MD5.png]]
[Source](https://raw.githubusercontent.com/manimohans/obsidian-local-llm-helper/HEAD/assets/vault-radar.png)  
<sub>볼트 레이더는 변경된 노트를 작고 인용된 요약본으로 변환합니다. 파일 탐색이 숨겨진 합성 데모 볼트에서 캡처되었습니다.</sub>

## 질문에서 신호로

채팅은 무엇을 물어봐야 할지 알 때 유용합니다. 볼트 레이더는 또 다른 루프를 추가합니다: 최근에 변경된 메모를 프롬프트를 작성하지 않고도 검사할 수 있는 작고 인용된 요약으로 변환합니다. 표면화할 수 있습니다:

- 미끄러질 것 같은 약속;
- 해결되지 않은 결정에 의해 차단된 프로젝트;
- 두 음에만 나타나는 연결;
- 소스 자료에 의해 지원되는 다음 조치.

**저것** 은 **볼트 레이더** 입니다. 모든 카드는 그 뒤에 있는 정확한 마크다운 노트를 인용합니다. 증거를 열고, 편집 가능한 캔버스에 매핑하고, 채팅에서 해당 출처를 계속 사용하고, 인사이트를 유용하거나 틀렸다고 표시하고, 스누징하거나 무시하세요. 레이더는 노트를 편집하지 않으며, 명시적으로 활성화할 때까지 자동 실행이 꺼집니다.

## 할수있는일

| 능력 | 다음을 위해 제작됨 |
| --- | --- |
| **볼트 레이더** | 변경된 메모를 약속, 지연된 작업, 연결 및 다음 조치에 대한 작고 인용된 요약으로 변환합니다. |
| **인사이트 캔버스** | 기존 레이더 카드를 다른 모델 요청 없이 로컬에서 편집 가능한 증거 지도로 변환합니다. |
| **노트로 채팅하기** | 금고 전반에 걸쳐 근거 있는 질문을 하거나 현재 노트, 폴더, 태그 또는 선택한 노트를 고정하세요. |
| **관련 노트** | 글을 쓰는 동안 의미적으로 관련된 메모를 눈에 띄게 유지하고, 직접 소스를 열고 범위를 지정한 채팅을 하세요. |
| **텍스트 작업** | 요약, 재작성, 작업 추출, 사용자 지정 명령어 적용 또는 명령 팔레트에서 저장된 프롬프트 실행. |
| **워크플로우 검토** | 색인된 컨텍스트에서 주간 리뷰, 회의 작업 및 프로젝트 업데이트 초안 작성. 모든 글은 여전히 승인이 필요합니다. |
| **나만의 모델 가져오기** | Ollama, LM Studio, vLLM, LocalAI, OpenAI 또는 Open에서 다른 서버 사용AI 호환 엔드포인트. |

## 작동 방식

로컬 LLM 헬퍼는 옵시디언 내부에서 운영됩니다. 호출하는 기능에 필요한 컨텍스트만 전송한 다음 의미 인덱스와 플러그인 상태를 볼트에 로컬로 유지합니다.

```
flowchart LR
    subgraph Device["Your device"]
        V["Markdown vault"] --> P["Local LLM Helper"]
        P --> R["Radar excerpts + direct prompts"]
        P --> N["Note chunks"]
        P --> T["Question, active note, or selection"]
        X["Local vector index"] --> S["Local similarity search"]
        Y["Query vector"] --> S
        S --> Q["Scoped prompt + retrieved context"]
        O["Cited answers, cards, and drafts"] --> U["Open sources or approve writes"]
    end

    subgraph Endpoints["Endpoints you configure"]
        C["Chat endpoint"]
        E["Embedding endpoint"]
    end

    R --> C
    Q --> C
    N -->|index| E
    E -->|document vectors| X
    T -->|retrieve| E
    E -->|query vector| Y
    C --> O
```

로컬 LLM 헬퍼 클라우드 서비스는 없습니다: 요청은 사용자가 구성한 채팅 및 임베딩 엔드포인트에만 전달되며, 웹 검색을 실행할 때 명시적으로 선택하는 검색 제공자도 포함됩니다.

## 볼트 레이더: 신호부터 증거까지

레이더는 최근에 변경된 마크다운 노트의 제한된 세트를 읽고 구성된 채팅 모델에 고신호 소스 기반 카드를 요청합니다.

```
flowchart LR
    A["Changed Markdown notes"] --> B["Bounded excerpts"]
    B --> C["Configured chat endpoint"]
    C --> D["Grounded cards<br/>with source IDs"]
    D --> E["Open exact sources"]
    D --> F["Chat with those sources"]
    D --> H["Map as an editable Canvas"]
    D --> G["Helpful / Wrong<br/>Snooze / Dismiss"]
```

첫 번째 성공적인 스캔 후 레이더는 점진적으로 증가합니다. 변경되지 않은 메모는 반복적으로 전송되지 않습니다. 복원력이 뛰어난 로컬 상태 파일은 스캔 버전, 인용, 피드백, 스누즈 및 해제를 기억합니다. 대형 볼트 상태와 프롬프트 크기는 모두 제한됩니다.

### 인사이트 캔버스

레이더 카드에 **매핑** 을 선택하여 목적지와 사용 가능한 증거를 검토한 다음 로컬 옵시디언 생성을 확인합니다 `.canvas` 아래에 파일을 작성합니다 `Vault Radar Maps/`. 카드의 통찰력과 다음 행동이 중심에 있습니다. 사용 가능한 인용된 노트는 클릭 가능한 파일 노드로 표시되며, 누락된 소스는 건너뛸 수 있습니다. 증거 가장자리는 이러한 노트를 인사이트와 연결합니다. 소스 노트는 변경되지 않으며, 기존 파일은 덮어쓰기되지 않으며, 플러그인은 추가 모델이나 API 요청을 하지 않습니다. 옵시디언은 인용된 노트를 렌더링할 때 외부 임베드를 로드할 수 있습니다.

![[000.InBox/001.Obsidian/_resources/2026-12-07_Local LLM Helper/edc3923aa5b75c771982c50d8ce5b92f_MD5.png]]
[Source](https://raw.githubusercontent.com/manimohans/obsidian-local-llm-helper/HEAD/assets/source-scoped-chat.png)  
<sub>소스 범위 채팅은 두 개의 레이더 소스에 고정된 상태로 유지되며 클릭 가능한 인용문을 반환합니다. 합성 데모 볼트에서 캡처됨.</sub>

## Ollama로 빠르게 시작하기

### 1\. 모델 설치 및 실행

```bash
ollama pull gemma3
ollama serve
```

의미 검색, 관련 노트, RAG 채팅을 위해 임베딩 모델도 설치합니다:

```bash
ollama pull nomic-embed-text
```

### 2\. 플러그인 연결

**설정 → 로컬** L **LM 도우미** 를 열고 설정합니다:

| 설정 | 가치 |
| --- | --- |
| 제공자 | `Ollama` |
| 채팅/기본 서버 URL | `http://localhost:11434` |
| 채팅 모델 | `gemma3` |
| 임베딩 모델 | `nomic-embed-text` |

### 3\. 코어 루프 시도

1. 명령 팔레트 열기 `Cmd/Ctrl + P`.
2. **볼트 레이더** 실행**:** 열기.
3. **지금 실행** 을 클릭합니다.
4. 인용된 메모를 열거나 **출처와의 채팅** 을 선택합니다.

레이더는 임베딩 인덱스가 필요하지 않습니다. RAG 채팅 및 관련 노트를 사용하려면 노트를 실행합니다:임베딩 모델을 구성한 후 RA **G에 대한 인덱스 노트** 를 한 번 **작성합니다.**

## 모델 및 엔드포인트 호환성

플러그인은 Open을 사용합니다제공자 전용 SDK가 아닌 AI 호환 API 형식.

| 작동 | 엔드포인트 | 사용자 |
| --- | --- | --- |
| 채팅 완료 | `/v1/chat/completions` | 볼트 레이더, 채팅, 텍스트 작업, 태깅, RAG 응답, 워크플로우 |
| 임베딩 | `/v1/embeddings` | 노트 인덱스, 의미 검색, 관련 노트 |
| 모델 발견 | `/v1/models` | 채팅 및 임베딩 모델 피커 |

채팅과 임베딩은 서로 다른 서버 URL과 API 키를 사용할 수 있습니다. 예를 들어, 로컬 Ollama 인스턴스가 채팅을 처리하는 동안 별도의 열기를 할 때 유용합니다AI 호환 서비스는 임베딩을 처리합니다.

올라마는 끝까지 연기 테스트를 거쳤습니다. 공유 오픈AI 호환 요청 계약, JSON 모드 폴백, 타임아웃, 재시도, 응답 검증 및 사용자 대면 오류는 주입된 전송을 통해 단위 테스트되며 하나의 클라이언트에 중앙 집중화됩니다.

## 금고에 남는 것

로컬 LLM 헬퍼는 원격 측정 기능이 없으며 자체적으로 호스팅된 백엔드도 없습니다. 데이터는 사용자가 구성한 엔드포인트나 호출한 기능에만 적용됩니다.

| 특징 | 전송된 데이터 | 언제 |
| --- | --- | --- |
| 볼트 레이더 | 변경된 Markdown 메모에서 한정된 발췌; 피드백이 있을 경우 최대 6장의 도움이 되는 카드와 6장의 잘못된 카드에 대한 친절/제목 메타데이터 제공 | 수동 실행 또는 명시적인 옵트인 후 매일 실행 |
| 인사이트 캔버스 | 플러그인이 모델 또는 API 엔드포인트로 데이터를 전송하지 않습니다. Obsidian은 인용된 메모에서 참조하는 외부 임베드를 로드할 수 있습니다 | 캔버스 생성에는 **생성 및 열기** 확인이 필요하며, 옵시디언이 캔버스를 렌더링할 때마다 임베드가 로드될 수 있습니다 |
| 채팅 및 문자 작업 | 프롬프트, 선택, 활성 노트 컨텍스트 또는 선택한 노트 범위 | 요청을 제출할 때 |
| RAG 인덱싱 | 노트 청크 및 지원되는 첨부 파일 텍스트 | 인덱싱이 실행될 때 |
| RAG 및 관련 노트 검색 | 질문, 활성 노트 텍스트 또는 선택한 텍스트 | 의미 검색이 임베딩 끝점을 쿼리할 때 |
| 웹 검색 | 쿼리는 선택한 검색 제공자에게 전달되며, 쿼리와 반환된 제목/스니펫은 합성을 위해 구성된 채팅 엔드포인트로 이동합니다 | 웹 검색을 실행할 때만 |

엔드포인트는 로컬 또는 원격일 수 있습니다. 로컬 URL은 원격 모델을 자동으로 비공개로 만들지 않으며, 원격 URL은 기기 외부에서 노트 콘텐츠를 전송할 수 있습니다. 배경 기능을 활성화하기 전 [에 개인정보 보호 및 기능](https://github.com/manimohans/obsidian-local-llm-helper/blob/HEAD/PRIVACY.md) 을 검토하세요.

안전 기본값:

- 자동 볼트 레이더 실행이 꺼져 있습니다;
- 자동 인덱싱이 꺼져 있습니다;
- 볼트 레이더는 노트에 절대 기록하지 않습니다;
- 워크플로우 및 볼트 액션 작성에는 명시적인 승인이 필요합니다;
- API 키, 설정, 인덱스 및 레이더 상태는 볼트의 플러그인 데이터에 로컬로 저장됩니다.

## 더 많은 워크플로우

### 범위 노트 채팅

질문하기 전에 문맥을 선택하세요:

- 전체 금고;
- 현재 노트 또는 폴더;
- 하나 이상의 태그;
- 선택된 관련 노트;
- 볼트 레이더 카드의 정확한 출처.

답변에는 클릭 가능한 소스 참조가 포함됩니다. 마크다운 렌더링은 선택 사항이며 사이드바에서 토글할 수 있습니다.

### 워크플로우 검토

내장 레시피는 다음을 포함합니다:

- **주간 리뷰** - 승리, 오픈 루프, 그리고 다음 행동**;**
- 작업 - 소유자, 약속 및 후속 조치 **에 대한 회의 노트;**
- **프로젝트 상태 요약** - 진행 상황, 위험, 차단기 및 다음 단계.

생성된 메모 변경 사항이 승인 카드로 나타납니다. 승인하기 전까지는 아무것도 작성되지 않습니다.

### 명령어 및 저장된 프롬프트

빠른 변환을 위해 명령 팔레트 또는 리본 메뉴를 사용하세요:

- **텍스트**: 요약, 전문성 만들기, 액션 아이템 생성, 프롬프트로 사용 **하기;**
- **프롬프트**: 저장된 프롬프트를 실행하고 단축키를 할당 **합니다;**
- **채팅**: 일반 채팅, 노트 채팅, 현재 노트, 현재 폴더**;**
- **노트**: 인덱스, 진단, 관련 노트**;**
- **워크플로우**: 승인 게이트 레시피 실행**;**
- **웹**: **T** avily, Brave 또는 자체 호스팅 **S** earXNG를 사용한 검색**.**

## 설치하다

### 옵시디언 커뮤니티 플러그인

1. **설정** **→ 커뮤니티 플러그인 → 찾아보기** 를 엽니다.
2. **로컬** L **LM 도우미** 를 검색합니다.
3. **설치** 를 선택한 다음 **사용을 선택** 합니다.

[플러그인 목록](https://obsidian.md/plugins?id=local-llm-helper) 을 열 수도 있습니다.

### 수동 설치

1. 다운로드. `main.js`, `manifest.json`,그리고. `styles.css` [최신 버전](https://github.com/manimohans/obsidian-local-llm-helper/releases/latest) 부터.
2. 배치 위치 `<vault>/.obsidian/plugins/local-llm-helper/`.
3. Obsidian을 다시 로드하고 커뮤니티 플러그인 아래에서 **로컬** L **LM 도우미** 를 활성화합니다.

## 발전

요구 사항: Node.js 22.13 이상.

```bash
git clone https://github.com/manimohans/obsidian-local-llm-helper.git
cd obsidian-local-llm-helper
npm ci
npm run check
```

`npm run check` 는 공식 옵시디언 보푸라기 규칙, Vitest 모음, TypeScript 검증 및 프로덕션 번들을 실행합니다. 기여 보기 로컬 볼트 설정 및 기여 지침은 [UTING.md 에서 확인할 수 있습니다.](https://github.com/manimohans/obsidian-local-llm-helper/blob/HEAD/CONTRIBUTING.md)

## 프로젝트 링크

- [릴리스](https://github.com/manimohans/obsidian-local-llm-helper/releases) - 버전 기록 및 다운로드 가능한 자산
- [개인정보 보호 및 기능](https://github.com/manimohans/obsidian-local-llm-helper/blob/HEAD/PRIVACY.md) - 네트워크, 볼트, 클립보드, 배경 및 스토리지 동작
- [문제](https://github.com/manimohans/obsidian-local-llm-helper/issues) - 버그 보고서 및 기능 요청
- [기여](https://github.com/manimohans/obsidian-local-llm-helper/blob/HEAD/CONTRIBUTING.md) - 개발 워크플로우 및 릴리스 확인

## 면허증.

[MIT](https://github.com/manimohans/obsidian-local-llm-helper/blob/HEAD/LICENSE) — 사용하고 수정한 후 이를 기반으로 구축 [합니다.](https://github.com/manimohans/obsidian-local-llm-helper/blob/HEAD/LICENSE)

[

헬스훌륭합니다.

검토통과된

](#scorecard)

대해서

로컬 LLM을 노트에 가져와서 텍스트를 처리하고, AI와 채팅하며, 데이터를 비공개 및 로컬로 유지하면서 의미 검색을 수행하세요. 볼트에서 RAG를 인덱싱하고 요약 또는 추출 작업과 같은 AI 텍스트 명령을 실행한 다음 Open을 전환합니다AI 호환 지역 제공업체.

세부 사항

현재 버전

2.6.2

마지막 업데이트

두 달 전

창조했다

3년 전

업데이트

37개의 릴리스

다운로드

17,000

호환 가능

Obsidian 1.7.2+

플랫폼

데스크톱, 모바일

면허증.

MIT

스폰서

[커피 사주세요](https://buymeacoffee.com/manee)

## 관련 플러그인

### [볼트 큐레이트](https://community.obsidian.md/plugins/vault-curate)

Obsidian을 위한 지역 최초의 두 번째 뇌, 데스크탑/모바일 OK, 의미 검색 · 관계 그래프 · 의미 경로 · 핫/콜드 재발견 · 강한 중국어/CJK · WebGPU 온디바이스 · API 키 없음. RAG LLM.

### [스마트 조회](https://community.obsidian.md/plugins/smart-lookup)

볼트에 대한 의미 검색. 자연어로 묻고, 정확한 단어가 실패했을 때 의미 있는 메모를 찾고, 일치하는 메모를 미리 보고, 잊혀진 아이디어를 링크, 맥락, 다음 단계로 전환합니다.

### [스마트 연결](https://community.obsidian.md/plugins/smart-connections)

글을 쓰면서 관련 노트와 발췌문을 찾아보세요. AI 링크 구축 부파일럿은 그래프 + 목록 보기에 관련 콘텐츠를 표시합니다. 로컬 임베딩 모델은 의미 검색을 지원합니다. 제로 설정. API 키가 없습니다.

### [카르파티 LLM 위키](https://community.obsidian.md/plugins/karpathywiki)

카르파티의 옵시디언용 LLM 위키 구현 플러그인은 노트와 PDF를 엔티티 페이지, 콘셉트 페이지, 그래프 기반 Q&A, 로컬 우선 프라이버시와 연계된 LLM 기반 지식 베이스로 전환합니다.

### [스마트 세컨드 브레인](https://community.obsidian.md/plugins/smart-second-brain)

노트를 알고 있는 에이전트와 채팅하고 의미를 검색한 다음 주제별로 그룹화된 볼트를 확인하세요. 올라마, OpenAI, 인류 등에서 실행됩니다.

### [코즈](https://community.obsidian.md/plugins/khoj)

당신의 디지털 두뇌를 위한 AI 개인 비서.

### [인용문](https://community.obsidian.md/plugins/obsidian-citation-plugin)

Zotero 라이브러리에서 인용문을 자동으로 검색하고 삽입합니다.

### [AI 이미지 분석기](https://community.obsidian.md/plugins/ai-image-analyzer)

AI로 이미지를 분석하여 이미지의 키워드를 얻습니다.

### [유사성](https://community.obsidian.md/plugins/similarity)

관련 노트의 의미(의미론)를 기반으로 검색, 탐색 및 보기. 기기에서 완전히 실행되는 작은 AI를 사용합니다: 데이터가 기기 밖으로 나가지 않고 API 키가 필요하지 않습니다. 특히 일기 쓰기에 좋습니다.