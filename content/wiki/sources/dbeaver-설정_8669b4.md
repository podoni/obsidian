---
type: source
created: 2026-12-09
updated: 2026-12-09
tags:
  - "other"
aliases:
  - "Dbeaver 설정 가이드"
  - "DBeaver JVM 메모리 설정"
contentHash: b68-0add7063
linkHash: b68-0add7063
source_file: "[[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정.md]]"
generation_complete: true
---

# Dbeaver 설정 - 요약

## 출처

- 원본 파일: [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정.md]]
- 수집됨: 2026-12-09

## 핵심 내용

본 문서는 데이터베이스 관리 툴인 [[entities/dbeaver|DBeaver]]에서 JVM 메모리 구조를 이해하고 관련 설정 옵션을 최적화하는 방법을 다룹니다. [[concepts/heap|Heap]] 메모리 크기를 조절하는 `-Xms`와 `-Xmx` 옵션의 역할을 설명하며, Java 8 이후 기존의 [[concepts/permgen|PermGen]] 영역이 [[concepts/metaspace|Metaspace]]로 대체됨에 따라 발생하는 설정상의 변화를 짚어줍니다. 이를 통해 대용량 데이터 조회 시 발생할 수 있는 메모리 부족 오류에 대응하고, 데스크톱 환경에 알맞은 효율적인 리소스 관리 방법을 제시합니다.

## 주요 엔티티

- [[entities/dbeaver|DBeaver]]

## 주요 개념

- [[concepts/heap|Heap]]
- [[concepts/metaspace|Metaspace]]
- [[concepts/permgen|PermGen]]
- [[concepts/dbeaver-설정|dbeaver-설정]]

## 주요 사항

- `-Xms`와 `-Xmx`는 힙 메모리의 최소 및 최대 크기를 조절하는 JVM 옵션이다.
- Java 8부터 클래스 메타데이터 영역인 PermGen이 Metaspace로 대체되었으며, 기존 PermSize 관련 옵션은 무시된다.
- DBeaver 같은 데스크톱 도구는 `-Xms`를 작게, `-Xmx`를 크게 설정하는 것이 PC 자원 활용에 유리하다.
- 발생하는 오류 메시지(Java heap space, Metaspace 등)에 따라 적절한 JVM 옵션을 조정하여 대응할 수 있다.

## 출처 언급

- "단, PermSize 계열은 Java 8부터 사라졌기 때문에 최신 DBeaver(Java 17/21 번들)에서는 의미가 없습니다." — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]
- "최신 DBeaver는 Java 17 이상이 번들되어 있으므로 아래처럼 설정하면 충분합니다." — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]
- "-Xms와 -Xmx는 힙(Heap) 메모리의 최소/최대 크기이고, -XX:PermSize와 -XX:MaxPermSize는 클래스 메타데이터 영역(PermGen) 의 초기/최대 크기입니다." — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]
- "Java 8부터 PermGen이 Metaspace로 대체되었고 PermSize, MaxPermSize 옵션은 무시됩니다." — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]