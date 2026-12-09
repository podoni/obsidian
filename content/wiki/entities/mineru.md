---
type: entity
created: 2026-12-08
updated: 2026-12-09
generation_complete: true
sources:
  - "[[sources/2026-12-08_karpathy-llm-wiki_86aed1]]"
  - "[[sources/2026-12-07_karpathy-llm-wiki_e9d009]]"
tags:
  - "product"
aliases:
  - "MinerU online API"
---

# MinerU

## 설명

MinerU는 PDF 파일, 이미지, 그리고 오피스 문서(DOCX, PPTX, XLSX 등) 등의 다양한 비정형 포맷을 정교한 레이아웃 분석과 함께 마크다운 형식으로 변환해 주는 강력한 문서 파서 및 백엔드 서비스입니다. Karpathy LLM Wiki 플러그인 내부에 빌트인 백엔드로 통합되어 있어, 스캔된 문서나 레이아웃이 복잡한 논문, 오피스 파일 등을 고품질 마크다운으로 변환하여 위키 수집 과정에 활용할 수 있도록 지원합니다. 설정(Settings -> Wiki Configuration -> Markdown conversion backend -> MinerU online API)을 통해 API 토큰을 연동하는 온라인 API 방식으로 구동되며, 자체 호스팅 방식뿐만 아니라 오피스 파일 및 PDF의 텍스트와 시각 자료를 정확하게 추출하는 역할을 수행합니다.

## 관련 엔티티

- [[entities/karpathy-llm-wiki|Karpathy LLM Wiki]]
- [[entities/클로드-코드|클로드-코드]]

## 관련 개념

## 출처 언급

- "Settings -> Wiki Configuration -> Markdown conversion backend -> MinerU online API. Powered by MinerU's Precise parser." (설정 -> 위키 설정 -> 마크다운 변환 백엔드 -> MinerU 온라인 API. MinerU의 정밀 파서로 구동됩니다.) — [[000.InBox/001.Obsidian/2026-12-08_Karpathy LLM Wiki|2026-12-08_Karpathy LLM Wiki]]
- "1. 🧾 Built-in MinerU backend — PDF, images (PNG/JPG/WebP/GIF/BMP), Office (DOC/DOCX/PPT/PPTX/XLS/XLSX) — Settings → Wiki Configuration → Markdown conversion backend → MinerU online API." (1. 🧾 내장 MinerU 백엔드 — PDF, 이미지, 오피스 문서 변환을 위한 설정 및 API 지원.) — [[000.InBox/050.Utils/050.01.Obsidian/2026-12-07_Karpathy LLM Wiki|2026-12-07_Karpathy LLM Wiki]]