---
title: Obsidian에서 로컬LLM 구성 방법
aliases:
tags:
type: lecture
status: inbox
created: 2026-12-09
source:
  - Claude
related:
publish:
---
# Obsidian에서 로컬LLM 구성 방법
**한 줄 요약:** Obsidian에서 로컬 AI를 쓰려면 **Ollama나 LM Studio로 모델을 PC에서 돌리고, 그 서버에 연결하는 플러그인**을 설치하는 구성이 가장 일반적입니다. 데이터가 외부로 나가지 않아 병원처럼 보안이 엄격한 환경에도 맞습니다.
## 추천 플러그인
| 플러그인                      | 특징                                                                                                              | 이럴 때 추천                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **Local LLM Hub**         | Ollama, LM Studio, vLLM, AnythingLLM과 연동되며, 로컬 임베딩 기반 RAG, 파일 암호화, 워크플로우 자동화를 지원합니다. LLM 요청은 localhost로만 전송됩니다. | 보안 정책상 클라우드 API를 쓸 수 없고 기능도 풍부하게 쓰고 싶을 때 |
| **Local LLM Helper**      | Ollama나 OpenAI 호환 엔드포인트로 구동되며, 의미 기반 검색, 관련 노트, RAG 채팅에는 임베딩 모델을 추가로 설치해야 합니다.                                  | 노트 검색과 연관 노트 추천이 목적일 때                   |
| **Private AI**            | LM Studio와 연동되며 외부 서비스로 데이터를 전송하지 않고 분석·추적도 없습니다. 다만 데스크톱 전용입니다.                                                | LM Studio를 쓰는 간단한 노트 채팅                  |
| **AI LLM**                | 의존성이 없는 가벼운 플러그인으로, Ollama에 연결해 사이드바 채팅을 쓸 수 있습니다. 선택한 텍스트를 모델 출력으로 바꾸는 기능도 있습니다.                               | 가볍게 문장 다듬기·재작성만 할 때                      |
| **OChat**                 | 현재 노트와 볼트 문맥을 활용해 대화하며, 기본값은 로컬 Ollama이고 LM Studio나 llama.cpp 서버도 지원합니다.                                        | 현재 노트 기준으로 질문할 때                         |
| **Large Language Models** | 클라우드(OpenAI, Anthropic, Google, Mistral)와 로컬(GPT4All, Ollama)을 모두 지원합니다.                                        | 로컬과 클라우드를 섞어 쓸 때                         |
제가 알기로는 **Smart Connections**(로컬 임베딩 기반 노트 검색)와 **Copilot**(Ollama, LM Studio 연결 가능)도 많이 쓰이는 선택지입니다.
## 시작 순서
1. **모델 서버 설치**: [Ollama](https://ollama.com/)나 LM Studio를 설치합니다.
2. **모델 받기**: 예를 들어 `ollama pull llama3.2`를 실행하고, 검색 기능을 쓸 거라면 `ollama pull nomic-embed-text`로 임베딩 모델도 받습니다.
3. **플러그인 설치**: Obsidian의 설정 → 커뮤니티 플러그인에서 위 플러그인 중 하나를 검색해 설치합니다.
4. **연결**: 서버 주소를 입력합니다. Ollama는 `http://localhost:11434`, LM Studio는 `http://localhost:1234`가 기본입니다.
5. **연결이 안 될 때**: Obsidian은 `app://obsidian.md` 출처에서 실행되므로, 스트리밍이 되려면 `OLLAMA_ORIGINS=app://obsidian.md ollama serve`처럼 서버를 실행해야 합니다. LM Studio는 Developer 탭에서 CORS를 켜면 됩니다.
## 선택 팁
- **노트 검색·요약 위주**라면 Local LLM Helper나 Smart Connections 계열이 좋습니다.
- **자동화와 RAG까지** 원하면 Local LLM Hub가 가장 기능이 많습니다.
- **PC 사양이 낮다면** 3~8B급 작은 모델(Llama 3.2, Qwen 계열 등)부터 시작하세요. 플러그인보다 모델 크기가 체감 속도를 좌우합니다.
- 다운로드 수가 적은 플러그인은 검증이 덜 됐을 수 있으니, 설치 전 플러그인 페이지의 Scorecard와 Review 항목을 확인하세요.
PC 사양(GPU, RAM)이나 용도(요약, 검색, 글쓰기 보조 등)를 알려주시면 그에 맞는 모델과 플러그인 조합을 골라드릴게요.