---
aliases:
tags:
  - KarpathyLLMWiki
publish: true
source: Claude
---
핵심은 네 가지입니다.

1. **LLM 제공자 연결**
2. **위키 출력 언어를 한국어로 설정**
3. **추출 세분도와 "Extraction Focus"로 위키의 성격 지정**
4. **태그 어휘와 노트별 frontmatter로 세부 조정**

대부분의 동작은 기본값으로 정해져 있고, 바꿀 만한 설정은 "Show advanced settings"를 켜야 보이는 것들입니다.

## 1단계: LLM 제공자 연결

설정 → Karpathy LLM Wiki에서 제공자를 고르고, API 키를 입력(로컬 모델은 불필요)한 뒤 Test Connection → Save Settings를 누릅니다.

**내부망에서 쓰신다면** 제공자 선택이 중요합니다.

- Ollama, LM Studio, 사용자 지정 엔드포인트를 지원하고, 로컬 제공자를 쓰면 데이터가 내 컴퓨터를 벗어나지 않습니다.
- 질의(Query)에는 로컬 모델도 잘 맞지만, 2,000페이지급 볼트를 통째로 인제스트할 때는 긴 컨텍스트의 클라우드 모델이 유리한 편입니다.
- 사내 LLM 서버가 OpenAI 호환 방식이라면 사용자 지정(Custom) 제공자로 연결하세요.
- 외부 API에는 업무 자료나 민감한 내용이 전송되니, 어떤 노트를 인제스트하는지 먼저 확인하세요.

## 2단계: 개인화 설정

|설정|위치|무엇을 바꾸나|
|---|---|---|
|**위키 출력 언어**|Wiki Configuration|UI 언어와 위키 출력 언어는 별개이고, 한국어를 포함한 14개 언어를 고를 수 있습니다.|
|**Wiki Folder**|Wiki Configuration|생성 페이지가 저장될 폴더 (기본 `wiki/`)|
|**추출 세분도**|Wiki Configuration|Minimal부터 Fine까지, 그리고 Custom이 있어 비용과 깊이를 조절합니다. 비용을 아끼려면 Coarse나 Minimal이 권장됩니다.|
|**Tag Vocabulary**|Wiki Configuration|페이지에 붙을 수 있는 태그는 내 노트의 중첩 태그, 기존 위키 페이지 태그, 그리고 Custom 목록에서 나오며, 목록 밖의 값은 기록되지 않습니다.|
|**Extraction Focus / Content Requirements**|Show advanced settings|자유 텍스트로 `schema/config.md`에 기록되어, 스키마를 직접 고치지 않고도 추출 방향을 바꿉니다.|
|**LLM Concurrency**|LLM Configuration|1~20개의 병렬 호출을 설정합니다. 높으면 대량 인제스트가 빨리 끝나고, 낮으면 로컬 모델의 메모리 부담이 줄어듭니다.|
|**Max output tokens / Context window / Thinking level**|Advanced LLM parameters|출력 한도, 모델 컨텍스트 창, 추론 수준 조절 (로컬 소형 모델에서 특히 중요)|
|**Create stub pages for unresolvable links**|Show advanced settings|기본은 켜짐이고, 끄면 깨진 링크가 빈 페이지가 되지 않고 린트 보고서에 계속 보입니다.|
|**Legacy query scorer**|Show advanced settings|이전 방식의 검색 점수 계산으로 되돌림 (결과가 나빠졌을 때만)|

## 3단계: 노트 단위 개인화 (frontmatter)

아래 키는 모두 선택 사항이며, 없으면 기존과 똑같이 동작합니다.

|키|효과|
|---|---|
|`aliases`|노트의 다른 이름을 `sources/` 페이지에 반영|
|`tags`|노트 주제 페이지의 분류(domains) 후보로 제안|
|`language`|노트 언어 표시. 위키 출력 언어와 다를 때 번역된 이름이 잘못 걸러지는 것을 방지|
|`sourceLemma: false`|회의록이나 스크랩처럼 파일명이 주제가 아닌 노트에서 파일명 기반 페이지 생성을 막음|
|`reviewed: true`|직접 다듬은 위키 페이지가 덮어쓰이지 않도록 보호|

날짜형 회의록이 많다면 `sourceLemma: false`가 특히 유용합니다.

## 추천 진행 순서

1. 제공자 연결 후 Test Connection
2. 위키 출력 언어를 **한국어**로 설정
3. 세분도는 **Coarse나 Minimal로 시작** (비용과 품질 확인용)
4. 노트 **1~2개만 인제스트**해서 `wiki/` 결과물 확인
5. 마음에 안 들면 Extraction Focus에 원하는 방향을 한두 줄로 적기 (예: "제품명, 담당 부서, 절차명을 개체로 우선 추출")
6. 태그 어휘를 정리한 뒤 **폴더 단위로 확대**
7. 정기적으로 **Lint wiki → Smart fix all**로 중복과 깨진 링크 정리

## 참고

- 원본 노트는 읽기 전용으로 취급되고, 생성물은 전부 위키 폴더 안에만 만들어집니다. 그래서 결과가 마음에 안 들면 위키 폴더만 지우고 다시 시도할 수 있습니다.
- Auto Maintenance는 기본 꺼짐이고, 린트도 수정 전에 정확한 건수를 보여주므로 승인 없이 비용이 나가지 않습니다.
- 설정 항목 이름과 위치는 버전에 따라 조금 다를 수 있습니다.

어떤 제공자(로컬 LLM인지, 사내 서버인지)를 쓰실 계획인지, 노트가 주로 어떤 성격(업무 문서, 학습 노트, 회의록 등)인지 알려주시면 Extraction Focus 문구와 세분도 설정까지 맞춰서 제안해 드리겠습니다.