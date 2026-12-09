---
type: concept
created: 2026-12-08
updated: 2026-12-08
sources:
  - "[[sources/2026-12-08_karpathy-llm-wiki_86aed1]]"
tags:
  - "term"
aliases:
  - "Codex OAuth"
  - "OpenAI Codex OAuth"
generation_complete: true
---

# Codex OAuth

## 정의

Codex OAuth는 OpenAI의 Codex 인증 및 허용 정책을 기반으로 작동하는 실험적인 인증 제공자 방식입니다. 데스크톱 루프백 또는 모바일 장치 코드를 통해 사용자가 인증을 거치면, 자격 증명이 오직 [[Obsidian]]의 SecretStorage에 안전하게 저장됩니다.

## 주요 특징

- OpenAI의 Codex 인증 및 허용 정책 기반 운영
- 데스크톱 루프백 또는 모바일 장치 코드를 활용한 사용자 인증 프로세스
- 인증된 자격 증명을 [[Obsidian]]의 SecretStorage에 안전하게 보관

## 응용

- 일반적인 API 키 방식 외에 자격을 연동하여 LLM 기능을 활용하는 시나리오
- 외부 도구 및 플러그인 환경에서 OpenAI Codex 기반 모델 접근 권한 관리

## 관련 개념

## 관련 엔티티

- [[entities/karpathy-llm-wiki|Karpathy LLM Wiki]]
- [[entities/obsidian|Obsidian]]
- [[entities/mineru|MinerU]]

## 출처 언급

- "ChatGPT Plan (Codex OAuth) — desktop loopback or mobile device-code; credentials live only in Obsidian SecretStorage." (ChatGPT 플랜(Codex OAuth) — 데스크톱 루프백 또는 모바일 기기 코드 방식을 사용하며, 인증 정보는 옵시디언 SecretStorage에만 저장됩니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]