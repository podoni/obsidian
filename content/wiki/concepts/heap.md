---
type: concept
created: 2026-12-09
updated: 2026-12-09
sources:
  - "[[sources/dbeaver-설정_8669b4]]"
tags:
  - "term"
aliases:
  - "힙 메모리"
generation_complete: true
---

# Heap

## 정의

힙 메모리는 Java Virtual Machine(JVM)에서 자바 객체가 동적으로 생성되고 저장되는 공간입니다. 비유하자면 데이터를 넓게 펼쳐놓고 작업하는 작업 책상과 같은 역할을 하며, -Xms와 -Xmx 옵션을 통해 각각 초기 크기와 최대 크기를 유연하게 조절할 수 있습니다.

## 주요 특징

- 자바 애플리케이션에서 생성되는 모든 객체와 인스턴스가 할당되는 공간입니다.
- `-Xms` 옵션을 통해 힙 메모리의 초기 크기를 설정할 수 있습니다.
- `-Xmx` 옵션을 통해 힙 메모리의 최대 크기를 설정할 수 있습니다.
- 대용량 데이터 처리 시 적절한 메모리 크기 설정을 통해 OutOfMemoryError를 방지하고 성능을 최적화하는 데 중요한 역할을 합니다.
- 서버 환경에서는 성능 일관성을 위해 초기값과 최대값을 동일하게 설정하기도 하며, 데스크톱 도구 등에서는 적절한 범위를 지정하여 시스템 자원을 효율적으로 활용합니다.

## 응용

- 대용량 데이터베이스 관리 도구(예: DBeaver)나 대규모 엔터프라이즈 서버 구동 시, 처리해야 할 데이터 규모에 맞추어 힙 메모리 크기를 튜닝하여 성능 저하 및 메모리 부족 오류를 예방합니다.

## 관련 개념

- [[concepts/metaspace|Metaspace]]
- [[concepts/permgen|PermGen]]

## 관련 엔티티

## 출처 언급

- "-Xms와 -Xmx는 힙(Heap) 메모리의 최소/최대 크기이고, -XX:PermSize와 -XX:MaxPermSize는 클래스 메타데이터 영역(PermGen) 의 초기/최대 크기입니다." (-Xms와 -Xmx는 힙(Heap) 메모리의 최소/최대 크기이고, -XX:PermSize와 -XX:MaxPermSize는 클래스 메타데이터 영역(PermGen) 의 초기/최대 크기입니다.) — [[000.InBox/050.Utils/050.02.Dbeaver/Dbeaver 설정|Dbeaver 설정]]